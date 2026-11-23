# Rádióvezérlés

*English: [[Rig control]]*

Az IonoProp a Yaesu rádiót (CAT-vezérléssel, pl. **FT-891**) egy kattintással a kiválasztott sávra állítja. A hasonló CAT-parancsokat használó újabb Yaesu rádiók is működhetnek.

## Beállítás

Nyomd meg az `X` billentyűt (vagy kattints a fejlécben a **„Rádió”** feliratra), és add meg a portot és a sebességet:

- **Windows:** pl. `COM5,38400`. Az Eszközkezelőben a „Silicon Labs Dual CP2105 … Enhanced” port az FT-891-é.
- **Linux:** pl. `/dev/ttyUSB0,38400`. A felhasználónak a `dialout` csoportban kell lennie:
  ```
  sudo usermod -aG dialout $USER
  ```
  (utána ki- és bejelentkezés kell).

A sebesség a rádió menüjében van (FT-891: 05-06 CAT RATE).

## Használat

**Jobb kattintás** egy sávcellára a táblázatban (vagy egy sávgombra): a rádió arra a sávra áll, a választott üzemmód szokásos frekvenciájára (FT8-nál pl. 14,074 MHz, DATA-USB módban).

A program **csak frekvenciát és üzemmódot** küld, **adásba nem kapcsol**. A DTR és RTS jelet megnyitáskor kikapcsolja.

Androidon rádióvezérlés nincs.