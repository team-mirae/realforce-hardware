# REALFORCE RC1 (JIS)

| | |
| --- | --- |
| Model | REALFORCE RC1, Japanese (JIS) layout, 70% compact, wired + Bluetooth |
| Model number | `C1HJ`-series; exact SKU and revision not yet read from the bottom label |
| USB ID | `0853:031A`, reports as "REALFORCE C1H" (manufacturer "Topre") |
| Disassembly date | not yet opened |

## USB (read-only scan, 2026-12-19)

Read from the macOS IORegistry only. The keyboard was not opened and nothing was sent to it. Raw files and full
notes: [openhhkb `analysis/realforce-rc1-jis/usb-scan-20261219.md`](https://github.com/team-mirae/openhhkb/tree/main/analysis/realforce-rc1-jis).

- USB 2.0 device running at **Full Speed (12 Mbps)**, EP0 8 bytes, 500 mA. This fits the STM32L433 reported by a
  published teardown, whose on-chip USB is Full Speed only.
- No USB serial string. bcdDevice `0x0001`.
- Four HID interfaces: boot keyboard, NKRO + media keys, a vendor channel (usage page `0xFF00`, 64 bytes each way)
  and a mouse. Their report descriptors are byte-identical to the REALFORCE X1P's.
- HID country code 15 (Japan) on every interface.

## Still to do

1. Read and photograph the bottom label (SKU, revision). Black out the serial number before committing.
2. Teardown: the Bluetooth module's can marking, the three capacitive-sensing ICs, the MCU marking (expected
   STM32L433RCT6), and any SWD / BOOT0 pads.
