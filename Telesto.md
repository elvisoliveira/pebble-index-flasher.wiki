# Telesto

Telesto is the protocol the phone uses to read and write the ring's memory over
Bluetooth. It is small on purpose: five operations, all about memory.

| Code | Operation |
|---|---|
| 0 | `NO_OP` |
| 1 | `ERASE_MEMORY` |
| 2 | `PROGRAM_MEMORY` |
| 3 | `READ_MEMORY` |
| 4 | `CANCEL` |

There is no reset operation. Restarting the ring is a separate mechanism, described at
the bottom of this page.

Telesto is served by the **application firmware**. A ring sitting in failsafe does not
answer it, and neither does a ring running the CFW, which speaks its own control point
instead.

## Addresses are not addresses

The values that look like addresses, `0x40060000` and its neighbours, are **record
identifiers**. The firmware translates each one through a table of its own, and only
then does the `offset` field index into the region that record names.

| Record | Maps to | Region |
|---|---|---|
| `0x40050000` | `0x00000`, offset ignored | Failsafe. Present only in the application's table |
| `0x40060000` | `0x05000 + offset` | Application image. The slot the CFW occupies |
| `0x40060001` | `offset`, raw, unchecked | Raw window into the whole chip |
| `0x40060002` | `0x1F000 + offset` | Event log |
| `0x40010000` | `0x0D000 + offset`, max `0x3000` | Crash log |
| `0x4002xxxx` | `0x20000 + index * 0x1000` | Collections |
| `0x4000xxxx` | `0x12000 + offset` | Application data store |
| `0x40030006` | — | Platform versions. Reads back hardware and firmware version |
| below `0x40000000` | `address + offset` | Raw |

This trips people up in a specific and expensive way: **the valid flag that decides
whether the ring boots its application is at record `0x40060000`, offset 2**. The record
called `0x40060002` is the event log, a completely different place. Writing there
invalidates nothing.

Two more consequences worth knowing:

- A ring in failsafe has **no entry for the failsafe region** in its table, so it cannot
  overwrite its own recovery image.
- The **raw window** at `0x40060001` reaches physical offset 0 from either firmware, and
  it performs no bounds checking.

### Never write here

The failsafe is the only automatic way back, and **three** different records reach it, so
a tool has to block all three, not one:

- `0x40050000`, which exists only in the application's table and ignores the offset.
- `0x40060001` with an offset below `0x4B80`, the raw window, which is unchecked.
- Anything below `0x40000000`, which the table treats as a raw physical address.

## Sizes

Record sizes differ, and the difference is not obvious from the protocol:

- The scratch record at `0x40000000` holds **4096 bytes**, one sector. Operations larger
  than that are rejected, which is easy to mistake for a per-operation limit.
- The firmware record at `0x40060000` accepts a **full-size image in a single
  operation**. Production firmware updates prove it.

To erase the application image: record `0x40060000`, offset 0, length `0x8000`, which
covers exactly the eight sectors from `0x5000` to `0xD000`.

## What raw Telesto cannot do

Small payloads transfer correctly. A single byte works, and so does a 4096-byte block.
An entire firmware image does not: issuing `PROGRAM_MEMORY` with a 29 KB payload
completes in a few seconds having transferred **nothing at all**, and the ring is left
with an erased application slot.

Writing firmware needs the streaming transport that the production update flow sets up,
which a raw operation never starts. See
[How firmware gets onto the ring](How-firmware-gets-onto-the-ring).

What raw Telesto is genuinely good for is the small, surgical write. Sending a ring from
official firmware into failsafe is exactly that: `0x00` into the valid flag at record
`0x40060000` offset 2, one byte, followed by a reset. Read the byte back before
resetting; if it did not change, resetting achieves nothing.

Note that this is a one-way shortcut. Writing to flash can only clear bits, so turning
`0xAA` into `0x00` needs no erase, while putting `0xAA` back does. That is why undoing it
is not a one-byte write: restoring means erasing the sector and rewriting the whole
image.

## Resetting the ring

Reset lives outside Telesto. It is a separate operation, type `0xc`, exposed as
`panic()` on the satellite object, and it is the same mechanism the update flow uses in
its reset phase.

It is only needed after writing through raw Telesto, since a one-byte `PROGRAM` does not
restart the ring by itself. A firmware update does not need it, because the reset is
already built into the flow.
