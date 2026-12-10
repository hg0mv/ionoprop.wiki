# Real spots (PSK Reporter)

*Magyarul: [[Valódi vételek]]*

IonoProp does not only forecast: with real spots from **PSK Reporter** it also shows what is working right now.

## How it works

The program subscribes to the PSK Reporter server (`mqtt.pskreporter.info`) for the area around your QTH (about 300 km), as transmitter and as receiver. Every spot with one end near you comes in, not only your own callsign's. You do not need to transmit.

**On/off:** the `P` key. On Android, the switch at the bottom (only while the app is on screen, to save battery).

## What you see

- **On a band map:** white dots show where signals from your area actually reached in the last 30 minutes.
- **In the targets table:**
  - **solid white dot:** strong signal (−10 dB or better, would be audible on SSB),
  - **grey ring:** only weak, FT8-level signals (these can get through by scatter or a short opening when the band is not “really” open).

A mark needs at least 2 different station pairs, the far end within 800 km of the target, and a path of similar length.

So you can see directly whether the forecast matches reality.

**Filter by signal strength** *(from 1.0)*: with the `D` key (or by clicking the PSK label in the header), and on Android with the selector at the bottom, you can count only the stronger spots: all, ≥ −20 dB … 0 dB. The filter applies everywhere: map, table, **Es now** line, Es alerts. By default all spots are shown.

## Checking and tuning

For every spot the program calculates what it would have predicted for that path, frequency and time, and logs it. From this it makes statistics:

- **On Android:** the **Stat** button (7 days), with a “save suggestion” button.
- **From the command line:** `ionoprop -V 7` (evaluate the last 7 days), `ionoprop -V 7 -W` (save the suggested parameters). See [[Command line program]].

The report shows the hit rate band by band and suggests a MUF factor and absorption limits. Both programs use the saved values (delete `params.conf` to go back to the defaults).

**Limits:**
- Spots only show what **worked**. No spots on a band does not mean it was closed (maybe nobody transmitted). So tuning can only loosen the limits, not tighten them.
- Most spots are FT8, which decodes very weak signals.
- Spots under 100 km (ground wave) are dropped.
- A suggestion needs at least 300 spots, 100 strong ones and 6 hours of data.