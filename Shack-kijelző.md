# Shack-kijelző, Raspberry Pi

*English: [[Shack display]]* · *0.9-től*

Az IonoProp egy külön monitoron vagy egy Raspberry Pi kis kijelzőjén állandóan futhat, mint régen a HamClock.

## Teljes képernyő

- `F11`: teljes képernyő be/ki. `Esc`: kilépés a teljes képernyőből (a programból nem).
- A mozdulatlan egérmutató 4 másodperc után eltűnik.
- Ha még nincs hálózat (pl. bekapcsoláskor), a program percenként újrapróbálja a letöltést.

## Indítási kapcsolók

| Kapcsoló | Jelentés |
|---|---|
| `-F` | teljes képernyőn indul |
| `-C 30` | a térkép 30 másodpercenként vált: MUF, foF2, 40, 20, 15, 10 m. Ha hozzányúlsz, 60 másodpercig megáll. |
| `-N` | PSK Reporter nélkül |
| `-g 1600x950` | ablakméret |

**Windowson:** a parancsikon Tulajdonságai → Cél mezőben az `IonoProp.exe` után írd be: `-F -C 30`

## Raspberry Pi

Pi 3, 4, 5, Raspberry Pi OS 64 bit ajánlott. A fordítás ugyanaz, mint Ubuntun (lásd [[Telepítés]]), utána:

```
make autostart
```

Ez a `~/.local/bin` alá telepíti, és bejelentkezéskor `-F -C 30` kapcsolókkal, teljes képernyőn indul.

- Más kapcsolókkal: `make autostart KIOSK_ARGS="-F -C 60 -N"`
- Kikapcsolás: `make no-autostart`
- **Kis kijelzőn** (1024x600, 800x480) a program magától kicsinyít. 800x480-on a betűk kicsik, 1024x600 vagy nagyobb ajánlott. Kézzel: `IONOPROP_SCALE=0.8 ./ionoprop-gui`
- **A képernyő ne kapcsoljon ki:** `sudo raspi-config` → Display Options → Screen Blanking → No.
- Ha az automatikus indítás nem működik (régebbi vagy egyedi asztal), a `~/.config/labwc/autostart` fájlba írd be: `~/.local/bin/ionoprop-gui -F -C 30 &`
- Ablakkezelő nélkül (csak X, kioszk) is kitölti a képernyőt.

## Nagy felbontású kijelző

Windowson a rendszer nagyítását (pl. 125%, 150%) magától követi, éles betűkkel. Linuxon: `IONOPROP_SCALE=1.5 ./ionoprop-gui` (0,5 és 3 között).