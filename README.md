# Devotion project: USB keyboard controllers

USB controller boards for OEM laptop keyboards (e.g. ThinkPad T420).

Supported keyboards can be integrated in the [Devotion laptop project](https://github.com/jwgpro/devotion-laptop).

## Board `40-05`

![Photo of the 40-05 board, v0.1](docs/40-05_v0-1.jpg)

Simple board connecting all pins of a 40-pin, 0.5 mm pitch keyboard connector to STM32 I/O pins. No trackpoint supported. Could be used for any keyboard conforming to the same FFC/FPC connector.

Made with grateful reference to the [STM32 design tutorial](http://youtube.com/watch?v=aVUqaB0IMh4) from [Phil's Lab](https://www.youtube.com/@PhilsLab).

### Version: [v0.1](https://github.com/jwgpro/devotion-kb-controllers/tree/master/boards/40-05/production)

Ordered through JLCPCB and tested as functioning.

### Known issues

- I chose the USB-C connector in error; it only works one way around
- No ESD protection
- No EMI shielding
- LCSC part numbers have not been assigned in KiCad; I added them to the BOM manually

### QMK branches

[Old ThinkPad keyboards (T60, T420, etc.)](https://github.com/jwgpro/qmk_firmware/tree/devotion-kb-thinkpad_kb-only/keyboards/jwgpro/devotion_kb_thinkpad_kb_only)

## Alternatives

### Off-the-shelf

Old ThinkPad keyboards: [USB controller by 'xy3dg12'](https://www.reddit.com/r/thinkpad/comments/1k1j2xq/thinkpad_keyboard_to_usb_adapter_by_xy3dg12_is/) ([Etsy](https://www.etsy.com/uk/listing/1890016956/circuit-board-for-classic-laptop))

### DIY

[USB laptop keyboard controller guides](https://www.instructables.com/How-to-Make-a-USB-Laptop-Keyboard-Controller/) by [Frank Adams](https://www.instructables.com/member/Frank_Adams)

## Licence

CERN-OHL-S-2.0
