# Rig control

*Magyarul: [[Rádióvezérlés]]*

IonoProp tunes a Yaesu radio (CAT control, e.g. **FT-891**) to the chosen band with one click. Newer Yaesu radios with similar CAT commands may also work.

## Setup

Press `X` (or click **“Radio”** in the header) and enter the port and speed:

- **Windows:** e.g. `COM5,38400`. In Device Manager the FT-891 is the “Silicon Labs Dual CP2105 … Enhanced” port.
- **Linux:** e.g. `/dev/ttyUSB0,38400`. Your user must be in the `dialout` group:
  ```
  sudo usermod -aG dialout $USER
  ```
  (then log out and in again).

The speed is in the radio's menu (FT-891: 05-06 CAT RATE).

## Use

**Right-click** a band cell in the table (or a band button): the radio tunes to that band, to the usual frequency of the chosen mode (for FT8 e.g. 14.074 MHz, in DATA-USB mode).

The program **only sends frequency and mode**, it **never keys the transmitter**. It switches DTR and RTS off when opening the port.

There is no rig control on Android.