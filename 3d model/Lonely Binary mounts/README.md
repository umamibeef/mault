# Lonely Binary mounts for the card sorter

Adapted from the mault card sorter model, Copyright (c) 2026 Kenneth Bass, and shared under the same [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/) license (see [`../LICENSE`](../LICENSE)). Changes from the original are listed below.

These bottom parts are for 3 sorting modules on the newest base frames. There are two versions, and both use a **Lonely Binary PCA9685 servo controller** (24 x 56 mm holes):

- **Raspberry Pi 5** (this folder, current): the Pi drives the servo controller and sensors directly and runs the scanning.
- **ESP32-S3** (`ESP32 version/`): a Lonely Binary ESP32-S3 expansion base (40 x 64 mm holes).

In both, the two boards sit on one plate and the frame drops over them with the boards already mounted.

![Pi 5 and servo controller on one plate, with both power cables running out the back](preview.png)

## Which file to print

`Card Sorter - H3C Raspberry Pi 5 version.3mf` is laid out for a Bambu Lab H3C (330 x 320 mm). Don't auto-arrange it: the wings print with their hinges assembled.

| Bed | Parts | Time | Filament |
|---|---|---|---|
| H3C 1 | Plate for the Pi 5 and servo controller, double tall frame | about 5 h 50 min | 138 g |
| H3C 2 | 4 short frames, 4 side panels, 32 pins (30 needed) | about 6 h 35 min | 200 g |
| H3C 3 | Generic plate, end plate, 6 side wings, end wing | about 5 h 55 min | 162 g |

The ESP32 version differs only in H3C 1 (about 5 h 50 min, 139 g). Beds 2 and 3 are the same.

Both versions slice without errors and passed 3D fit checks, but **neither has been test printed**. Print H3C 1 first and check that the boards fit. The Pi 5 has at least 1 mm of room on every side, based on Raspberry Pi's mechanical drawing. The ESP32 board has just under 1 mm at its front and back.

The STL files are each version's plate and double tall frame on their own. Use a plate only with the frame from the same version. Stock tall frames block the boards.

`tray version for one-piece frames/` is an earlier ESP32 design for the older frames with solid sides. Its parts don't mix with these.

## Changes from the original

- Plate: both controller plates are one piece, with risers and nut pockets for each board.
- Double tall frame: the two back "base frame module (tall, open)" parts fused into one. Its bottom lips are notched around the boards, and its four screw lugs sit about 20 mm further back.
- Pi 5 frame: the back rail is also open, so the USB and Ethernet ports stick out the back.
- Wings: M2x6 cap screws with M2 nuts. The originals are 2.5 mm holes that an M3 screw cuts its own thread into.
- Labels: "Left" and "Right" on the plates are swapped to match the wings. "Left" is the sorter's own left, which is on your right when you stand at the front.
- Short frames, side panels and pins are unchanged.

## Hardware

| Where | Qty | Screw | Nut |
|---|---|---|---|
| Wings to plates | 14 | M2x6 | M2, from under the plate |
| Pi 5 to the plate | 4 | M2x6 | M2, from under the plate |
| Servo controller to the plate | 4 | M4x10 or x12 | M4, from under the plate |
| ESP32 board to the plate (ESP32 version) | 4 | M4x10 or x12 | M4, from under the plate |
| Frames to plates | 8 | M3x6 or x8 | M3, in the frames |

- The side panels clip in without screws.
- The Pi's nuts sit deep in the posts. Use a screw to pull each one up into place.
- The Pi needs a sideways ("left/right angle") USB-C adapter for power that sticks out no more than about 17 mm.
- The 5 mm pockets with a 2.5 mm hole on the wings are for optional 5x2 mm magnets, not screws.

## Assembly order

1. Fit the nuts in the plate and screw both boards on. Connect the I2C wires now too.
2. Put M3 nuts in the lugs of the double tall frame.
3. Lower the frame over the boards and fasten it with four M3 screws from below.
4. Pin a short frame on top of the back column. The other three make the two front columns: two stacked, then one.
5. Pi version: run both power cables out the back through the gap between the Pi and the side wall. A straight plug on the servo controller fits if it is no more than about 25 mm long.
6. Dry-fit everything before gluing the pins.

## Wiring with a Raspberry Pi 5 (3 modules)

These pins come from the controller source (`scripts/pi/controller/hardware.py`) and have not been confirmed on real hardware. That code looks for the Pi 5's GPIO chip, so a Pi 4 probably needs a code change.

| From | To Pi header pin |
|---|---|
| PCA9685 VCC | 1 (3.3 V, never 5 V) |
| PCA9685 SDA | 3 |
| PCA9685 SCL | 5 |
| PCA9685 GND | 6 |
| Module 1, 2, 3 sensor OUT | 11, 13, 15 (GPIO 17, 27, 22) |
| Hopper sensor OUT | 16 (GPIO 23) |
| All sensor VCC | 17 (3.3 V), through a Wago connector |
| All sensor GND | 14, through a Wago connector |

- The servo channels and servo power are the same as for the ESP32 below. The Pi needs its own power supply.
- Connect the servo controller before the Pi's first boot. The SD image picks direct control only if it finds the PCA9685. To change it later, run `sudo mault sorter builtin raspberry-pi`.
- Setup steps are in [`scripts/pi/README.md`](../../scripts/pi/README.md). The Pi keeps its own calibration, so calibrate again after switching from an ESP32.

## Wiring with an ESP32-S3 (3 modules)

The stock ESP32-S3 firmware already matches these boards, so there are no firmware changes. The wiring comes from the firmware source and Lonely Binary's documentation.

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

- Printed, assembled and working with the ESP32: an earlier version on the one-piece frames.
- Next: test the Pi 5 beside the sorter with the wiring above, then print H3C 1.
- Before connecting the sensors to a Pi, check that they work at 3.3 V.
- Idea for later: sleeved cards. The card space is 65 x 90 mm and would need to be about 68 x 93 mm. Test the hopper and feeder first, since feeding sleeves one at a time is the main risk.
