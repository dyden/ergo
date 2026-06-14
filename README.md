# Neo Ergo Keyboard Configuration

![Neo Ergo Keyboard](neo-ergo.png)

This repository contains the personal keyboard configuration for the **Neo Ergo** ergonomic keyboard.

## Overview

This project stores custom keymap layouts and macro definitions tailored for optimal ergonomics and productivity with the Neo Ergo keyboard.

## Macros MAC OS

The configuration includes the following custom macros

**M0** - Lock screen
```shell
{+KC_LGUI}{+KC_LCTL}q{-KC_LCTL}{-KC_LGUI}
```
**M1** - Screenshot
```shell
{KC_LGUI,KC_LSFT,KC_4}
```

## Shortcuts

The configuration includes the following keyboard shortcuts:

**Connection Modes:**
- **FN + TAB** - Change between connection modes (USB, Bluetooth, 2.4 GHz USB dongle)

**Bluetooth Pairing:**
- **FN + Q** - Select or pair with Bluetooth device 1
- **FN + W** - Select or pair with Bluetooth device 2
- **FN + E** - Select or pair with Bluetooth device 3
- **FN + R** - Pair with 2.4 GHz USB receiver

**RGB Lighting:**
- **FN + Z** - Toggle RGB on/off
- **FN + X** - Next effect
- **FN + C** - Previous effect
- **FN + V** - Next color
- **FN + B** - Previous color
- **FN + N** - Increase speed
- **FN + M** - Decrease speed
- **FN + ,** - Increase brightness
- **FN + .** - Decrease brightness

**Media Control (Layer 3):**
- **FN + ↑** - Volume up
- **FN + ←** - Previous track
- **FN + ↓** - Volume down
- **FN + →** - Next track

## Configuration

All keyboard settings and layer definitions are stored in `config.json`. This includes:
- Key mappings for different layers
- Custom macro bindings
- Keyboard metadata and vendor information

## Usage

Update the `config.json` file with your desired keymap layout and macro definitions, then compile and flash to your Neo Ergo keyboard.
