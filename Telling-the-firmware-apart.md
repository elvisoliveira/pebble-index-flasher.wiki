# Telling the firmware apart

A ring runs one of three firmwares — **official**, **failsafe**, or the **CFW** — and the
flasher has to know which before it offers an action. It decides from the **advertisement
alone**, without connecting: the scan is the single source of truth (connecting to a ring
in failsafe is contended and sometimes impossible, see
[Recovering a stock ring](Recovering-a-stock-ring)).

All three states were captured on a real ring. This page records what each one puts in
its advertisement, which field actually separates them, and — as a second axis — the GATT
services each exposes once a phone connects.

## The fields, side by side

| Field | Official | Failsafe | CFW |
|---|---|---|---|
| Manufacturer company | `0x0EEA` | `0x0EEA` | `0xFFFF` |
| Manufacturer payload | `FF FF B9 D8 09 40` | `AD DE AD DE 00 10` | `02 00 00 00 00` (click counter, reserved, clip length) |
| Advertised service UUID | `607b5c9b-…-bcb0c3` | `607b5c9b-…-bcb0c3` | none |
| Name | `Pebble Index <suffix>` | `Pebble Index <suffix>` | `Pebble Index CFW` |

The suffix is device-specific (it looks serial-derived) and is the **same** for a ring's
official and failsafe firmware — on the captured ring, both advertise `Pebble Index 9DA`.

## Two decisions, two fields

Telling the three apart is really two questions, and each turns on a different field.

**1. CFW, or a stock firmware?** The CFW is the only firmware under manufacturer company
`0xFFFF`, and the only one that advertises **no** service UUID. Both stock firmwares use
company `0x0EEA` and advertise `607b5c9b-…`. So company `0xFFFF` (or the `CFW` name
suffix) means CFW; anything else is stock.

**2. Official or failsafe?** This is the subtle one. The two are **nearly identical**:
same name, same service UUID, same manufacturer company id. The only thing that differs in
the whole advertisement is the **manufacturer payload**, and each firmware puts a distinct
signature in its first bytes:

- **Failsafe** begins with **`AD DE AD DE`** — the same boot-attempt-counter marker the
  failsafe keeps in flash (see
  [How the ring boots](https://github.com/elvisoliveira/pebble-index-cfw/wiki/How-the-ring-boots)).
- **Official** begins with **`FF FF`** (captured payload `FF FF B9 D8 09 40`).

The two signatures are mutually exclusive (`0xAD` vs `0xFF` at byte 0), so each state is
matched **positively** rather than one being the leftover. A `0x0EEA` payload that matches
neither is treated as unrecognised, not silently assumed official. Both are matched on the
**leading bytes only** — the official payload's tail changes between advertisements, so the
whole payload must never be used. The failsafe marker is a firmware constant; the official
`FF FF B9 D8` prefix is confirmed stable across packets but on a single physical ring (see
*Still to confirm*).

## The traps

Three fields look like they should work and do not:

- **Company id.** `0x0EEA` is shared by official *and* failsafe. A classifier that reads
  `0x0EEA` as "failsafe" reports every official ring as failsafe.
- **Service UUID.** `607b5c9b-…` is also shared by official and failsafe. It separates the
  CFW (which has none) from the stock firmwares, but it cannot tell official from failsafe.
- **Name suffix.** Official and failsafe advertise the *same* device-specific suffix, and
  the name carries **trailing null padding**. Do not classify on the name.

The one field that actually separates official from failsafe is the manufacturer payload.

## Captured advertisements

### Official

```
02 01 06                                          Flags
09 FF EA0E FFFF B9D8 0940                          Manufacturer data — company 0x0EEA
11 07 C3B0BC00 F92D 4AF4 944E 00 379B5C7B60        Service UUIDs — AD type 0x07 (complete)
12 09 "Pebble Index 9DA"                           Complete Local Name
```

Service UUID `607b5c9b-3700-4e94-f44a-2df900bcb0c3` (AD type `0x07` = *complete* list, so
it is the only one — none hidden in a scan response). Manufacturer `0x0EEA` =
`FF FF B9 D8 XX YY`: the leading **`FF FF B9 D8` is constant**, the last two bytes change
between advertisements (a live counter — captured `09 40`, `0D 60`, `0E 40` on the same
ring). No service data. Classify on the `FF FF` prefix, never the whole payload.

### CFW

```
02 01 06                          Flags
08 FF FF FF 02 0000 0000         Manufacturer data — company 0xFFFF
11 09 "Pebble Index CFW"          Complete Local Name
```

No service UUID advertised. Manufacturer `0xFFFF`, five payload bytes: the button click
counter (here `0x02`, two presses), two reserved bytes (zero), and the number of samples in
the last recording, little-endian (zero until something is recorded). No service data. The control point lives in the GATT table,
not the advertisement — see below.

### Failsafe

```
02 01 06                                          Flags
09 FF EA0E ADDEADDE 0010                           Manufacturer data — company 0x0EEA
11 07 C3B0BC00 F92D 4AF4 944E 00 379B5C7B60        Service UUIDs — AD type 0x07 (complete)
12 09 "Pebble Index 9DA"                           Complete Local Name
```

Identical to the official advertisement except the manufacturer payload: `0x0EEA` =
`AD DE AD DE 00 10`. Same name, same service UUID. The `AD DE AD DE` prefix is what marks
it as failsafe.

## A second axis: the GATT services

The advertisement is the connectionless signal, and it is what the flasher classifies on.
But once a phone **connects**, the GATT service table is a second, independent way to tell
the firmwares apart — and each firmware exposes a different one.

| Firmware | GATT service exposed | Verified by |
|---|---|---|
| **Official** | Telesto — the memory protocol ([Telesto](Telesto)) | the update flow works |
| **CFW** | Control point `18424398-7cbc-11e9-8f9e-2a86e4085a59` | "Enter failsafe" works |
| **Failsafe** | neither — recovery only | Telesto/CFW both absent |

The CFW's control point is the service behind the flasher's **"Enter failsafe"** button. It
carries one characteristic, `2d86686a-53dc-25b3-0c4a-f0e10c8dee20`; writing `0x00` to it
(write-without-response) makes the ring invalidate its own image and reset into failsafe.
The same characteristic also carries the recording transfer. The firmware validates the header before writing. The link drops as the
ring resets, which is the expected success — the confirmation is a re-scan whose
manufacturer payload now begins with `AD DE AD DE`.

The three GATT tables are mutually exclusive: the official ring serves Telesto and **not**
the control point; the CFW serves the control point and does **not** speak Telesto; the
failsafe answers neither. So "is the control point present?" is a clean positive test for
the CFW — the app already uses exactly that check before acting, and would report "not running the CFW" if the service is missing.

This axis needs a connection, so it does not replace the advertisement for classifying a
ring at a glance — it confirms the state right before the flasher acts on it.

## Still to confirm

- Whether the `AD DE AD DE` marker and the official `FF FF B9 D8` prefix hold across other
  rings and firmware versions (all captures so far are one physical ring).
- What the official payload's changing last two bytes encode (a counter/uptime?), and
  whether `B9 D8` is device-specific or a firmware constant.
- What the two failsafe bytes after the marker (`00 10`) mean.
- Whether any ring's failsafe ever advertises a distinct name suffix.

## See also

- [Recovering a stock ring](Recovering-a-stock-ring) — "Telling failsafe from a healthy
  ring" covers the same question from the official app's side (the advertisement
  fingerprint, the changing Bluetooth address, the inert button).
- [Telesto](Telesto) — the protocol the official firmware serves and the CFW does not.
