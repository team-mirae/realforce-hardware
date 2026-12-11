# RealForce Compact (JIS)

| | |
| --- | --- |
| Model | Realforce 91UBK-S, Japanese (JIS) layout, tenkeyless, black |
| Model number | NG01BS |
| USB ID | `0853:0200`, reports as "RealForce Compact" |
| Main PCB | Topre 39-NF-0101C, lead-free (鉛フリー), sticker `NG0104C-A 30703 0122` |
| Disassembly date | 2026-12-11 (in progress) |

Details are taken from the label on the bottom of the case ([`images/assembled.jpg`](images/assembled.jpg), [`images/closeup-1.jpg`](images/closeup-1.jpg)). The serial number is redacted.

## Main PCB (bottom side)

- One board carries the key matrix and the controller. The bottom side shows the capacitive pads, numbered per key, with white arrows printed next to the screws that hold it to the case.
- FG: the frame-ground screw near the top edge, next to SW1 (a 4-pad footprint) and L1 (an axial inductor).
- The USB cable enters at the top left through a snap-on ferrite core. Its ground lead is a red crimp lug screwed to the case.

## Controller (top side, above the F-row)

Visible from the top once the top case is off, with the keycaps still in place:

- MCU: 64-pin QFP covered by a white sticker reading `NF01 03`, likely the firmware ID. It is clocked by a 6.000 MHz resonator (KSS).
- TP1684: Topre's capacitive sense IC.
- Z1 74LVC138A (3-to-8 decoder), Z2 74LV07A (open-drain buffer), Z5 74LV4051A (8-channel analog mux).
- Z4 74LV4051A: a second mux on the small board section at the top right, above Print Screen / Scroll Lock / Pause.
- CN1: 4-pin USB cable header. CN2: unpopulated header, plus two unpopulated 4-hole pads nearby.

## Disassembly

1. The bottom case has no screws. It is held by four plastic latches along the bottom of the back edge: nudge each one free with a flat-head screwdriver and the case slides off (`snapshot-1`). The main PCB stays attached to the key housing, bottom side facing up (`snapshot-2`, `snapshot-3`, `snapshot-5`).
2. From the top, with the top case off, the controller strip above the F-row is exposed (`snapshot-4`).

## Images

- `images/assembled.jpg`: the assembled keyboard, bottom view
- `images/snapshot-n.jpg`: wide shots of each disassembly stage, in order
- `images/closeup-n.jpg`: close-ups of components, in order: the label (1), the main PCB's bottom side (2–5, 11–12) and the controller strip (6–10)

The serial number is blacked out. Photo metadata is stripped.
