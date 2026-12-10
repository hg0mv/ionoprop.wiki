# Valódi vételek (PSK Reporter)

*English: [[Real spots]]*

Az IonoProp nem csak jósol: a **PSK Reporter** valódi vételeivel azt is megmutatja, mi működik éppen.

## Hogyan működik

A program feliratkozik a PSK Reporter szerverére (`mqtt.pskreporter.info`) a QTH körüli (kb. 300 km-es) körzetre, adóként és vevőként is. Minden olyan vétel beérkezik, amelynek egyik vége a közeledben van, nem csak a saját hívójeledé. Adni ehhez nem kell.

**Ki/be:** `P` billentyű. Androidon lent a kapcsoló (csak amíg az app a képernyőn van, az akkumulátor kímélése miatt).

## Mit látsz

- **Sávtérképen:** fehér pontok mutatják, hova jutott el ténylegesen jel a környékedről az utóbbi 30 percben.
- **A célterület-táblázatban:**
  - **teli fehér pötty:** erős jel (−10 dB vagy jobb, SSB-n is hallható lenne),
  - **szürke karika:** csak gyenge, FT8-szintű jel (ez szórással, rövid nyitással is átjuthat, amikor a sáv „rendesen” nincs nyitva).

A jelzéshez legalább 2 különböző állomáspár kell, a távoli végnek 800 km-en belül kell lennie a célhoz, és az útnak hasonló hosszúnak.

Így közvetlenül látod, egyezik-e az előrejelzés a valósággal.

**Szűrés jelerősség szerint** *(1.0-tól)*: a `D` billentyűvel (vagy a fejlécben a PSK feliratra kattintva), Androidon lent a választóval beállíthatod, hogy csak az erősebb vételek számítsanak: mind, ≥ −20 dB … 0 dB. A szűrő mindenhol érvényes: térkép, táblázat, **Es most** sor, Es-riasztás. Alapból mind látszik.

## Ellenőrzés és hangolás

A program minden vételnél kiszámolja, mit jósolt volna arra az útra, frekvenciára és időre, és naplózza. Ebből statisztika készül:

- **Androidon:** a **Stat** gomb (7 nap), „Javaslat mentése” gombbal.
- **Parancssorból:** `ionoprop -V 7` (kiértékelés az utolsó 7 napból), `ionoprop -V 7 -W` (a javasolt paraméterek mentése). Lásd [[Parancssori program]].

A jelentés sávonként megmutatja a találati arányt, és javaslatot tesz a MUF-szorzóra és az elnyelési határokra. A mentett értékekkel mindkét program számol (a `params.conf` törlésével visszaállnak az alapértékek).

**Korlátok:**
- A vételek csak azt mutatják, ami **működött**. Ha egy sávon nincs vétel, abból nem tudni, hogy zárva volt-e (lehet, hogy senki sem adott). Ezért a hangolás csak lazítani tud a határokon, szigorítani nem.
- A vételek nagy része FT8, ami nagyon gyenge jeleket is vesz.
- A 100 km alatti vételeket (földi hullám) a program eldobja.
- Javaslatot csak legalább 300 vétel, 100 erős jel és 6 órányi adat után ad.