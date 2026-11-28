# How it works

*Magyarul: [[Hogyan számol?]]*

## Data

| Data | Source | Refresh |
|---|---|---|
| Ionosondes: foF2, MUF(3000), hmF2, confidence | prop.kc2g.com (GIRO network) | every 15 min |
| SFI (10.7 cm solar flux) + 90-day mean | NOAA SWPC | every 5 min |
| Kp index (1-minute estimate) | NOAA SWPC | every 5 min |
| X-ray flux, flare class (GOES) | NOAA SWPC | every 5 min |
| Kp forecast (3 days) | NOAA SWPC | hourly |
| Real spots | PSK Reporter (MQTT) | continuous |
| Coastlines | Natural Earth | built in |

While a file is still fresh, the program does not download it again (KC2G asks users not to overload their server). Even on a manual refresh it keeps the KC2G data for at least 5 minutes, and after an error it waits longer and longer (from 0.9.1). If a download fails, the last good data is used.

## Steps of the calculation

1. **Model for any point:** a simple base model (SFI and the Sun's elevation, with the F2 layer's ~1.5-hour lag, the winter anomaly, the equatorial anomaly and saturation at very high SFI), corrected by measurements from nearby ionosondes (within about 1500 km). Where there is no measurement it is only an estimate (`~` sign).
2. **Path:** split into hops (F2: up to about 3500 km at 3° take-off angle); the model is queried at the middle of each hop. The hop MUF is scaled so that at 3000 km it gives exactly the measured MUF(3000). In daytime the E layer is also considered (hops up to 2000 km).
3. **Absorption (D layer):** from the Sun's elevation and the frequency, hop by hop (a simplified formula in the style of ITU-R P.533). This gives the LUF.
4. **Disturbances:** a flare above M1 silences the low bands on the day side; with Kp ≥ 4 paths through the auroral zone get worse. The NOAA Kp forecast is used beyond 1.5 hours.
5. **Forecast:** for future hours the measured deviation fades into the base model over about 5 hours. Flares are not forecast.
6. **Rating per band:** +++ good (below 0.85 × MUF), ++ fair, + poor / possible, . closed. The mode (SSB / CW / FT8) changes the allowed absorption and the MUF limit.

The default absorption limits are empirical and can be tuned with real spots (see [[Real spots]]).

## Accuracy

IonoProp gives an estimate, not a guarantee. HF propagation depends on many things the program does not know (antenna, power, noise, local interference). The real-spot marks (white dot, grey ring) help you see whether the forecast matches reality.