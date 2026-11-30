# Pebble Index Flasher

Notes on how firmware reaches the **Pebble Index 01** ring: the protocol the phone
speaks, how an image is actually written, and how a ring gets back to factory firmware.
Everything here has been verified against real rings.

- [Telling the firmware apart](Telling-the-firmware-apart) — how the app knows whether a ring runs the official firmware, the failsafe or the CFW.
- [How firmware gets onto the ring](How-firmware-gets-onto-the-ring) — the update sequence, and why the ring has to be in failsafe.
- [Recovering a stock ring](Recovering-a-stock-ring) — getting back to factory firmware with the official app.
- [Telesto](Telesto) — the memory protocol the official firmware speaks.

The hardware itself, the boot process and the flash layout are documented in the
[firmware wiki](https://github.com/elvisoliveira/pebble-index-cfw/wiki). Install and
build instructions are in the
[repository README](https://github.com/elvisoliveira/pebble-index-flasher).
