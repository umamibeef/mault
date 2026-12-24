# Lonely Binary mounts for the card sorter

Adapted from the mault card sorter model, Copyright (c) 2026 Kenneth Bass, and shared under the same [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/) license (see [`../LICENSE`](../LICENSE)). Changes from the original are listed below.

These bottom parts fit a **Lonely Binary ESP32-S3 expansion base** (40 x 64 mm holes) and a **Lonely Binary PCA9685 servo controller** (24 x 56 mm holes), with 3 sorting modules and the older one-piece frames (two columns per piece, solid sides, open back).

## Which file to print

`Card Sorter - H3C bottom parts (one-piece frames, M2 wing screws + nuts).3mf` is the current design, laid out for a Bambu Lab H3C (330 x 320 mm). Don't auto-arrange it: the wings print with their hinges assembled.

| Bed | Parts | Time | Filament |
|---|---|---|---|
| H3C 1 | Servo controller plate, ESP32 base plate, ESP32 tray, generic plate, 6 side wings | about 6 h 35 min | 186 g |
| H3C 2 | End plate, end wing | about 1 h 35 min | 44 g |

It slices without errors and passed 3D fit checks, but **this version has not been test printed**. Print H3C 2 first to check the M2 nut fit.

The separate STL and STEP files are older: they have the old left/right labels, and the servo plate has 2.5 mm M3 wing holes, not M2 nut pockets.

## Changes from the original

- Servo controller plate: four M4 risers with nut pockets for the PCA9685 board.
- ESP32 mount: a base plate plus a separate tray, so USB faces the open back. The frame's inner ledge leaves no room for a one-piece version.
- Wings: M2x6 cap screws with M2 nuts. The originals are 2.5 mm holes that an M3 screw cuts its own thread into.
- Labels: "Left" and "Right" on the plates are swapped to match the wings. "Left" is the sorter's own left, which is on your right when you stand at the front.

## Hardware

| Where | Qty | Screw | Nut |
|---|---|---|---|
| Wings to plates | 14 | M2x6 | M2, from under the plate |
| Servo controller to its plate | 4 | M4x10 or x12 | M4, from under the plate |
| ESP32 board to tray | 4 | M4x10 or x12 | M4, from under the tray |
| Tray to ESP32 base plate | 4 | M3x8, x10 or x12 | M3, from under the plate |
| Frames to plates | 8 | M3x6 or x8 | M3, in the frames |

The 5 mm pockets with a 2.5 mm hole on the wings are for optional 5x2 mm magnets, not screws.

## Assembly order

1. Press the nuts into the plates and tray.
2. Bolt the frames to the plates.
3. Screw the ESP32 board to the tray with its USB end at the "USB" label, then slide the tray in through the open back and screw it down.
4. Lower the servo controller in last. Its connectors catch on the frame's ledge if it goes in first. The two screws beside the servo pins are a tight fit.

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

- Printed and assembled: the earlier M3 version, with the servo and generic plate wing holes drilled to about 2.5 mm. On that set, fit each wing to the edge marked with the opposite word.
- Next: wire the I2C, servos and sensors, flash the firmware, then calibrate. The sensor model still needs checking for 3.3 V support and pin order.
- Idea for later: sleeved cards. The card space is 65 x 90 mm and would need to be about 68 x 93 mm. Test the hopper and feeder first, since feeding sleeves one at a time is the main risk.
