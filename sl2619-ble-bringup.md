# SL2619 BLE / Bluetooth bring-up (M.2 combo, Astra v2.4.0)

> **Status (2026-06-01): WORKING, proven end-to-end.** The revB pin-mux blocker
> is **resolved by Astra v2.4.0**. The M.2 combo's BT (`hci0`, UART, SYN43711)
> enumerates + firmware-patches at boot; `bluetoothctl scan` discovers real LE
> devices under load with no power-down; and **pybleno advertised a peripheral, a
> phone connected, subscribed to char `0xFFB2`, and received `5A A5 01 00`** — a
> full GATT-notify wire contract, on real hardware. §1 is the copy-paste recipe;
> §3 explains why each non-obvious step is needed.

Bring-up companion to
[`sl2619-postrecovery-bringup.md`](sl2619-postrecovery-bringup.md) (get the board
networked + SSH-reachable first). Targets the **M.2 daughter-card** Wi-Fi/BT
combo on the SL2619 RDK. Examples use the SSH alias `myboard-sl2619` and the
advertised name `MyPeripheral` — substitute your own.

---

## 0. TL;DR (what works, and the four gotchas)

- **v2.4 fixed the revB pin-mux.** Pre-v2.4 there was *no* `hci*`; now `hci0`
  enumerates + patches at boot via `brcm_bt_start.service`.
- **BLE works in both roles:** central (`bluetoothctl scan`) and **peripheral**
  (pybleno advertise + GATT notify), confirmed end-to-end.
- The four traps that the recipe handles (each cost a debugging round):
  1. **Patch lives in chip RAM** — if `BT_REG_ON` drops, `hci0` goes DOWN and a
     bare `hciconfig up` can't recover (it re-powers but can't re-patch).
     Recovery = `systemctl restart brcm_bt_start.service` (§3.2).
  2. **Mandatory `hciconfig up`→`down` reset cycle** before pybleno, or it fails
     with `Command Disallowed` (§3.3).
  3. **Board Python has no `pip`** → pybleno is staged manually (§1a).
  4. **Board Python has no `fcntl`** → a ctypes shim is staged (§1a, §3.4).

---

## 1. The working recipe

### 1a. One-time host-side staging (pybleno + fcntl shim + runner)

The board can't `pip install` (no `pip`/`ensurepip`), so prepare pybleno on the
host and `scp` the package tree onto the board's `PYTHONPATH`. You need three
things on the board:

1. **A patched pybleno** — pybleno (pure-Python, no deps) needs small edits to
   `pybleno/hci_socket/BluetoothHCI/BluetoothHCI.py` for Python 3.12 / kernel
   6.x (socket constructor + buffer-handling changes). Upstream:
   <https://github.com/Adam-Langley/pybleno>.
2. **An `fcntl` shim** — the board's Yocto Python ships no `fcntl` module.
   pybleno only references `fcntl.ioctl` (and its `device_up` ioctl path is
   unused under `HCI_CHANNEL_USER`), so a tiny `ctypes`-backed `ioctl` shim saved
   as `fcntl.py` on the `PYTHONPATH` satisfies `import fcntl` (§3.4).
3. **An advertiser script** — your own peripheral runner (built on pybleno's
   `Bleno` API) that advertises a service and pushes GATT notifications.

```bash
# host — download pybleno (pure-Python, no deps) and unpack
python3 -m pip download pybleno --no-deps -d /tmp/dl
( cd /tmp/dl && tar xzf pybleno-*.tar.gz )
# ...apply the Py3.12/kernel-6.x edits to pybleno/hci_socket/BluetoothHCI/BluetoothHCI.py...

# stage to the board: patched pybleno pkg, fcntl shim, your advertiser script
scp -r /tmp/dl/pybleno-*/pybleno   myboard-sl2619:/tmp/pylibs/
scp fcntl_shim.py                  myboard-sl2619:/tmp/pylibs/fcntl.py
scp ble_advertise.py               myboard-sl2619:/tmp/
```

> `/tmp` is **volatile** — for a reboot-durable setup, stage to
> `/mnt/sdcard/pylibs/` instead and point `PYTHONPATH` there.

### 1b. Board-side bring-up (every boot / before each pybleno run)

```sh
# board (ssh myboard-sl2619)
systemctl stop bluetooth                    # pybleno needs exclusive control, not BlueZ
systemctl restart brcm_bt_start.service     # re-power + re-patch the chip; leaves hci0 DOWN
hciconfig hci0 up                           # REQUIRED kernel HCI Reset/init (else 'Command Disallowed' — §3.3)
hciconfig hci0 down                         # release for pybleno's HCI_CHANNEL_USER claim
```

### 1c. Run the peripheral + phone test

```sh
# board — advertise; a TTY lets ENTER fire repeat notifies
PYTHONPATH=/tmp:/tmp/pylibs python3 /tmp/ble_advertise.py --hci hci0 --timeout-s 120
#   example wire contract: name=MyPeripheral  adv-svc=0x00FB  primary=0xFFB0  notify=0xFFB2  payload=5A A5 01 00
```

On the phone (**nRF Connect**): scan → **MyPeripheral** → connect → expand
service **`0xFFB0`** → enable notifications on char **`0xFFB2`**. The board
auto-sends `5A A5 01 00` on subscribe; press **ENTER** for each subsequent notify.

### 1d. Confirmed output (2026-06-01, this is what success looks like)

```
BLE state = poweredOn
advertising as 'MyPeripheral' on hci0, primary svc 0xFFB0
advertising started, waiting up to 120.0 s for a subscriber
central connected (<central-mac>)
central subscribed to FFB2
subscriber attached to 0xFFB2
dispense notify sent (5aa50100)        # auto on subscribe
dispense notify sent (5aa50100)        # each ENTER
```
Phone receives `5A-A5-01-00` on FFB2. **End-to-end proven.**

![nRF Connect: connected peripheral showing advertised service 00FB, primary service FFB0, notify characteristic FFB2 with Last Read 5AA5 0100](nrf-connect-working.jpg)

> nRF Connect on the phone, connected: advertised service `00FB`, primary
> service `FFB0`, char `FFB2` (Notify) with `Last Read 5AA5 0100`. (The
> advertised name shown in the capture is the project's own; substitute your
> `MyPeripheral`-equivalent.)

---

## 2. As-probed findings — 2026-06-01 (read-only SSH)

| Item | Value |
| --- | --- |
| Astra image | `scarthgap_6.12_v2.4.0` (kernel `6.12.62`) |
| DT model / compatible | `Synaptics SL2619 RDK` / `syna,sl2619-rdk syna,sl2619` |
| **BT transport** | **UART** — `hci0  Type: Primary  Bus: UART`, on **`/dev/ttyS1`** (`e5031000.uart`, `base_baud=6250000`) |
| BT BD address | wlan0 MAC **+ 1** (same combo module) |
| **Combo chip** | **SYN43711** — Wi-Fi fw `fw_sd_bcm43711.bin` (SDIO/mmc1, `bcmdhd`); BT patch `SYN43711A0_001.001.005.0019.0000_Generic_UART_37_4MHz…hcd` |
| BT patch firmware dir | **`/lib/firmware/bcm/`** (patchram arg is the *dir*; `/lib/firmware/brcm/` does not exist) |
| `BT_REG_ON` power | I²C GPIO expander at **`0-0044`** → `bluetooth-rfkill` platform driver (`/sys/bus/platform/devices/bt_reg_on`) |
| Attach service | **`brcm_bt_start.service`** (enabled, oneshot, `RemainAfterExit=yes`) → backgrounds `brcm_patchram_plus` at 3 Mbaud |
| `bluetoothd` / `bluealsa` | present + enabled; stop `bluetooth` before pybleno |
| Board Python | 3.12.x — **no `pip`/`ensurepip`, no `fcntl` module** |
| LE caps (hci0) | `<LE support>`, `<LE and BR/EDR>`; advertising states supported (central + peripheral) |

### Ground-truth note
A naive reading of older combo modules assumes BT-on-SDIO, `btbcm.ko`,
`/lib/firmware/brcm/*`, maybe `hci1`. The live board contradicts all four:
**BT is UART (`hci0`, ttyS1)**; only **Wi-Fi** is on SDIO1/mmc1; firmware is in
**`/lib/firmware/bcm/`**; the chip is **SYN43711**.

---

## 3. Why each step — root cause & gotchas

### 3.1 Boot bring-up succeeds (the pin-mux fix is real)
At boot, `brcm_bt_start.service` → `brcm_patchram_plus --enable_hci --patchram
/lib/firmware/bcm /dev/ttyS1` powers the chip on, downloads the `.hcd` at
3 Mbaud (`Done setting baudrate` / `Done setting line discpline`), and creates
`hci0`. BlueZ reads the full v5.3 cap set. v2.4's boot firmware carries the
revB pin-mux fix (CM52 `RELEASE_NOTE.txt`: *"Support RDK revA, revB and revC"*).

### 3.2 The patch lives in chip RAM → recovery is a service restart, not `up`
The `.hcd` is downloaded into the controller's RAM and is **lost whenever
`BT_REG_ON` drops** (the chip powers off). Once that happens, `hci0` is DOWN and
a bare `hciconfig hci0 up` **cannot** recover it: it re-powers the chip but does
not re-download the patch, so it drives an unpatched/dead controller →
`Frame reassembly failed (-84)` → driver powers off again → `HCI_Reset` (opcode
`0x1003`) tx-timeout → `Can't init device hci0: Connection timed out (110)`.
**Recovery = `systemctl restart brcm_bt_start.service`** (kills the stale
patchram holding `/dev/ttyS1`, re-powers, re-downloads `.hcd`, re-attaches).

### 3.3 The mandatory `up`→`down` reset cycle (`Command Disallowed`)
A freshly patchram-attached controller has **not** had a kernel HCI Reset.
pybleno's `HCI_CHANNEL_USER` advertising sequence then fails with
`RuntimeError: BLE advertising error: Exception('Command Disallowed')` (HCI
0x0C). `hciconfig hci0 up` runs the kernel reset+init; `hciconfig hci0 down`
hands the now-reset (still patched) controller to pybleno. Confirmed both ways:
without the cycle → `Command Disallowed`; with it → `advertising started`.

### 3.4 No `pip`, no `fcntl` on the board
The Yocto Python 3.12 ships without `pip`/`ensurepip` (→ stage pybleno manually,
§1a) and without the `fcntl` module. pybleno only calls `fcntl.ioctl`; its
`device_up` ioctl path is unused (under `HCI_CHANNEL_USER` the kernel auto-ups
the controller), so a small `ctypes`-backed `ioctl` shim saved as `fcntl.py` on
the `PYTHONPATH` satisfies `import fcntl`.

### 3.5 OPEN — what cuts `BT_REG_ON` after boot?
`bluetooth_set_power: onoff = 0` deasserts `BT_REG_ON` at **boot +22 s** (no
preceding error) — which is why `hci0` was found DOWN before anyone touched it.
The §1b `brcm_bt_start` restart recovers it for a session, but the boot-time
trigger is unconfirmed. Candidates: a power-mgmt policy in the
`bluetooth-rfkill`/`bluesleep` LPM driver, or autosuspend on the shared `0-0044`
I²C-expander rail (also feeds `sdhci`/`mdio`). **To close:** on a clean
`reboot`, check `hciconfig hci0` *without* restarting anything — if DOWN, add a
`brcm_bt_start` restart (or an LPM/autosuspend disable) to the boot path so it
never needs manual intervention.

### 3.6 Demoted hypothesis (for the record)
*"3 Mbaud is a non-integer divisor of the 6.25 MHz `base_baud` → framing skew."*
**Unlikely:** the 50 KB `.hcd` transferred cleanly at 3 Mbaud at boot, and
alternate baud rates were already tried historically. The `-84` is a symptom of
the unpatched chip (§3.2), not a baud problem.

---

## 4. Board revision (revA vs revB) — not software-discoverable

Synaptics support: BT failed on **revB** (pin-mux), worked on **revA**; **Astra
2.3** = revB patch, **2.4** = both revs. This board's rev **cannot be read in
software** — `/proc/device-tree/model`, `compatible`, and boot dmesg all return
the rev-less `Synaptics SL2619 RDK`; `fw_printenv` is absent and there is no
board-ID EEPROM. **Read the PCB silkscreen** if you need it. Do **not** infer
rev from "BT works" — v2.4 fixes revB too, so an enumerating radio is not
evidence of revA. For BT, rev is now academic.

---

## 5. Diagnostics reference (read-only)

```sh
# board
hciconfig -a                                              # transport, BD addr, state
ps w | grep -iE 'patchram|hciattach|btattach' | grep -v grep   # attach holding ttyS1?
systemctl status brcm_bt_start.service --no-pager
journalctl -u brcm_bt_start.service -b --no-pager | tail -n 40
journalctl -b --no-pager | grep -iE 'set_power|onoff|rfkill|bluesleep|-84|0x1003|codec' | tail -n 40
cat /var/lib/systemd/rfkill/platform-bt_reg_on:bluetooth  # 0 = unblocked (saved across reboot)
ls -la /lib/firmware/bcm/SYN43711*.hcd                    # the patch file the service points at
PYTHONPATH=/tmp:/tmp/pylibs python3 -c 'import pybleno, fcntl; print("imports OK")'  # staging sane?
```

The attach service (for reference):
```ini
# /usr/lib/systemd/system/brcm_bt_start.service  (oneshot, RemainAfterExit=yes)
ExecStartPre=/bin/sh -c 'rfkill unblock bluetooth'
ExecStart=/bin/sh -c '/usr/bin/brcm_patchram_plus -d --tosleep=300000 --baudrate 3000000 \
    --use_baudrate_for_download --no2bytes --enable_hci --patchram /lib/firmware/bcm /dev/ttyS1 &'
```

| Symptom | Cause | Fix |
| --- | --- | --- |
| `hciconfig up` → `Connection timed out (110)` | chip powered down, patch lost | `systemctl restart brcm_bt_start.service` (§3.2) |
| pybleno → `Command Disallowed` | no kernel HCI Reset since attach | `hciconfig hci0 up && hciconfig hci0 down` first (§3.3) |
| `No module named 'fcntl'` / `'pybleno'` | staging missing / wrong `PYTHONPATH` | re-do §1a; use `PYTHONPATH=/tmp:/tmp/pylibs` |
| pybleno bind fails / `Device or resource busy` | `hci0` UP or held by BlueZ | `systemctl stop bluetooth; hciconfig hci0 down` |
| `hci0` DOWN after a reboot | §3.5 boot trigger | §1b restart; consider a boot-path fix |

---

## 6. Hardware/driver reference (as-built)

```
M.2 daughter-card combo: SYN43711 (Broadcom-class Wi-Fi/BT)
├── Wi-Fi → SDIO1 / mmc1   bcmdhd (bcmsdh_sdmmc), SDIO 06CB:AABF
│            fw /lib/firmware/  fw_sd_bcm43711.bin + bcmdhd_sd_43711.cal + bcmdhd_clm_43711.blob
└── BT    → UART /dev/ttyS1 (e5031000, base_baud 6250000)   hci_uart (H4/BCSP)
             patch /lib/firmware/bcm/SYN43711A0_…_UART_37_4MHz…hcd  (loaded into chip RAM)
             power: BT_REG_ON via I²C expander 0-0044 → bluetooth-rfkill driver
             attach: brcm_bt_start.service → brcm_patchram_plus → hci0 (BD = wlan0 MAC + 1)
```
Combo caveat: Wi-Fi + BT share one module. The `0-0044` expander also feeds
`sdhci`/`mdio` consumers — relevant when chasing the §3.5 power-down trigger.

---

## 7. Remaining work

1. **Wire the real notify into your app.** Replace any stdout/mock dispense path
   with a real pybleno `notify` call. Design note: pybleno needs `hci0` **DOWN +
   HCI_CHANNEL_USER (exclusive)** while a BlueZ-managed flow (`bluetoothctl`)
   wants it **UP/managed** — so the notify client's bind/release lifecycle (incl.
   the §3.3 reset cycle) must slot cleanly into your application's flow.
2. **Close §3.5** — clean-`reboot` check; add a boot-path fix if `hci0` comes up DOWN.
3. **Persist staging** — copy `pybleno/` + `fcntl.py` (+ runner) to `/mnt/sdcard/`
   so it survives reboot (`/tmp` is volatile).

---

## References
- Prerequisite: [`sl2619-postrecovery-bringup.md`](sl2619-postrecovery-bringup.md) (network + SSH)
- Synaptics support (2026-06-01): revB pin-mux fixed in Astra 2.3 (patch) / 2.4 (both revs).
- pybleno (userspace BLE peripheral): <https://github.com/Adam-Langley/pybleno>
- Astra SDK docs: <https://synaptics-astra.github.io/doc/v/latest/>
