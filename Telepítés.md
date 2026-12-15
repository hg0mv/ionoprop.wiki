# Telepítés

*English: [[Installation]]*

A letöltések a **[Releases](https://github.com/hg0mv/ionoprop/releases)** oldalon vannak. Mindig a legfelső (legújabb) változatot töltsd le.

## Windows (10 és 11, 64 bit)

1. Töltsd le az `IonoProp-…-windows.zip` fájlt.
2. Csomagold ki egy tetszőleges mappába (pl. `Dokumentumok\IonoProp`).
3. Kattints duplán az **IonoProp.exe** fájlra.
4. Első indításkor a program megkérdezi a QTH lokátorodat (pl. `KN07sp`). Írd be, és nyomj Entert.

Telepíteni nem kell, és más program sem kell hozzá.

**Ha a Windows figyelmeztet:** az első indításkor a SmartScreen kiírhatja: „A Windows megvédte a számítógépet”. Ez azért van, mert a program új, és nincs megvásárolt aláíró tanúsítványa. Kattints a **„További információ”** feliratra, majd a **„Futtatás mindenképp”** gombra.

**Eltávolítás:** töröld a program mappáját, valamint ezt a két mappát:
- `%APPDATA%\IonoProp` (lokátor, beállítások)
- `%LOCALAPPDATA%\IonoProp` (letöltött adatok)

## Linux (Ubuntu, Debian, Raspberry Pi OS)

A Linux-változat forráscsomag, egy paranccsal lefordul.

1. Töltsd le az `IonoProp-…-linux.zip` fájlt, és csomagold ki.
2. Telepítsd a fordításhoz szükséges csomagokat (egyszer kell):
   ```
   sudo apt install build-essential libcurl4-openssl-dev libx11-dev libfreetype-dev \
                    libmosquitto-dev fonts-dejavu-core libxrandr-dev
   ```
   (a `libxrandr-dev` nem kötelező, nagy felbontású kijelzőn segít a nagyítás választásában)
3. Lépj be a kicsomagolt mappába, és fordítsd le:
   ```
   make
   ./ionoprop-gui
   ```
4. Ha a menübe is be szeretnéd tenni (ikonnal):
   ```
   make install      # a ~/.local/bin alá másolja
   make uninstall    # eltávolítás
   ```

Hasznos még:
- `make test` – tesztek mintaadatokon, internet nélkül.
- `make ionoprop` – csak a parancssori program (X11 nélkül).
- `make NOPSK=1` – PSK Reporter nélkül (ha nincs libmosquitto).

A beállítások a `~/.config/ionoprop/`, a letöltött adatok a `~/.cache/ionoprop/` mappába kerülnek.

Raspberry Pi-n állandó kijelzőként: [[Shack-kijelző]].

## Android (7-es vagy újabb)

Lásd: [[Android-alkalmazás]].