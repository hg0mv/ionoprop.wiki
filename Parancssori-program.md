# Parancssori program

*English: [[Command-line program]]*

Ugyanaz a számolás szöveges kiírással: Linuxon `ionoprop`, Windowson `ionoprop-cli.exe` (parancssorból, cmd-ből vagy PowerShellből indítsd). A grafikus programban beállított lokátort és saját célokat használja.

```
ionoprop                 # a beállított lokátorral
ionoprop -l JN97xx       # más lokátorral (csak erre a futásra)
ionoprop -T FN20 -T VK6  # további célterületek: lokátor, hívójel vagy prefix
ionoprop -u FT8          # üzemmód (SSB, CW, FT8)
ionoprop -F list         # célterületek listája
ionoprop -F 2            # 24 órás előrejelzés a 2. célra (vagy -F FN20)
ionoprop -s              # csak az adatok, sávjavaslat nélkül
ionoprop -C              # színek nélkül (pl. fájlba íráshoz)
ionoprop -f              # letöltés akkor is, ha van friss adat
ionoprop -h              # súgó
```

További kapcsolók: `-n` az ionoszondák száma, `-a` a mérések legnagyobb kora órában, `-c` legkisebb megbízhatóság (0–100, alapból 25).

## Ellenőrzés valódi vételekkel

```
ionoprop -P 60           # 60 percig gyűjt a PSK Reporterről, utána kiértékel
ionoprop -V 7            # kiértékelés az utolsó 7 nap naplójából
ionoprop -V 7 -W         # ... és a javasolt paraméterek mentése
```

Részletek: [[Valódi vételek]].

A parancssori program magyarul ír ki.