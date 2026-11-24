# AGENTS.md — installing and operating gpu-fan-control

Instructions for future agents deploying this project. Read this before you
touch a target machine.

## What this project is

A systemd service that reads a GPU temperature sensor. It drives a
**motherboard fan header** over PWM. It exists for passively cooled cards
(AMD Instinct MI25/MI50/MI60) that have no fan of their own. See `README.md`
for the control law and the measured calibration data.

## Deployment targets

| host | ssh alias | address | user | hardware |
|---|---|---|---|---|
| rumble | `rumble` | 192.168.1.31 | charris | TUF B450M-PRO GAMING, Ryzen 5 3400G, MI50 at 0000:03:00.0, ITE IT8655E fan controller |

`rumble` has passwordless sudo. Per-host configs live in `configs/<host>.conf`.

## The step that blocks everything: the fan controller driver

Installation usually fails because the motherboard Super I/O fan controller has
no Linux driver. In that case there is no `pwm*` sysfs file to write to. There
is also no `FAN_HWMON_NAME` to configure. The GPU side is always fine with
amdgpu. The fan side is not.

Check this first:

```bash
for h in /sys/class/hwmon/hwmon*
do
  echo "$h = $(cat $h/name)"
done
```

If you see only `k10temp`, `asus`, `amdgpu` and `nvme`, and **no** `it86xx`,
`nct67xx` or `f71882fg`, the fan controller is invisible and the service cannot
work. Confirm with lm_sensors. Install it with
`sudo dnf install lm_sensors`.

```bash
sudo sh -c 'yes "" | sensors-detect --auto'
```

On rumble this printed:

```
Driver `to-be-written':
  * ISA bus, address 0x290
    Chip `ITE IT8655E Super IO Sensors' (confidence: 9)
Note: there is no driver for ITE IT8655E Super IO Sensors yet.
```

The **in-kernel `it87` driver does not support the IT8655E**. Mainline supports
IT8603E, IT8620E, IT8623E, IT8628E, IT8689E and the IT87xx parts. It does not
support IT8655E. Both `modprobe it87` and `modprobe nct6775` fail with
`No such device`. The fix is the out-of-tree driver, which does support the
chip:

```bash
sudo dnf install -y kernel-devel-$(uname -r) gcc make dkms git
cd ~
git clone --depth 1 https://github.com/frankcrawford/it87.git it87
cd it87
sudo ./dkms-install.sh
sudo modprobe it87
```

EPEL provides dkms on Rocky. The device then appears:

```
/sys/class/hwmon/hwmon4 = it8655
it87: Found IT8655E chip at 0x290, revision 6
```

Notes:

- The hwmon **name is `it8655`, not `it87`**. That string goes in
  `FAN_HWMON_NAME`. It is also what `fan_probe.sh` matches on.
- The chip is hidden from ACPI. `sensors-detect` finds it only by probing ISA
  0x290. So **udev will not autoload the module at boot**. Add it explicitly:

  ```bash
  echo it87 | sudo tee /etc/modules-load.d/it87.conf
  ```

  Verify without a reboot. Unload the module, restart
  `systemd-modules-load.service`, and confirm the hwmon device comes back.
- DKMS `AUTOINSTALL=yes` rebuilds the module on kernel updates. The module is
  signed with a self-generated MOK. It loads because **Secure Boot is disabled**
  on rumble. Check with `sudo mokutil --sb-state`. If a target has Secure Boot
  on, disable it or enrol the MOK with
  `mokutil --import /var/lib/dkms/mok.pub` and reboot.
- Loading it taints the kernel with `out-of-tree module`. That is expected.

## Install procedure (rumble)

```bash
# 1. sync the working tree, excluding .git
rsync -a --exclude .git ./ rumble:~/gpu-fan-control/

# 2. put the host config in place FIRST
#    install.sh never overwrites an existing /etc/gpu-fan-control.conf
ssh rumble 'cd ~/gpu-fan-control && sudo cp configs/rumble.conf /etc/gpu-fan-control.conf'

# 3. install, enable, start
ssh rumble 'cd ~/gpu-fan-control && sudo ./install.sh'
```

`install.sh` copies `gpu-fan-control.sh` and the helpers to `/usr/local/bin`.
It copies the unit to `/etc/systemd/system` and the config to `/etc`, but only
if the config is absent. Then it runs `daemon-reload`, `enable` and `start`.

## Finding the right PWM channel: never guess

The board silkscreen (FAN1, FAN3) does **not** match the chip channel (pwm1,
pwm3). Always run the probe and read the result.

```bash
ssh rumble 'cd ~/gpu-fan-control && sudo ./fan_probe.sh'
```

Measured result on rumble, from the `it8655` with three channels:

| channel | tach | behaviour | verdict |
|---|---|---|---|
| 1 | fan1 | 1333 to 2410 RPM at duty 255 | **CPU cooler, never use** |
| 2 | fan2 | nothing plugged in, reads 0 | dead header |
| 3 | fan3 | 0 RPM at duty 0, 2836 RPM at duty 255 | **chassis fan on the MI50, use `PWM_CHANNEL=3`** |

How to read the probe output:

- A channel that switches from hardware or auto mode (`pwm*_enable=2`) to
  manual (`1`) changes its duty by itself. That moves the tach. The probe sleeps
  3 s after the mode switch so this transition is not mistaken for control.
- Tach readings wobble by 6 to 13 RPM on their own. The probe needs a **swing of
  at least 100 RPM** (`MIN_DELTA`) before it calls a channel responsive. Without
  that threshold an empty header reports "RESPONSIVE". You would then configure
  a dead channel.
- The probe restores every channel's original `enable` and `pwm` on exit. This
  includes Ctrl-C. After it finishes, `fan3` may briefly read 0 because it was
  just stopped. It spins back up.

## Verifying a real installation

`systemctl is-active` is not enough. The loop looks healthy even while it writes
to a dead header. Check that the fan actually moved.

```bash
ssh rumble 'sudo journalctl -u gpu-fan-control.service -n 20 --no-pager -o cat'
ssh rumble 'h=/sys/class/hwmon/hwmon4
echo fan3=$(cat $h/fan3_input) pwm3=$(cat $h/pwm3) enable3=$(cat $h/pwm3_enable)'
```

Expected: `enable3=1`, which means manual mode, because the service took the
header from the BIOS. `pwm3=80` is MIN_PWM, because idle junction is about
31 °C. `fan3` sits near 1290 RPM, down from about 2070 RPM under BIOS control.
The CPU header must stay at `enable1=2`.

To prove the proportional law responds to temperature without a GPU load, run
one instance with the band narrowed around the current junction temperature.

```bash
ssh rumble 'sudo systemctl stop gpu-fan-control.service
sed -e "s/^TEMP_THRESHOLD_LOW=50/TEMP_THRESHOLD_LOW=20/" \
    -e "s/^TEMP_THRESHOLD_HIGH=78/TEMP_THRESHOLD_HIGH=40/" \
    /etc/gpu-fan-control.conf > /tmp/test.conf
sudo CONFIG_FILE=/tmp/test.conf timeout 40 /usr/local/bin/gpu-fan-control.sh
sudo systemctl start gpu-fan-control.service'
```

At junction 31 °C with a band of 20 to 40 the loop must compute duty 157. That
is `80 + (31-20) * (220-80) / 20`. This is the check that the whole path works:
sensor, law, sysfs. Restore the service afterwards.

## rumble facts (measured, do not re-derive)

- MI50 exposes junction, edge and mem. **Control on `junction`**, which is
  hwmon2 `temp2_input`. Idle junction is 30 to 31 °C.
- The MI50 is passive. `fan1_input` under amdgpu reads 0 RPM. The driver's own
  demand (`pwm1`) reads about 24/255 and is meaningless here.
- A second amdgpu hwmon (hwmon3) belongs to the Ryzen 3400G iGPU at
  `0000:0b:00.0`. It exposes only `edge`. `GPU_PCI` disambiguates the two, so
  keep `GPU_PCI="0000:03:00.0"`.
- The GPU power cap is already **190 W** (`power1_cap`), so `GPU_POWER_LIMIT_W`
  is left unset.
- The chassis fan tops out at **about 2836 RPM** at duty 255. The README's
  worked example reached 5212 RPM. This box has much less airflow, so do not
  copy the README band onto it.
- There is no ROCm and no OpenAI-compatible endpoint on rumble. So
  `tools/calibrate_fan.sh` and `tools/loadgen.sh` **cannot run there yet**. The
  band in `configs/rumble.conf` is an uncalibrated conservative start, with a
  loop gain of 5.0 duty/°C. Say so if asked to tune it further. Real numbers
  need a real load.

## Gotchas

- `install.sh` must run as root. It **never overwrites**
  `/etc/gpu-fan-control.conf`. To change config, edit `/etc/gpu-fan-control.conf`
  directly, or re-copy `configs/<host>.conf`. Then restart the service.
- The unit has `Wants=lm_sensors.service` and a 15 s `ExecStartPre` sleep. That
  gives the Super I/O hwmon time to exist before discovery runs.
- Discovery uses the hwmon **name** and the PCI address, never the `hwmonN`
  index. The index changes between boots.
- `tests/test_control_law.sh` is pure arithmetic and runs anywhere. It has 20
  assertions. Run it before deploying any change to the control maths.
- `uninstall.sh` removes the script, the unit and the config. It does **not**
  remove the DKMS it87 module or `/etc/modules-load.d/it87.conf`. Remove those
  with `cd ~/it87 && sudo ./dkms-remove.sh` and delete the modules-load file.

## Project changes made while deploying to rumble

Recorded so they are not mistaken for regressions:

- `fan_probe.sh`: iterate only bare `pwmN` files. The it8655 and it87 family
  also expose `pwmN_freq`, `pwmN_auto_slope` and `pwmN_auto_point*_temp`. Those
  were treated as channels and written back to read-only attributes. The probe
  now settles 3 s after switching to manual mode. It also needs a tach swing of
  at least 100 RPM before it calls a channel responsive.
- `hw_scan.sh`: the Super I/O case pattern is now
  `it86*|it87*|it88*|nct677*|nct67*|w8362*|f7188*`. Before, `it8655` fell
  through and showed as an unnamed device.
- `configs/rumble.conf` added: per-host config with the measured channel map.
