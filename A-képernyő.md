# A képernyő

*English: [[The screen]]*

![Asztali változat](https://github.com/hg0mv/ionoprop/raw/main/img/asztali.jpg)

## Fejléc

A fejlécben található: a QTH (kattintásra módosítható), az idő (most vagy előre), az üzemmód (SSB / CW / FT8), a **Riasztás** ki/be, a **Rádió** beállítása, a **HU / EN** nyelvváltó és a **?** gomb (magyarázatok, 0.9.1-től).

## Térkép

- **MUF-térkép** (`M`): a MUF(3000) színekkel. 35 MHz fölött lila, 50 MHz-nél fehér.
- **foF2-térkép** (`F`): az F2 réteg kritikus frekvenciája.
- **Sávtérkép** (`1`…`9`, `0`, `-`, `=`, `C`): hová jut el a jeled azon a sávon. Zöld jó, sárga közepes, narancs gyenge.

A térképen látszik még: az éjszakai árnyék, a Nap helye, a **szürkevonal** (halvány arany sáv), az ionoszondák (színük a mért MUF), a QTH (piros pont) és a kijelölt cél útvonala az ugrási pontokkal. A valódi vételek fehér pontok, a sporadikus E-felhők lila foltok.

Kattintás a térképen: új cél azon a ponton (útvonal + előrejelzés).

*1.0.1-től:* a térkép fölött az egérgörgő a mutató helyére nagyít (legfeljebb ×8), a nagyított térkép egérrel húzható, dupla kattintásra visszaáll a teljes térkép.

## Jobb oldal

- **Napaktivitás:** SFI (és 90 napos átlaga), Kp, röntgen (fler-osztály). *1.0.1-től* a **3 nap** sor a NOAA előrejelzéséből: várható napfluxus, viharesély, fleresély. Rákattintva (vagy `E`) jön a teljes összefoglaló: mit jelent ez a rádiózásra, és napi táblázat.
- **Rétegek:** foF2, hmF2, MUF, foE a QTH fölött, és a közeli ionoszonda foEs-mérése. A `~` jel: a közelben nincs ionoszonda, az érték becslés.
- **Javaslat:** a legjobb sáv közelre, Európába és DX-re, az **Es most** sor (sporadikus E nyitás), és 0.9.1-től a **Meteor** sor (lásd [[Meteorrajok]]).
- **Célterületek:** sávonként, színekkel. Fehér pötty: erős valódi vétel arra; szürke karika: csak gyenge (FT8) vétel; piros pont: zavar (sarki fény, napkitörés). A ★ a saját célterület.

## Alul: 24 órás előrejelzés

A kijelölt célra óránként, sávonként. Fejlécében a QTH és a cél napkeltéje, napnyugtája (helyi idő), alján a NOAA Kp-előrejelzése (5 fölött piros: geomágneses vihar várható). Kattintás egy oszlopra: ugrás arra az órára.

## Időcsúszka

A ◀ ▶ gombokkal, a nyilakkal vagy az egérgörgővel 0–23 órát előre léphetsz. A térkép, a rétegek és a táblázat az adott időpontra számol.