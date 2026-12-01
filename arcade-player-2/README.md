# Arcade Player 2 — nice!nano v2.0 ZMK project

This is a standalone ZMK user-config project for one nice!nano v2.0 arcade controller.

## Features

- 12 independent, directly wired button inputs (no matrix and no diodes).
- USB HID keyboard support.
- Bluetooth LE HID keyboard support.
- Internal GPIO pull-ups; each normally-open button connects its GPIO to GND.
- 5 ms press/release debounce.
- Player-specific key assignments and Bluetooth device name.

## Button and wiring map

Use the same physical pin assignment on both Player 1 and Player 2 boards.

| Input | Button | nice!nano silkscreen | nRF52840 pin | Key output |
|---:|---|---|---|---|
| 1 | Button 1 | D0 | `P0.08` | `Q` |
| 2 | Button 2 | D1 | `P0.06` | `W` |
| 3 | Button 3 | D2 | `P0.17` | `E` |
| 4 | Button 4 | D3 | `P0.20` | `R` |
| 5 | Button 5 | D4 | `P0.22` | `T` |
| 6 | Button 6 | D5 | `P0.24` | `Y` |
| 7 | Up | D6 | `P1.00` | `I` |
| 8 | Down | D7 | `P0.11` | `K` |
| 9 | Left | D8 | `P1.04` | `J` |
| 10 | Right | D9 | `P1.06` | `L` |
| 11 | Start | D14 | `P1.11` | `SPACE` |
| 12 | Insert Coin | D15 | `P1.13` | `N6` |

**Wiring:** Connect one terminal of each normally-open button to the listed GPIO pin. Connect the other terminal of every button to any GND pin. Do not connect a button to VCC. The firmware enables the internal pull-up resistors.

The pin names above are the Pro Micro-style labels on the nice!nano. The GPIO pins are configured using the nRF52840 port/pin identifiers. The selected pins avoid the NFC pins, battery-sense pin, onboard LED, and external power control.

## Build the UF2

1. Create a new, empty GitHub repository for this project.
2. Upload the contents of this folder to the repository root (not the containing parent folder).
3. Open the repository's **Actions** tab and enable GitHub Actions if prompted.
4. Push/commit the files. The workflow builds the firmware using ZMK's official reusable workflow.
5. Open the completed workflow run and download the `arcade-player-2` artifact. It contains the firmware output, normally a `.uf2` for the nice!nano bootloader.

## Flash the controller

1. Connect the nice!nano to the computer over USB.
2. Double-tap its reset button to enter the UF2 bootloader. A `NICENANO` drive should appear.
3. Copy the generated `.uf2` file to that drive.
4. Wait for the drive to eject and the controller to restart.

## USB and Bluetooth behavior

Both transports are enabled in the same firmware. When USB is connected, ZMK uses USB as the active output; when unplugged, use the controller's Bluetooth connection. Pair it from the host's Bluetooth settings using the device name **Arcade Player 2**.

The two projects are independent devices and have different Bluetooth names and key outputs. Their six action keys, directions, Start, and Insert Coin do not overlap by design.

## Changing key assignments

Edit `config/nice_nano.keymap`. The 12 `&kp` entries are in the same order as the wiring table. ZMK key names are documented at https://zmk.dev/docs/keymaps/list-of-keycodes.

## Important build note

This package contains the complete source configuration and GitHub Actions build workflow. It is **not a precompiled UF2**; the GitHub workflow must run to produce the flashable firmware artifact.
