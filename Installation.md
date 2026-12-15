# Installation

*Magyarul: [[Telepítés]]*

Downloads are on the **[Releases](https://github.com/hg0mv/ionoprop/releases)** page. Always take the top (newest) version.

## Windows (10 and 11, 64-bit)

1. Download `IonoProp-…-windows.zip`.
2. Unpack it into any folder (e.g. `Documents\IonoProp`).
3. Double-click **IonoProp.exe**.
4. On first start the program asks for your QTH locator (e.g. `KN07sp`). Type it and press Enter.

No installation and no other software needed.

**If Windows warns you:** on first start SmartScreen may say “Windows protected your PC”. This is because the program is new and has no paid code-signing certificate. Click **“More info”**, then **“Run anyway”**.

**Uninstall:** delete the program folder and these two folders:
- `%APPDATA%\IonoProp` (locator, settings)
- `%LOCALAPPDATA%\IonoProp` (downloaded data)

## Linux (Ubuntu, Debian, Raspberry Pi OS)

The Linux version is a source package that builds with one command.

1. Download `IonoProp-…-linux.zip` and unpack it.
2. Install the build packages (once):
   ```
   sudo apt install build-essential libcurl4-openssl-dev libx11-dev libfreetype-dev \
                    libmosquitto-dev fonts-dejavu-core libxrandr-dev
   ```
   (`libxrandr-dev` is optional; it helps choose the scaling on high-resolution screens)
3. Go into the unpacked folder and build:
   ```
   make
   ./ionoprop-gui
   ```
4. To add it to the menu (with an icon):
   ```
   make install      # copies it to ~/.local/bin
   make uninstall    # removes it
   ```

Also useful:
- `make test` – tests on sample data, no internet needed.
- `make ionoprop` – command-line program only (no X11).
- `make NOPSK=1` – without PSK Reporter (if libmosquitto is missing).

Settings go to `~/.config/ionoprop/`, downloaded data to `~/.cache/ionoprop/`.

As an always-on display on a Raspberry Pi: [[Shack display]].

## Android (7 or newer)

See [[Android app]].