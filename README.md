# Magcubic / Hotack H726 (ADT-3) — deterministic ADB enabler

<img src="assets/hy-300-mercado-libre.jpg" alt="Proyector Mini UltraHD HY-300" width="320">

> **También conocido como los proyectores chinardos que se compran en Mercado Libre.**

Turns on **network ADB** on Allwinner H726 / ADT-3 projectors where Developer
Options are blocked or hidden, using only what the stock firmware exposes on the
local network. No root, no flashing, no user interaction on the device.

> [!WARNING]
> **Use only on devices you own.** This script relies on insecure vendor debug
> services that are unauthenticated and reachable from the LAN. Do not expose the
> projector (TCP 1234 / 65529 / 5555) to untrusted networks. This is security
> research / personal-device tooling, not an official vendor utility.

## Tested on

| Field | Value |
|---|---|
| Model | `ADT-3` (`ro.product.model=ADT-3`) |
| SoC | Allwinner H726 / `sun50iw15p1` (`ro.hardware=sun50iw15p1`) |
| Android | 14 (SDK 34), `ro.build.type=userdebug`, `ro.debuggable=1`, `ro.adb.secure=0` |
| Build | `eng.qurry.20251201.111122` |
| Kernel | `5.15.167-gc5f27f1e5750-dirty` (armv7l) |
| ABI | `armeabi-v7a` |
| Display | 1280x720 |

Expected to work on the same Magcubic/Hotack ADT-3 family (H726, Android 14)
when the following are present:

- `CF-Vision` display console on TCP **1234** (inside `tvserver`), with `dbgs start`
- `dbgs` debug server on TCP **65529** (`lib_dp_dbgs.so` from `vendor`)
- `/system/bin/runin.sh` + `/system/etc/init/runin.rc` boot hook (reads `/sdcard/runin_config`)
- writable `/sdcard` and `/proc/sysrq-trigger` as root

The script checks the boot hook files before writing anything or rebooting.

## Requirements

- Python 3.8+ (standard library only)
- Android platform-tools: `adb` in `PATH`
- Computer and projector on the same LAN
- Projector reachable at its IPv4 address (TCP 1234 or TCP 65529 open)

## Usage

```bash
chmod +x enable_adb.py
./enable_adb.py 192.168.1.176
```

The projector will **reboot once**. The script waits until ADB comes back as
`device` (default 180 s), then prints:

```
adb -s 192.168.1.176:5555 shell
```

Options:

```text
--timeout N    seconds to wait for ADB after reboot (default 180)
--no-reboot    only start dbgs + write/verify /sdcard/runin_config
--force        run the chain even if ADB already appears connected
```

Once connected you can install APKs without Play Store:

```bash
adb -s 192.168.1.176:5555 install app.apk
```

## What it does

1. Connects to the unauthenticated **CF-Vision display console on TCP 1234** and
   sends `dbgs start` (telnet-ish timing; retries are built in).
2. Waits for the **dbgs server on TCP 65529** and verifies it with command `1`.
3. Confirms `/system/bin/runin.sh` reads `/sdcard/runin_config` and that
   `/system/etc/init/runin.rc` starts it at `sys.boot_completed=1`.
4. Opens `/sdcard/runin_config` through the dbgs `OPEN` handler
   (`/Reserve0/mips/../../sdcard/runin_config`) with `O_RDWR|O_CREAT|O_TRUNC`.
   The vendor path prefix has no `..` filtering, so this is a root-writable file
   operation. The file is written with a `loop=...` line and read back to verify.
5. Enables `sysrq` and triggers a reboot through `/proc/sysrq-trigger`.
6. On boot, `runin.sh` evaluates the `loop=...` line as **root**; that line sets
   `adb_enabled=1`, `service.adb.tcp.port=5555`, `persist.adb.tcp.port=5555`,
   and starts/restarts `adbd`.
7. `adb connect IP:5555` returns `device` (no RSA prompt because
   `ro.adb.secure=0`).

The full protocol and reverse-engineering notes are in [`TECHNICAL.md`](TECHNICAL.md).

## Persistence, cleanup and recovery

The script leaves `/sdcard/runin_config` on the projector, so ADB is brought up
again on every reboot.

To undo (after running `adb root` on the debuggable build):

```bash
adb -s 192.168.1.176:5555 root
adb -s 192.168.1.176:5555 shell '
  rm -f /sdcard/runin_config
  settings put global adb_enabled 0
  setprop service.adb.tcp.port ""
  setprop persist.adb.tcp.port ""
  setprop persist.sys.usb.config mtp
  setprop ctl.stop adbd
'
```

If something is interrupted before the reboot, the config may already be written;
simply rerun the script or reboot manually. TCP 1234 remains available for
recovery if a later step fails.

## Security notes

- The vendor debug console on TCP 1234 and the dbgs server on TCP 65529 are
  **unauthenticated**. Keep the projector on a trusted LAN and block them at the
  router/firewall if they are not needed.
- This repo only writes a boot-time ADB config; it does not modify system/vendor
  partitions or install anything on the device.
- The script is intentionally narrow: it verifies the boot hook and writes one
  known config line before rebooting.

## Files

| File | Purpose |
|---|---|
| [`enable_adb.py`](enable_adb.py) | End-to-end deterministic ADB enabler |
| [`TECHNICAL.md`](TECHNICAL.md) | Protocol / reverse-engineering notes |
| [`LICENSE`](LICENSE) | MIT |

## References

- [`probonopd/china-android-tv-deshittify`](https://github.com/probonopd/china-android-tv-deshittify) —
  prior research on these Hotack/H726 ADT-3 projectors, including the CF-Vision
  console on TCP 1234 and the separate `dbgserver` notes.
