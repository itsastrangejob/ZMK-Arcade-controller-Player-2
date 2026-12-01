# Arcade Player 2 — nice!nano v2.0 ZMK project

This is a standalone ZMK user-config project for one nice!nano v2.0 arcade controller.

## Features

- 12 independent arcade-control inputs plus one dedicated Bluetooth profile/pairing button.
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
| 13 | Bluetooth Pair | D19 | `P0.02` | Select Bluetooth profile 2 |

**Wiring:** Connect one terminal of each normally-open button to the listed GPIO pin. Connect the other terminal of every button to any GND pin. Do not connect a button to VCC. The firmware enables the internal pull-up resistors.

The pin names above are the Pro Micro-style labels on the nice!nano. The GPIO pins are configured using the nRF52840 port/pin identifiers. The new Bluetooth button uses D19 / P0.02, an exposed GPIO pin not used by the existing 12 controls.

## Bluetooth pairing button

Pressing the dedicated Bluetooth Pair button selects Bluetooth profile 2 (ZMK profile index 1). If that profile has never been paired, the controller becomes discoverable in your computer or phone's Bluetooth settings. Pair it as **Arcade Player 2**.

This deliberately uses a separate profile rather than clearing the existing bond. Your current Bluetooth profile 1 pairing is preserved. Once profile 2 is paired, pressing the button again selects that same profile and reconnects to its paired host; it does not erase the bond or force a fresh pairing. To pair another host later, select a different unused Bluetooth profile or deliberately clear the selected profile.

## Build the UF2

The repository root contains `build.yaml`, `config/`, and `.github/workflows/build.yml`. Push/commit changes or manually run the **Build ZMK firmware** workflow from the repository's Actions tab. Download the `arcade-player-2` artifact from a successful run; it contains the nice!nano firmware UF2.

## Flash the controller

1. Connect the nice!nano to the computer over USB.
2. Double-tap its reset button to enter the UF2 bootloader. A `NICENANO` drive should appear.
3. Copy the generated `.uf2` file to that drive.
4. Wait for the drive to eject and the controller to restart.

## USB and Bluetooth behavior

Both transports are enabled in the same firmware. When USB is connected, ZMK uses USB as the active output; when unplugged, use the controller's Bluetooth connection. Pair it from the host's Bluetooth settings using the device name **Arcade Player 2**.

The two projects are independent devices and have different Bluetooth names and key outputs. Their six action keys, directions, Start, and Insert Coin do not overlap by design.

## Changing key assignments

Edit `config/nice_nano.keymap`. The first 12 `&kp` entries are in the same order as the wiring table; the 13th entry is the Bluetooth profile-selection button. ZMK key names are documented at https://zmk.dev/docs/keymaps/list-of-keycodes.
