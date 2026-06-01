# SL2619 BLE / Bluetooth bring-up (M.2 combo, Astra v2.4.0)

> **Status (2026-06-01): revB pin-mux blocker RESOLVED by Astra v2.4; BLE is
> functional.** `systemctl restart brcm_bt_start.service` + `hciconfig hci0 up`
> → `UP RUNNING`, `errors:0`; an active `bluetoothctl scan` discovered ~15 real
> LE devices (with manufacturer-data + RSSI) with the adapter **staying UP,
> `errors:0`, no power-down under load.** BR/EDR + LE central/scan confirmed.
> One **OPEN item** remains: the chip auto-powered-down once after boot (§3.2) —
> verify whether it recurs each boot (a clean `reboot` test) so you needn't
> restart `brcm_bt_start` manually.

Bring-up companion to
[`sl2619-postrecovery-bringup.md`](sl2619-postrecovery-bringup.md) (network +
SSH first). Targets the **M.2 daughter-card** Wi-Fi/BT combo on the SL2619 RDK.

---

## 0. TL;DR

- **v2.4 fixed the revB pin-mux** (Synaptics support + boot `RELEASE_NOTE`: revA/B/C). Pre-v2.4 there was *no* `hci*`; now there is.
- At **boot**, `brcm_bt_start.service` → `brcm_patchram_plus` powers the chip on, downloads the `.hcd` patch at 3 Mbaud over `/dev/ttyS1`, and creates **`hci0`**. BlueZ caches its full v5.3 cap set (A2DP/HFP/GATT, **central + peripheral**, 16 ext-adv instances, Coded PHY). **This part works.**
- **But `hci0` can come up DOWN** and `hciconfig hci0 up` → `Connection timed out (110)`. A Broadcom chip **loses its RAM `.hcd` patch when `BT_REG_ON` drops** — so once powered down, `hciconfig up` (which re-powers but does **not** re-patch) talks to a dead/unpatched chip → garbage frames (`-84`) → driver powers off → `HCI_Reset` (0x1003) tx-timeout → the `-110`.
- **Recovery = re-power + re-patch** (`systemctl restart brcm_bt_start.service`), not `hciconfig up`. **Open:** what cuts `BT_REG_ON` in the first place (§3.2).

---

## 1. As-probed findings — 2026-06-01 (read-only SSH)

| Item | Value |
| --- | --- |
| Astra image | `scarthgap_6.12_v2.4.0` (kernel `6.12.62`) |
| DT model / compatible | `Synaptics SL2619 RDK` / `syna,sl2619-rdk syna,sl2619` |
| **BT transport** | **UART** — `hci0  Type: Primary  Bus: UART`, on **`/dev/ttyS1`** (`e5031000.uart`, `base_baud=6250000`) |
| BT BD address | wlan0 MAC **+ 1** (same combo module) |
| **Combo chip** | **SYN43711** — Wi-Fi fw `fw_sd_bcm43711.bin` (SDIO/mmc1, `bcmdhd`); BT patch `SYN43711A0_001.001.005.0019.0000_Generic_UART_37_4MHz…hcd` |
| BT patch firmware dir | **`/lib/firmware/bcm/`** (the patchram arg is the *dir* `/lib/firmware/bcm`; `/lib/firmware/brcm/` does not exist) |
| `BT_REG_ON` power | I²C GPIO expander at **`0-0044`** → `bluetooth-rfkill` platform driver (`/sys/bus/platform/devices/bt_reg_on`) |
| Attach service | **`brcm_bt_start.service`** (enabled, oneshot, `RemainAfterExit=yes`) → backgrounds `brcm_patchram_plus` |
| `hci0` admin state | **DOWN** (after a power-down); `hciconfig hci0 up` → `Connection timed out (110)` |
| `bluetoothd` / `bluealsa` | running; `bluetoothctl show` returns full **cached** caps (read at boot, pre power-down) |
| `rfkill` | BT not blocked; systemd-rfkill saved state `platform-bt_reg_on:bluetooth = 0` (unblocked) — **not** the culprit |

### Ground-truth corrections
A naive reading of older combo modules assumes BT-on-SDIO, `btbcm.ko`,
`/lib/firmware/brcm/*`, maybe `hci1`. The live board contradicts all four:
**BT is UART (`hci0`, ttyS1)**; only **Wi-Fi** is on SDIO1/mmc1; firmware is in
**`/lib/firmware/bcm/`**; the chip is **SYN43711**.

---

## 2. Board revision (revA vs revB) — not software-discoverable

Synaptics support: BT failed on **revB** (pin-mux), worked on **revA**; **Astra
2.3** = revB patch, **Astra 2.4** = both revs. Boot/CM52 `RELEASE_NOTE.txt`
confirms *"Support RDK revA, revB and revC board"*.

**This board's rev cannot be read in software** — `/proc/device-tree/model`,
`compatible`, and boot dmesg all return the rev-less `Synaptics SL2619 RDK`;
`fw_printenv` is absent and there is no board-ID EEPROM. **Read the PCB
silkscreen** (`REV A`/`REV B`) to know. Do **not** infer rev from "BT works" —
v2.4 fixes revB too, so an enumerating radio is not evidence of revA. For BT,
rev is now academic: v2.4 supports all revs uniformly, and this board's BT
**does** enumerate + patch.

---

## 3. Root cause — what we know, and the one open question

### 3.1 Confirmed (from the logs)
1. **Boot bring-up succeeds.** `brcm_patchram_plus` sets 3 Mbaud, downloads the
   50 KB `.hcd` cleanly (`Done setting baudrate`, `Done setting line discpline`),
   `--enable_hci` creates `hci0`, BlueZ reads the full cap set. The revB pin-mux
   fix is real.
2. **The radio gets powered down.** `bluetooth_set_power: onoff = 0` (driver
   drops `BT_REG_ON`) appears in the logs with *no* preceding error.
3. **A Broadcom chip loses its RAM `.hcd` patch when `BT_REG_ON` drops.** So
   after a power-down the chip is off/unpatched.
4. **`hciconfig hci0 up` cannot recover it.** It re-powers but does **not**
   re-download the patch, and a stale `patchram` may still own `/dev/ttyS1`.
   Driving an unpatched/dead chip yields garbage on the UART
   (`Frame reassembly failed (-84)`), the driver powers off again, and
   `HCI_Reset`/`Read_Local_Version` (opcode `0x1003`) tx-times-out → the
   `Connection timed out (110)`. **The `-84` is a symptom of the dead chip, not
   the cause of the power-down.**

### 3.2 OPEN — what cuts `BT_REG_ON`?
Unknown. Something deasserts `BT_REG_ON` after boot with no error in front of the
first event. Candidates not yet ruled out: a power-mgmt policy in the
`bluetooth-rfkill` / `bluesleep` LPM driver, an autosuspend on the shared
I²C-expander rail (`0-0044` also feeds `sdhci`/`mdio` consumers), or a
`bluetoothd` action after the boot-time codec-cap read failures. **Until this is
known, "restart fixes it" may be only temporary** — which is exactly what the
stay-up test in §4 checks.

### 3.3 Demoted hypothesis (kept for the record)
*"3 Mbaud is a non-integer divisor of the 6.25 MHz `base_baud` → framing skew."*
**Unlikely:** the 50 KB `.hcd` transferred cleanly at 3 Mbaud at boot (gross
skew would have corrupted it), and alternate baud rates / `hciattach`
permutations were already tried historically. Do not lead with a baud change.

---

## 4. Recovery experiment + stay-up test (RUN ON BOARD)

A bare `hciconfig hci0 up` is known to fail. Re-power + re-patch instead:

```sh
# board
systemctl stop bluetooth                    # release the adapter from BlueZ
systemctl restart brcm_bt_start.service     # kills stale patchram, re-powers BT_REG_ON,
                                            #   re-downloads the .hcd, re-attaches H4 → fresh hci0
sleep 3
hciconfig hci0 up
hciconfig hci0                              # expect: UP RUNNING
```

**Stay-up test (this is the real verdict, per §3.2):**
```sh
# board — does it survive past ~30-60 s and under load, or self-power-down again?
sleep 45; hciconfig hci0                    # still UP RUNNING? or back to DOWN?
systemctl start bluetooth
bluetoothctl show | grep -i powered         # expect: Powered: yes
timeout 8 bluetoothctl scan on              # expect discovery lines, no Frame-reassembly/power-down
dmesg | tail -n 30                          # check for a fresh `onoff = 0` / `-84`
```

- **Stays UP past 45 s + survives scan → genuinely usable.**
- **Bounces back to DOWN unprompted → §3.2 power-mgmt trigger is live.** Capture
  `dmesg | grep -iE 'set_power|onoff|rfkill|bluesleep|-84'` around the drop —
  that's the next thing to chase (LPM/autosuspend disable, not baud).

---

## 5. BLE peripheral test (only after §4 stays up)

To run the board as a BLE **peripheral** (advertise + GATT notify), a userspace
HCI library such as [pybleno](https://github.com/Adam-Langley/pybleno) opens an
`HCI_CHANNEL_USER` socket and claims the adapter **exclusively** — so it wants
the *opposite* state from §4: adapter **DOWN**, `bluetoothd` **not** holding it.
**Note:** if §3.2 is unresolved, the chip may power down under an exclusive
claim too — get §4 stable first.

```sh
# board — hand the (patched, powered) radio to the peripheral library
systemctl stop bluetooth
hciconfig hci0 down                         # HCI_CHANNEL_USER needs the device DOWN (patch still resident)
pip3 install pybleno --break-system-packages
# pybleno needs small patches for Python 3.12 / kernel 6.x (BluetoothHCI.py socket handling)
```

Then run your advertiser against `hci0` and subscribe from a phone (e.g. nRF
Connect) acting as central. Confirm advertising starts and GATT notifications
reach the central with the adapter staying `UP`, `errors:0`.

---

## 6. Diagnostics reference (RUN ON BOARD, read-only)

```sh
# board
hciconfig -a                                              # transport, BD addr, state
ps w | grep -iE 'patchram|hciattach|btattach' | grep -v grep   # stale attach holding ttyS1?
systemctl status brcm_bt_start.service --no-pager
journalctl -u brcm_bt_start.service -b --no-pager | tail -n 40
journalctl -b --no-pager | grep -iE 'set_power|onoff|rfkill|bluesleep|-84|0x1003|codec' | tail -n 40
cat /var/lib/systemd/rfkill/platform-bt_reg_on:bluetooth  # 0 = unblocked (saved across reboot)
ls -la /lib/firmware/bcm/SYN43711*.hcd                    # the patch file the service points at
```

The attach service (for reference):
```ini
# /usr/lib/systemd/system/brcm_bt_start.service  (oneshot, RemainAfterExit=yes)
ExecStartPre=/bin/sh -c 'rfkill unblock bluetooth'
ExecStart=/bin/sh -c '/usr/bin/brcm_patchram_plus -d --tosleep=300000 --baudrate 3000000 \
    --use_baudrate_for_download --no2bytes --enable_hci --patchram /lib/firmware/bcm /dev/ttyS1 &'
```

---

## 7. Hardware/driver reference (as-built)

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
`sdhci`/`mdio` consumers — relevant when chasing the §3.2 power-down trigger.

---

## References
- Prerequisite: [`sl2619-postrecovery-bringup.md`](sl2619-postrecovery-bringup.md) (network + SSH)
- Synaptics support (2026-06-01): revB pin-mux fixed in Astra 2.3 (patch) / 2.4 (both revs).
- Astra SDK docs: <https://synaptics-astra.github.io/doc/v/latest/>
- pybleno (userspace BLE peripheral): <https://github.com/Adam-Langley/pybleno>
