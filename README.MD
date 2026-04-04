# ChloremIpsum36 (Vial Firmware)
This repository contains the keyboard-specific source code and compiled firmware for the **dh747 lp36** or as i call it **ChloremIpsum36**, a specialized fork of the [LoremIpsum36](https://github.com/penk/LoremIpsum36).

## ⚠️ Warning: Read Before Flashing!
This firmware is **NOT** for the original LoremIpsum36 by penk. This is specifically designed for the "LP36" clone manufactured by **dh747** (commonly found on AliExpress/Chinese marketplaces).

## The Keyboard this firmware is for:
The clone keyboard that this firmware targets usually identifies itself as 'DH747 LP36'. It looks identical to Penk's Loremipsum36 keyboard but uses kailh chock sockets instead of ks-33 ones like the original. The other diference is LED matrix implementation and data pin (GP0 -> GP1).

## How to Use
### Option 1: Just Flash (Recommended)
1. Go to the [**Releases**](https://github.com/ingvardm/chloremipsum36-vial/releases) page.
2. Download the latest `dh747_chloremipsum36_vial.uf2` file.
3. Put your RP2040 into bootloader mode (hold the top-left key 'Q' before pluging in the usb cable).
4. Copy the `dh747_chloremipsum36_vial.uf2` file into the `RPI-RP2` drive.

_alternatively, if the keyboard refuses to go into boot mode this way, you may need to take the bottom cover off and use the 'boot' button instead._

### Option 2: Build from Source if you want to modify the code:
1. Clone the [vial-qmk](https://github.com/vial-kb/vial-qmk) repo and follow setup instructions.
2. Copy the dh747 directory into vial-qmk/keyboards.
3. Modify the code in ```vial-qmk/keyboards/dh747/chloremipsum36/keymaps/vial/``` to suit your needs and build
```bash
make dh747/chloremipsum36:vial
```
The resulting firmware will be in the root directory named `dh747_chloremipsum36_vial.uf2`.

## Alternative layouts:
Two alternative vial layouts are available under ```layouts``` directory.

## Attribution:
* Original Design and Code: [LoremIpsum36](https://github.com/penk/LoremIpsum36) by [penk](https://github.com/penk).
* Clone Hardware: dh747 LP36.
