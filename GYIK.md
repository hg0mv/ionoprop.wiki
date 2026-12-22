# Gyakori kérdések

*English: [[F.A.Q.]]*

**Ingyenes?**
Igen, reklám és regisztráció nélkül. Ha hasznos, a fejlesztést itt támogathatod: https://ko-fi.com/hg0mv

**Kell hozzá internet?**
Igen, az adatokat (ionoszondák, napadatok) le kell tölteni. Ha nincs net, a program a legutóbb letöltött adattal számol.

**Elküldi valahova a lokátoromat?**
Nem. A lokátor a gépeden marad. A PSK Reporter-feliratkozás csak a környéked lokátornégyzeteit kéri le, a hívójeledet nem küldi el.

**A Windows azt írja: „A Windows megvédte a számítógépet”.**
A program új, és nincs megvásárolt aláíró tanúsítványa. Kattints a „További információ”, majd a „Futtatás mindenképp” gombra.

**Androidon a Play Protect figyelmeztet.**
Válaszd a „Telepítés mindenképp” lehetőséget. Ha a 2026. december 22. előtt telepített app nem frissül, előbb töröld a régit (lásd [[Android-alkalmazás]]).

**Mit jelent a `~` jel?**
A közelben nincs ionoszonda, az érték csak becslés.

**Miért nyitott FT8-cal egy sáv, ami SSB-vel zárva van?**
Az FT8 kb. 16 dB-lel gyengébb jelet is vesz, ezért több sáv használható vele. Állítsd az üzemmódot (`U`) arra, amivel rádiózol.

**A táblázat szerint zárva van a sáv, mégis van rajta vétel.**
Lehet sporadikus E, szórás vagy rövid nyitás. A szürke karika éppen ezt jelzi: gyenge, FT8-szintű vétel, amikor a sáv „rendesen” nincs nyitva.

**Miért nem frissül azonnal, ha megnyomom az R-t?**
A KC2G kéri, hogy ne terheljük a szerverét. A program kézi frissítésnél is legalább 5 percig a meglévő ionoszonda-adatot használja (a napadatok frissülnek).

**Mekkora kijelző kell?**
Asztalon egy átlagos monitor bőven elég. Raspberry Pi-n 1024x600 is jó, ilyenkor a program magától kicsinyít (lásd [[Shack-kijelző]]).

**Túl kicsik a betűk (nagy felbontású laptop)?**
Az 1.0.1-től Linuxon a program követi az asztal nagyítását, és sűrű kijelzőn magától nagyobb. Ha így sem jó: `Ctrl +` nagyít, `Ctrl -` kicsinyít, `Ctrl 0` visszaáll (Windowson is), és a program megjegyzi.

**Hol vannak a beállítások?**
Linuxon `~/.config/ionoprop/`, Windowson `%APPDATA%\IonoProp`. A letöltött adatok: `~/.cache/ionoprop/`, illetve `%LOCALAPPDATA%\IonoProp\cache`.

**Hibát találtam / ötletem van.**
Írj a qsl@hg0mv.hu címre, vagy nyiss egy *Issue*-t itt a GitHubon.