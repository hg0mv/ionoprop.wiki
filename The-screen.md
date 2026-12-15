# The screen

*Magyarul: [[A képernyő]]*

![Desktop version](https://github.com/hg0mv/ionoprop/raw/main/img/asztali.jpg)

## Header

In the header you find: the QTH (click to change), the time (now or ahead), the mode (SSB / CW / FT8), **Alerts** on/off, **Radio** setup, the **HU / EN** language switch and the **?** button (explanations, from 0.9.1).

## Map

- **MUF map** (`M`): MUF(3000) in colour. Purple above 35 MHz, white at 50 MHz.
- **foF2 map** (`F`): critical frequency of the F2 layer.
- **Band map** (`1`…`9`, `0`, `-`, `=`, `C`): where your signal reaches on that band. Green good, yellow fair, orange poor.

The map also shows the night shadow, the Sun's position, the **grey line** (faint gold band), the ionosondes (coloured by measured MUF), your QTH (red dot) and the path to the selected target with its hop points. Real spots are white dots, sporadic E clouds are purple patches.

Click on the map: new target at that point (path + forecast).

## Right side

- **Solar activity:** SFI (and its 90-day mean), Kp, X-ray (flare class). *From 1.0.1* the **3 days** line from the NOAA forecast: expected solar flux, storm chance, flare chance. Click it (or `E`) for the full summary: what it means for radio, with a daily table.
- **Layers:** foF2, hmF2, MUF, foE above your QTH, and foEs from the nearest ionosonde. A `~` sign: no ionosonde nearby, the value is an estimate.
- **Suggestion:** best band for local, Europe and DX, the **Es now** line (sporadic E opening), and from 0.9.1 the **Meteor** line (see [[Meteor showers]]).
- **Targets:** band by band, in colour. White dot: strong real spot that way; grey ring: weak (FT8) spots only; red dot: disturbance (aurora, flare). ★ marks your own targets.

## Bottom: 24-hour forecast

Hour by hour, band by band for the selected target. The header shows sunrise and sunset at your QTH and the target (local time), the bottom row the NOAA Kp forecast (red above 5: geomagnetic storm expected). Click a column to jump to that hour.

## Time slider

Use the ◀ ▶ buttons, the arrow keys or the mouse wheel to step 0–23 hours ahead. The map, layers and table are all calculated for that time.