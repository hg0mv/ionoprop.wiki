# Shack display, Raspberry Pi

*Magyarul: [[Shack-kijelző]]* · *from 0.9*

IonoProp can run all the time on a separate monitor or on a small Raspberry Pi screen, like HamClock used to.

## Full screen

- `F11`: full screen on/off. `Esc`: leave full screen (it does not quit).
- The mouse pointer disappears after 4 seconds without movement.
- If there is no network yet (e.g. at power-on), the program retries the download every minute.

## Start options

| Option | Meaning |
|---|---|
| `-F` | start in full screen |
| `-C 30` | the map changes every 30 seconds: MUF, foF2, 40, 20, 15, 10 m. It pauses for 60 seconds when you touch something. |
| `-N` | without PSK Reporter |
| `-g 1600x950` | window size |

**On Windows:** in the shortcut's Properties → Target field, add `-F -C 30` after `IonoProp.exe`.

## Raspberry Pi

Pi 3, 4, 5; 64-bit Raspberry Pi OS recommended. Build as on Ubuntu (see [[Installation]]), then:

```
make autostart
```

This installs it in `~/.local/bin`, and it starts full screen with `-F -C 30` when you log in.

- Other options: `make autostart KIOSK_ARGS="-F -C 60 -N"`
- Turn it off: `make no-autostart`
- **Small screens** (1024x600, 800x480): the program scales itself down. At 800x480 the text is small; 1024x600 or larger is recommended. Manual: `IONOPROP_SCALE=0.8 ./ionoprop-gui`
- **Keep the screen on:** `sudo raspi-config` → Display Options → Screen Blanking → No.
- If autostart does not work (older or custom desktop), add this to `~/.config/labwc/autostart`: `~/.local/bin/ionoprop-gui -F -C 30 &`
- Without a window manager (bare X, kiosk) it also fills the screen.

## High-resolution screens

On Windows it follows the system scaling (e.g. 125%, 150%) with sharp text. On Linux: `IONOPROP_SCALE=1.5 ./ionoprop-gui` (between 0.5 and 3).