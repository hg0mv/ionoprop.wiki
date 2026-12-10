# Parancssori program

*English: [[Command line program]]*

Ugyanaz a számolás szöveges kiírással: Linuxon `ionoprop`, Windowson `ionoprop-cli.exe` (parancssorból, cmd-ből vagy PowerShellből indítsd). A grafikus programban beállított lokátort és saját célokat használja.

```
ionoprop                 # a beállított lokátorral
ionoprop -l JN97xx       # más lokátorral (csak erre a futásra)
ionoprop -T FN20 -T VK6  # további célterületek: lokátor, hívójel vagy prefix
ionoprop -u FT8          # üzemmód (SSB, CW, FT8)
ionoprop -p 10 -A vertical  # 10 W, vertikál (1.0-tól; csak erre a futásra)
ionoprop -F list         # célterületek listája
ionoprop -F 2            # 24 órás előrejelzés a 2. célra (vagy -F FN20)
ionoprop -s              # csak az adatok, sávjavaslat nélkül
ionoprop -C              # színek nélkül (pl. fájlba íráshoz)
ionoprop -f              # letöltés akkor is, ha van friss adat
ionoprop -h              # súgó
```

`-p` teljesítmény: 5, 10, 25, 50, 100, 200, 500, 1000 W; `-A` antenna: `short` (rövid/beltéri), `vertical` (vertikál/end-fed), `dipole`, `yagi3` (kis yagi), `yagi5` (nagy yagi). Alapból a grafikus programban beállított értéket használja.

További kapcsolók: `-n` az ionoszondák száma, `-a` a mérések legnagyobb kora órában, `-c` legkisebb megbízhatóság (0–100, alapból 25).

## Ellenőrzés valódi vételekkel

```
ionoprop -P 60           # 60 percig gyűjt a PSK Reporterről, utána kiértékel
ionoprop -V 7            # kiértékelés az utolsó 7 nap naplójából
ionoprop -V 7 -W         # ... és a javasolt paraméterek mentése
```

Részletek: [[Valódi vételek]].

A parancssori program magyarul ír ki.