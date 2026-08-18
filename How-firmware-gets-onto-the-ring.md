# How firmware gets onto the ring

Writing firmware is not a single operation. It is a sequence built on top of
[Telesto](Telesto), the same one the official app runs for every update.

## The update sequence

| # | Phase | Underlying operation |
|---|---|---|
| 0 | Read initial platform versions | `READ` |
| 1 | Configure state | — |
| 2 | Erase stationary data | `ERASE` |
| 3 | Erase primary image | `ERASE` at `0x40060000` |
| 4 | Program primary image | `PROGRAM` at `0x40060000` |
| 5 | Reset satellite | reset (operation `0xc`) |
| 6 | Verify reset | reboot tracking |
| 7 | Read final platform versions | `READ`, confirms the version |

Phase 4 is the one that matters and the one that cannot be reproduced by hand. The
transport that streams a full image is set up by this flow; a raw `PROGRAM_MEMORY` call
carrying the whole image silently transfers nothing.

That rules out writing firmware with hand-rolled memory operations. The practical
consequence: to install anything, you have to make the official library run **its** flow
with **your** image.

## The ring has to be in failsafe

An image is only accepted while the ring is in **failsafe**. That shapes the whole
flow, and the flasher's interface follows it: it reads the ring's state from its
advertisement and offers the one action that state allows.

| Ring state | Action offered |
|---|---|
| Official firmware | Enter failsafe |
| Failsafe | Flash the CFW |
| CFW | Enter failsafe |

Getting there differs depending on where you start:

- **From official firmware**, over [Telesto](Telesto): write `0x00` to the valid flag,
  record `0x40060000` offset 2, then reset. One byte. The flasher reads the flag back
  before resetting and aborts if it did not change.
- **From the CFW**, over its own control point, or with five quick clicks on the ring.

## How the flasher does it

The library decides what to install by asking an update delegate. That is the seam.

The flasher skips the wrapper the official app uses and builds the native satellite
manager directly, with its own environment, whose update delegate returns a firmware
update constructed from the CFW bytes bundled in the app. The library then runs the
sequence above and writes that image.

Two properties fall out of this, both intentional:

- **No network.** The image is a local file, not a download, so the flasher works in
  airplane mode.
- **No official auto-update.** The same delegate that serves the CFW is the one the
  library would otherwise use to fetch factory firmware, so pointing it at the CFW
  disables the automatic update in the same move.

That second point is not a nicety. The library auto-updates a ring it considers
outdated, and it does so from **any** app that embeds it, not just the official one. A
CFW written without replacing the delegate gets overwritten with factory firmware
shortly after it is installed.

## Two details that cost time

**The version you claim matters.** The library only installs what it considers newer,
so the flasher offers the image as version 99.0. That guarantees the update always
proceeds.

**Serve the image once.** If the delegate reports a version that is always higher than
the ring's, it will keep offering the same update forever and the ring re-flashes in a
loop. Stop serving after the first successful update.

**Failed updates in the log are normal.** The link drops when the ring reboots
mid-flash, so failures appear interleaved with retries. One success is the whole
result.
