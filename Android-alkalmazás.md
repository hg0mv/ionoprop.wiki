# Android-alkalmazás

*English: [[Android app]]*

| | | | |
|---|---|---|---|
| ![](https://github.com/hg0mv/ionoprop/raw/main/img/telefon1.jpg) | ![](https://github.com/hg0mv/ionoprop/raw/main/img/telefon2.jpg) | ![](https://github.com/hg0mv/ionoprop/raw/main/img/telefon3.jpg) | ![](https://github.com/hg0mv/ionoprop/raw/main/img/telefon4.jpg) |

Android 7 vagy újabb kell hozzá. Ugyanazzal a számoló maggal készül, mint az asztali változat.

## Telepítés

> ⚠️ **Ha 2026. december 22. előtt telepítetted az appot,** előbb töröld a régit, és csak utána telepítsd az újat: azóta más (saját) kulcs írja alá, ezért a telefon nem engedi ráfrissíteni. A törléssel a beállítások és a saját célterületek is elvesznek, írd fel őket előtte.

**APK-ból:** töltsd le az `ionoprop-….apk` fájlt a [Releases](https://github.com/hg0mv/ionoprop/releases) oldalról, és nyisd meg a telefonon.
1. Első alkalommal a telefon engedélyt kér: „Ismeretlen alkalmazások telepítése”. Engedélyezd annak a böngészőnek, amivel letöltötted.
2. Ha a Play Protect figyelmeztet, válaszd a „Telepítés mindenképp” lehetőséget (néha a „Részletek” alatt van).

Az app nem gyűjt adatot, és reklám sincs benne.

## Használat

- **Első indításkor** megkérdezi a QTH lokátort; később a fejlécben a „QTH: … ✎” feliratra koppintva módosítható.
- **Térkép:** MUF / foF2 színtérkép vagy sávonkénti lefedettség (gombok a térkép alatt). Koppintás a térképen: új cél azon a ponton.
- **Időcsúszka:** 0–23 órával előre; a „Most” feliratra koppintva vissza.
- **Célterületek:** koppints egy sorra, és lent megjelenik a 24 órás előrejelzése. Fehér pötty = erős valódi vétel, szürke karika = csak gyenge (FT8), piros pont = zavar (sarki fény / napkitörés).
- **24 órás előrejelzés:** koppints egy oszlopra, és arra az órára ugrik.
- **Üzemmód** (a fejlécben, pl. „SSB”): koppintásra SSB → CW → FT8.
- **＋ Új cél:** saját célterület lokátorral, hívójellel vagy prefixszel. Hosszú nyomás egy soron: hosszú út, mentés, törlés.
- **⟳:** adatok frissítése most. **Stat:** ellenőrzés a gyűjtött valódi vételekkel (7 nap), „Javaslat mentése” gombbal.
- **PSK Reporter** (lent kapcsolható): csak amíg az app a képernyőn van. Mobilneten is kicsi a forgalom.
- **Értesítés sávnyitáskor** (lent kapcsolható): az app félóránként a háttérben is ránéz az adatokra, és értesítést küld (Es, F2 nyitás 8 / 6 m-en, saját célok, 0.9.1-től meteorraj). Bekapcsoláskor az Android engedélyt kér az értesítésekhez.
- **Widget:** a kezdőképernyőn hosszan nyomva → Widgetek → IonoProp. Mutatja a napaktivitást és a sávjavaslatot, félóránként frissül.
- **Nyelv:** lent a „🌐 English” / „🌐 Magyar” gomb. Első indításkor a telefon nyelve dönt.
- *1.0.1-től:* a Napaktivitás részben a **3 nap** sor (NOAA előrejelzés); rákoppintva a teljes összefoglaló. Viharriasztás értesítésként, ha ma vagy holnap legalább 30% a vihar esélye.
- *1.0-tól:* **Állomás** sor lent: teljesítmény (5–1000 W) és antenna (rövid, vertikál, dipól, kis vagy nagy yagi), a javaslat ehhez igazodik; a valódi vételek jelerősség szerint szűrhetők; simított, többszínű sávtérkép.
- *0.9.1-től:* **Meteor** sor a javaslat alatt, **❓ Mit jelentenek az értékek?** gomb, **Távolság mérföldben** kapcsoló.

## NCDXF jeladók *(1.1-től)*

A **Jeladók (NCDXF) »** gomb (a Napaktivitás rész alatt) megmutatja, melyik jeladó szól most 14,100, 18,110, 21,150, 24,930 és 28,200 MHz-en. A 18 jeladó 10 másodpercenként váltja egymást, a teljes kör 3 perc.

- Minden sorban: hívójel és hely, az esély, irány és távolság, hány másodpercig szól még, és ki jön utána.
- Esély: `+`, `++`, `+++` vagy **zárva** (CW-re, a jeladó 100 W-jára és a saját antennádra számolva). **nem ad:** a jeladó most nem sugároz. **?:** nincs adat az állapotáról.
- Sorra koppintva az ablak bezárul, és a térképen látszik az útvonal (görgess fel hozzá, ha nem látod).
- A menetrend internet nélkül is működik, a telefon órája alapján, ezért az legyen pontos. Az állapotlista az ncdxf.org-ról jön, naponta egyszer.