# Frequently asked questions

*Magyarul: [[GYIK]]*

**Is it free?**
Yes, with no ads and no registration. If you find it useful, you can support development here: https://ko-fi.com/hg0mv

**Does it need the internet?**
Yes, the data (ionosondes, solar data) has to be downloaded. Without a connection the program uses the last downloaded data.

**Does it send my locator anywhere?**
No. Your locator stays on your computer. The PSK Reporter subscription only asks for the locator squares around you; your callsign is not sent.

**Windows says “Windows protected your PC”.**
The program is new and has no paid code-signing certificate. Click “More info”, then “Run anyway”.

**Play Protect warns me on Android.**
Choose “Install anyway”. If an app installed before 22 December 2026 will not update, uninstall it first (see [[Android app]]).

**What does the `~` sign mean?**
There is no ionosonde nearby, the value is only an estimate.

**Why is a band open with FT8 but closed with SSB?**
FT8 decodes signals about 16 dB weaker, so more bands are usable. Set the mode (`U`) to the one you operate.

**The table says the band is closed, but there are spots on it.**
It may be sporadic E, scatter or a short opening. The grey ring shows exactly this: weak, FT8-level spots when the band is not “really” open.

**Why doesn't it refresh straight away when I press R?**
KC2G asks users not to overload their server. Even on a manual refresh the program keeps the ionosonde data for at least 5 minutes (solar data does refresh).

**What screen size do I need?**
On the desktop any normal monitor is plenty. On a Raspberry Pi 1024x600 works too; the program then scales itself down (see [[Shack display]]).

**The text is too small (high-resolution laptop)?**
From 1.0.1 on Linux the program follows the desktop scaling and gets bigger by itself on dense screens. If it is still not right: `Ctrl +` larger, `Ctrl -` smaller, `Ctrl 0` reset (also on Windows); the setting is remembered.

**Where are the settings?**
Linux: `~/.config/ionoprop/`; Windows: `%APPDATA%\IonoProp`. Downloaded data: `~/.cache/ionoprop/` or `%LOCALAPPDATA%\IonoProp\cache`.

**I found a bug / I have an idea.**
Write to qsl@hg0mv.hu, or open an *Issue* here on GitHub.