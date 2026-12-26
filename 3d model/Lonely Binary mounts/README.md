# Lonely Binary mounts for the card sorter

Adapted from the mault card sorter model, Copyright (c) 2026 Kenneth Bass, and shared under the same [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/) license (see [`../LICENSE`](../LICENSE)). Changes from the original are listed below.

These bottom parts fit a **Lonely Binary ESP32-S3 expansion base** (40 x 64 mm holes) and a **Lonely Binary PCA9685 servo controller** (24 x 56 mm holes), with 3 sorting modules and the newest base frames. Both boards sit on one plate, and the frame drops over them with the boards already mounted.

![Both boards on one plate inside the double tall frame](preview.png)

## Which file to print

`Card Sorter - H3C newest frames, one plate + one-piece tall frame.3mf` is the current design, laid out for a Bambu Lab H3C (330 x 320 mm). Don't auto-arrange it: the wings print with their hinges assembled.

| Bed | Parts | Time | Filament |
|---|---|---|---|
| H3C 1 | Plate for both boards, double tall frame | about 5 h 50 min | 139 g |
| H3C 2 | 4 short frames, 4 side panels, 32 pins (30 needed) | about 6 h 35 min | 200 g |
| H3C 3 | Generic plate, end plate, 6 side wings, end wing | about 5 h 55 min | 162 g |

It slices without errors and passed 3D fit checks, but **this version has not been test printed**. Print H3C 1 first and check that the boards fit. The tightest spot is the ESP32 board, with just under 1 mm at its front and back.

The two STL files are the plate and the double tall frame on their own. They only work together: stock tall frames block the boards, and the screw holes are in different places.

`tray version for one-piece frames/` is the previous design, for the older frames with solid sides. Its parts don't mix with these.

## Changes from the original

- Plate: the ESP32 and servo controller plates are one piece, with four M4 risers and nut pockets per board. USB faces the open back.
- Double tall frame: the two back "base frame module (tall, open)" parts fused into one. Its bottom lips are notched around the boards, and its four screw lugs sit about 20 mm further back.
- Wings: M2x6 cap screws with M2 nuts. The originals are 2.5 mm holes that an M3 screw cuts its own thread into.
- Labels: "Left" and "Right" on the plates are swapped to match the wings. "Left" is the sorter's own left, which is on your right when you stand at the front.
- Short frames, side panels and pins are unchanged.

## Hardware

| Where | Qty | Screw | Nut |
|---|---|---|---|
| Wings to plates | 14 | M2x6 | M2, from under the plate |
| Boards to the plate | 8 | M4x10 or x12 | M4, from under the plate |
| Frames to plates | 8 | M3x6 or x8 | M3, in the frames |
| Side panels to the double tall frame | 8 | M3x6 | M3 |

The 5 mm pockets with a 2.5 mm hole on the wings are for optional 5x2 mm magnets, not screws.

## Assembly order

1. Press the M4 nuts into the plate and screw both boards on. The I2C wires can go on now too.
2. Put M3 nuts in the lugs of the double tall frame.
3. Lower the frame over the boards and fasten it with four M3 screws from below.
4. Pin a short frame on top of the back column. The other three make the two front columns: two stacked, then one.
5. Dry-fit everything before gluing the pins.

## Wiring (3 modules)

The stock ESP32-S3 firmware already matches these boards, so there are no firmware changes. The wiring comes from the firmware source and Lonely Binary's documentation and has not been confirmed on real hardware.

| From | To |
|---|---|
| PCA9685 VCC | ESP32 3V3 (not 5V) |
| PCA9685 GND | ESP32 GND |
| PCA9685 SDA | GPIO 8 |
| PCA9685 SCL | GPIO 9 |
| PCA9685 OE, V+ header pins | Leave empty |
| Module 1, 2, 3 sensor OUT | GPIO 4, 5, 6 |
| Hopper sensor OUT | GPIO 16 |
| All sensor VCC and GND | 3V3 and GND, shared through two 5-way Wago connectors |

| Servo channel | Use |
|---|---|
| 0, 1, 2 | Module 1: bottom, paddle, pusher |
| 3, 4, 5 | Module 2 |
| 6, 7, 8 | Module 3 |
| 15 | Feeder |

- Servo power: a 5 V 3 A USB-C wall adapter or a 6 V 3 A supply on the screw terminal, never both and never above 6 V. Don't bridge the "V+ TO VCC" pads.
- Flash from <https://mault.xyz/build> in Chrome or Edge. If the board isn't detected, try its other USB-C port. In Calibration, choose 3 modules and the Standard channel layout.

## Status and next steps

- Printed and assembled: an earlier M3 version on the one-piece frames, with the servo and generic plate wing holes drilled to about 2.5 mm. On that set, fit each wing to the edge marked with the opposite word.
- Next: wire the I2C, servos and sensors, flash the firmware, then calibrate. The sensor model still needs checking for 3.3 V support and pin order.
- Idea for later: sleeved cards. The card space is 65 x 90 mm and would need to be about 68 x 93 mm. Test the hopper and feeder first, since feeding sleeves one at a time is the main risk.
