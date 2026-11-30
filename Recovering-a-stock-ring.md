# Recovering a stock ring

A ring in failsafe is not broken. Failsafe is the recovery program that ships with the
ring, and it exists precisely so a bad application image can be replaced. Restoring
factory firmware from there is handled by the **official Pebble app**, and it happens on
its own.

The flasher does not restore factory firmware, by design. It installs the CFW and it can
send a ring back to failsafe; the official app takes it from there.

Failsafe is also a state the system expects rather than an exotic failure. It is what an
interrupted firmware update leaves behind, and the official app names it as such
internally, handles it in the background and shows it in its interface.

## Telling failsafe from a healthy ring

Both advertise under the **same name**, so the name proves nothing. Three ways to tell
them apart, in order of reliability:

1. **The fingerprint in the advertisement.** This is what the official app uses, and it
   needs no connection.
2. **The Bluetooth address changes** when a ring enters failsafe. Useful as a signal, but
   never match a ring by a fixed address, since it moves exactly when it matters.
3. **The button goes inert.** The application firmware arms the button and its press
   counter moves in the advertisement; the failsafe does not arm it at all.

A ring in failsafe also **cannot be paired**, only recovered.

The exact fields, with captured advertisements of all three firmwares, are in
[Telling the firmware apart](Telling-the-firmware-apart).

## What actually happens

The official app scans continuously, and it enables its sync job as soon as it sees a
ring in failsafe, even one that was never paired with the phone. Pairing is not
possible in failsafe anyway, and not required.

From there the library connects, fetches the firmware manifest, and runs the update
sequence described in
[How firmware gets onto the ring](How-firmware-gets-onto-the-ring).

So the recipe is short:

1. Have the official app **running** on the phone. Not force-stopped.
2. Have **internet**, Bluetooth on, and the ring nearby.
3. Wait.

## Internet is not optional

The manifest is a single HTTPS GET against a public GitHub repository, with no
authentication. The firmware image is embedded in that JSON as base64, so there is no
second download, but without that one request nothing happens. A warm cache covers a
brief outage and no more.

This has a practical use: cutting the phone off the network is the reliable way to stop
the official recovery from interfering while you work on a ring.

## Things that will confuse you

**The official app competes for the connection.** While a ring is in failsafe, the
official app races to recover it, which can keep your own tool from ever discovering the
ring. Force-stopping it does not help, it respawns within seconds. What works is taking
away what it needs: cut the network, so its recovery becomes a no-op, or revoke its
Bluetooth permissions while you work. Restore both afterwards.

**Failsafe advertising is intermittent by design.** It goes quiet for stretches, which
reads as a dead battery but is not. Pressing the ring's button wakes it and refreshes the
advertisement, so if a scan seems stuck, click the ring.

**Android throttles Bluetooth scanning.** If discovery takes unusually long, toggling
Bluetooth on the phone clears it.
