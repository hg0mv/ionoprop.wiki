# Hogyan számol

*English: [[How it works?]]*

## Adatok

| Adat | Forrás | Frissítés |
|---|---|---|
| Ionoszondák: foF2, MUF(3000), hmF2, megbízhatóság | prop.kc2g.com (GIRO hálózat) | 15 percenként |
| SFI (10,7 cm-es napfluxus) + 90 napos átlag | NOAA SWPC | 5 percenként |
| Kp-index (1 perces becslés) | NOAA SWPC | 5 percenként |
| Röntgenfluxus, fler-osztály (GOES) | NOAA SWPC | 5 percenként |
| Kp-előrejelzés (3 nap) | NOAA SWPC | óránként |
| Valódi vételek | PSK Reporter (MQTT) | folyamatosan |
| Szárazföldek körvonala | Natural Earth | beépítve |

Ha egy fájl még friss, a program nem tölti le újra (a KC2G kéri, hogy ne terheljük a szerverét). Kézi frissítésnél is legalább 5 percet vár a KC2G-adattal, hiba után pedig egyre hosszabb szünetet tart (0.9.1-től). Ha a letöltés nem sikerül, a régi adatot használja.

## A számolás lépései

1. **Modell bármely pontra:** egyszerű alapmodell (SFI és a Nap állása, az F2 réteg kb. 1,5 órás késésével, a téli anomáliával, az egyenlítői anomáliával, nagyon magas SFI-nél telítődéssel), amit a közeli ionoszondák mérései korrigálnak (kb. 1500 km-es körzetben). Ahol nincs mérés, ott csak becslés (`~` jel).
2. **Útvonal:** ugrásokra bontás (F2: legfeljebb kb. 3500 km, 3°-os kisugárzási szöggel), minden ugrás közepén lekérdezi a modellt. Az ugrás MUF-ja úgy van számolva, hogy 3000 km-en pontosan a mért MUF(3000) jöjjön ki. Nappal az E réteget is figyelembe veszi (legfeljebb 2000 km-es ugrás).
3. **Elnyelés (D réteg):** a napállásból és a frekvenciából, ugrásonként (egyszerűsített, ITU-R P.533 jellegű képlet). Ebből jön a LUF.
4. **Zavarok:** M1 feletti napkitörés a nappali oldalon elnémítja az alsó sávokat; Kp ≥ 4 esetén a sarki fény övezetén átmenő utak rosszabbak. A NOAA Kp-előrejelzését 1,5 óránál későbbre használja.
5. **Előrejelzés:** a jövőbeli órákra a mért eltérés fokozatosan (kb. 5 óra alatt) átadja a helyét az alapmodellnek. Napkitörést nem jelez előre.
6. **Értékelés sávonként:** +++ jó (0,85 × MUF alatt), ++ közepes, + gyenge / esetleges, . zárva. Az üzemmód (SSB / CW / FT8) a megengedett elnyelést és a MUF-határt is módosítja.

Az elnyelési határok alapértékei tapasztalatiak, a valódi vételekkel hangolhatók (lásd [[Valódi vételek]]).

## Pontosság

Az IonoProp becslés, nem garancia. A KF terjedést sok minden befolyásolja (antenna, teljesítmény, zaj, helyi zavarok), amit a program nem ismer. A valódi vételek jelzése (fehér pötty, szürke karika) segít eldönteni, egyezik-e a jóslat a valósággal.