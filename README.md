# Devotion project: USB keyboard controllers

USB controller boards for OEM laptop keyboards (e.g. ThinkPad T420).

Supported keyboards can be integrated in the [Devotion laptop project](https://github.com/jwgpro/devotion-laptop).

## Board `40-05` ([v0.1](https://github.com/jwgpro/devotion-kb-controllers/releases/tag/40-05_v0.1))

![Photo of the 40-05 board, v0.1](docs/40-05_v0-1.jpg)

Simple board connecting all pins of a 40-pin, 0.5 mm pitch keyboard connector to STM32 I/O pins. No trackpoint supported. Could be used for any keyboard conforming to the same FFC/FPC connector.

Made with grateful reference to the [STM32 design tutorial](http://youtube.com/watch?v=aVUqaB0IMh4) from [Phil's Lab](https://www.youtube.com/@PhilsLab).

[QMK branch for old ThinkPad keyboards (T60, T420, etc.)](https://github.com/jwgpro/qmk_firmware/tree/devotion-kb-thinkpad_kb-only)

## Licence

CERN-OHL-S-2.0
