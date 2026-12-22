# Android app

*Magyarul: [[Android-alkalmazás]]*

| | | | |
|---|---|---|---|
| ![](https://github.com/hg0mv/ionoprop/raw/main/img/telefon1.jpg) | ![](https://github.com/hg0mv/ionoprop/raw/main/img/telefon2.jpg) | ![](https://github.com/hg0mv/ionoprop/raw/main/img/telefon3.jpg) | ![](https://github.com/hg0mv/ionoprop/raw/main/img/telefon4.jpg) |

Needs Android 7 or newer. It uses the same calculation core as the desktop version.

## Installing

> ⚠️ **If you installed the app before 22 December 2026,** uninstall the old one first, then install the new one: it is now signed with a different (own) key, so the phone will not update over it. Uninstalling also removes your settings and own targets, so note them down first.

**From the APK:** download `ionoprop-….apk` from the [Releases](https://github.com/hg0mv/ionoprop/releases) page and open it on the phone.
1. The first time, the phone asks for permission to “Install unknown apps”. Allow it for the browser you downloaded with.
2. If Play Protect warns you, choose “Install anyway” (sometimes under “More details”).

The app collects no data and has no ads.

## Use

- **On first start** it asks for your QTH locator; change it later by tapping “QTH: … ✎” in the header.
- **Map:** MUF / foF2 colour map or band coverage (buttons under the map). Tap the map: new target at that point.
- **Time slider:** 0–23 hours ahead; tap “Now” to go back.
- **Targets:** tap a row to see its 24-hour forecast below. White dot = strong real spot, grey ring = weak (FT8) only, red dot = disturbance (aurora / flare).
- **24-hour forecast:** tap a column to jump to that hour.
- **Mode** (in the header, e.g. “SSB”): tap for SSB → CW → FT8.
- **＋ Target:** your own target by locator, callsign or prefix. Long-press a row: long path, save, delete.
- **⟳:** refresh data now. **Stat:** check against the collected real spots (7 days), with a “save suggestion” button.
- **PSK Reporter** (switch at the bottom): only while the app is on screen. Little traffic even on mobile data.
- **Notify on band openings** (switch at the bottom): every 30 minutes the app checks the data in the background too and sends a notification (Es, F2 on 8 / 6 m, your own targets, from 0.9.1 meteor showers). Android asks for notification permission when you turn it on.
- **Widget:** long-press the home screen → Widgets → IonoProp. Shows solar activity and the band suggestion, updated every 30 minutes.
- **Language:** the “🌐 English” / “🌐 Magyar” button at the bottom. On first start the phone's language decides.
- *From 1.0.1:* the **3 days** line in the Solar activity section (NOAA forecast); tap it for the full summary. Storm alert as a notification when the chance of a storm is at least 30% today or tomorrow.
- *From 1.0:* **Station** row at the bottom: power (5–1000 W) and antenna (short, vertical, dipole, small or large yagi), and the advice follows them; real spots can be filtered by signal strength; smoothed, multi-colour band map.
- *From 0.9.1:* **Meteor** line under the suggestion, **❓ What do the values mean?** button, **Distances in miles** switch (miles by default in the US and UK).

## NCDXF beacons *(from 1.1)*

The **Beacons (NCDXF) »** button (below the Solar activity section) shows which beacon is on air now on 14.100, 18.110, 21.150, 24.930 and 28.200 MHz. The 18 beacons take turns every 10 seconds; a full cycle takes 3 minutes.

- Each row shows the callsign and place, the chance, bearing and distance, the seconds left and which one comes next.
- Chance: `+`, `++`, `+++` or **closed** (for CW, the beacon’s 100 W and your antenna). **off air:** the beacon is not transmitting at present. **?:** no data about its status.
- Tap a row: the window closes and the map shows the path (scroll up if you don’t see it).
- The schedule also works offline, using the phone’s clock, so keep that accurate. The status list comes from ncdxf.org, once a day.