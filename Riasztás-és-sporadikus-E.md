# Riasztás és sporadikus E

*English: [[Alerts and sporadic E]]*

## Riasztás sávnyitáskor

A program percenként ránéz az adatokra, és ha valami kinyílt, a térkép tetején **lila sáv** jelenik meg (és a gép sípol). Kattintásra eltűnik.

Mikor szól:
- **sporadikus E** 10 / 8 / 6 m-en (valódi vételek vagy a közeli ionoszonda szerint),
- **F2 nyitás** 8 / 6 m-en bármelyik cél felé,
- ha a **saját (★) célterületeid** felé 20 és 10 m között legalább közepes lesz egy sáv,
- *(0.9.1-től)* egy nagy **meteorraj** csúcsa előtti és utáni napon (lásd [[Meteorrajok]]),
- *(1.0.1-től)* ha a NOAA szerint ma vagy holnap legalább 30% az esélye egy **geomágneses viharnak** (a felső sávok gyengülhetnek).

Ugyanarra legfeljebb 3 óránként szól, és újraindítás után sem jelez újra ugyanarra.

**Ki/be:** `A` billentyű, vagy kattintás a fejlécben a **„Riasztás”** feliratra.

Androidon a riasztás értesítésként jön, akkor is, ha az app nincs megnyitva (lásd [[Android-alkalmazás]]).

## Sporadikus E (Es)

A sporadikus E hirtelen, foltszerű, erős E réteg, főleg nyáron. 10, 8 és 6 m-en rövid, erős nyitásokat okoz. **Előre nem jelezhető**, csak az éppen zajló nyitás látszik.

Az IonoProp kétféleképpen veszi észre:
1. **Valódi vételekből:** azok a vételek, amelyek rövid úton, jóval az F2 MUF fölött jöttek, Es-nek számítanak. Az útjuk közepe lila „felhőként” látszik a térképen. Ehhez be kell kapcsolni a valódi vételeket (`P`, lásd [[Valódi vételek]]).
2. **Az ionoszondából:** a közeli ionoszonda (1200 km-en belül, 90 percen belüli mérés) foEs-értéke a **Rétegek** alatt látszik, a belőle számolt Es-MUF-fal (2000 km-es úton kb. 5,3 × foEs).

A **Javaslat** alatt az **Es most** sor mutatja, melyik sávon van éppen Es-nyitás (legalább 2 különböző állomáspár kell hozzá).