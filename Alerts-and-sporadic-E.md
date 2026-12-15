# Alerts and sporadic E

*Magyarul: [[Riasztás és sporadikus E]]*

## Band-opening alerts

The program checks the data every minute, and if something has opened, a **purple bar** appears at the top of the map (and the computer beeps). Click it to close.

It alerts for:
- **sporadic E** on 10 / 8 / 6 m (from real spots or the nearest ionosonde),
- **F2 openings** on 8 / 6 m towards any target,
- a band between 20 and 10 m becoming at least fair towards **your own (★) targets**,
- *(from 0.9.1)* the day before and after the peak of a major **meteor shower** (see [[Meteor showers]]),
- *(from 1.0.1)* when NOAA gives at least a 30% chance of a **geomagnetic storm** today or tomorrow (upper bands may weaken).

The same alert comes at most once every 3 hours, and not again after a restart.

**On/off:** the `A` key, or click **“Alerts”** in the header.

On Android alerts come as notifications, even when the app is closed (see [[Android app]]).

## Sporadic E (Es)

Sporadic E is a sudden, patchy, strong E layer, mostly in summer. It causes short, strong openings on 10, 8 and 6 m. **It cannot be forecast**; only an opening that is already happening can be seen.

IonoProp detects it in two ways:
1. **From real spots:** spots that came over a short path, well above the F2 MUF, count as Es. The middle of their path shows on the map as a purple “cloud”. Real spots must be on (`P`, see [[Real spots]]).
2. **From the ionosonde:** foEs from the nearest ionosonde (within 1200 km, measured in the last 90 minutes) shows under **Layers**, with the Es-MUF calculated from it (about 5.3 × foEs on a 2000 km path).

Under **Suggestion**, the **Es now** line shows which band has an Es opening right now (at least 2 different station pairs needed).