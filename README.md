# SL2619 recovery & bring-up

Field-tested runbooks for recovering and bringing up a **Synaptics Astra Machina
SL2619** dev kit (SL2600-series, dual Cortex-A55) running the Astra **Scarthgap
6.12 v2.4.0** image. Every procedure here was **executed end-to-end and verified
on real hardware on 2026-06-01** — the notes call out the exact gotchas hit and
how each was resolved.

The trigger was a bricked board: a `.dtb` written directly into the eMMC boot
partitions corrupted the signed FIT boot images and left the device unreachable
over SSH and adb. These docs take it from "won't boot" back to a networked,
SSH-reachable, Bluetooth-capable Linux board.

## What's here

| Doc | What it does |
| --- | --- |
| [`sl2619-windows-recovery.md`](sl2619-windows-recovery.md) | Recover a bricked board: reflash the eMMC over USB Boot mode from a **Windows** host using `usb_boot_tool.py`. The core recipe. |
| [`sl2619-postrecovery-bringup.md`](sl2619-postrecovery-bringup.md) | Return a freshly flashed (bare) image to a working state: root password, hostname, **persistent Wi-Fi**, **SSH key auth**, NTP/timezone, microSD re-mount. |
| [`sl2619-ble-bringup.md`](sl2619-ble-bringup.md) | Bring up the M.2 combo-card **Bluetooth/BLE** (SYN43711 over UART), recover a powered-down `hci0`, and run a BLE peripheral test. |
| [`usb-tool/`](usb-tool/) | The `usb_boot_tool.py` flashing utility + bootstrap firmware (vendored, see below). |

**Recommended order:** recovery → post-recovery bring-up → BLE bring-up.

## Quick start (recovery)

On a **native Windows** host (not WSL) with Python 3.12+, `pyserial`, and `adb`:

```powershell
# 1. Download sl2619_scarthgap_6.12_v2.4.0.zip from the Synaptics SDK release
#    and unpack it into eMMCimg/ (see the recovery doc, §2.4).

# 2. Enter USB Boot mode (hold USB_BOOT, tap RESET, wait 2 s, release), then:
cd usb-tool
python usb_boot_tool.py --op run-sm --ddr-type ddr4
python usb_boot_tool.py --op emmc   --img-dir <ABSOLUTE path to eMMCimg>

# 3. Tap RESET to cold-boot, then verify:
adb kill-server; adb start-server; adb devices    # expect: sl2619   device
```

Full procedure, prerequisites, partition map, and troubleshooting:
[`sl2619-windows-recovery.md`](sl2619-windows-recovery.md).

## The eMMC image is not in this repo

The recovery requires the **`sl2619_scarthgap_6.12_v2.4.0.zip`** image bundle
(~1.4 GB unpacked). It is **not committed here** — it exceeds GitHub's file-size
limits and is Synaptics-distributed. Download it from the official release and
unpack into `eMMCimg/`:

- <https://github.com/synaptics-astra/sdk/releases/tag/scarthgap_6.12_v2.4.0>

(All assets are `.zip`. Grab the plain `sl2619_scarthgap_6.12_v2.4.0.zip` — not
the `nand`, `spi_boot`, `usb_boot`, `coralboard`, or `oobe` variants.)

## About `usb-tool/`

`usb-tool/` is a working copy of Synaptics' USB Boot Tool (the **`sl261x`
branch**), vendored here for convenience so the recovery is reproducible without
chasing the exact branch. It is **third-party software** — upstream and its
license live at:

- <https://github.com/synaptics-astra/usb-tool/tree/sl261x>

See [`usb-tool/README.md`](usb-tool/README.md) for the tool's own usage guide.

## Hardware / image targeted

- **Board:** Synaptics Astra Machina SL2619 RDK (DDR4, 2 GB).
- **Image:** Astra Scarthgap 6.12 **v2.4.0** → kernel `6.12.62`, Poky `5.0.9
  (scarthgap)`.
- **Host:** Windows 10/11 for flashing; Windows + WSL for post-recovery SSH.

> **Don't re-brick it:** never `seek`+`write` a `.dtb` (or any flat file) into
> `mmcblk0pN`. The boot partitions hold hash-verified, secure-boot-signed FIT
> images. To change the device tree, rebuild + re-sign in Yocto or use a runtime
> U-Boot overlay. See [`sl2619-windows-recovery.md`](sl2619-windows-recovery.md) §9.

## Disclaimer

These are personal field notes shared as-is, with no warranty. Reflashing eMMC
and editing boot configuration can render a board unbootable. Understand each
step before running it, and verify firmware/image sources yourself.
