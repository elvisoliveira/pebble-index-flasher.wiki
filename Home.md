# Pebble Index Flasher

Notes on how firmware reaches the **Pebble Index 01** ring: the protocol the phone
speaks, how an image is actually written, and how a ring gets back to factory firmware.

Everything here was derived by reverse-engineering the official app and the library it
ships, and verified against real rings.

The hardware itself, the boot process and the flash layout are documented in the
[firmware wiki](https://github.com/elvisoliveira/pebble-index-cfw/wiki).
