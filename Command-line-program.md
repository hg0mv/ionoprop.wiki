# Command-line program

*Magyarul: [[Parancssori program]]*

The same calculation with text output: `ionoprop` on Linux, `ionoprop-cli.exe` on Windows (start it from cmd or PowerShell). It uses the locator and own targets set in the graphical program.

```
ionoprop                 # with the saved locator
ionoprop -l JN97xx       # with another locator (this run only)
ionoprop -T FN20 -T VK6  # extra targets: locator, callsign or prefix
ionoprop -u FT8          # mode (SSB, CW, FT8)
ionoprop -p 10 -A vertical  # 10 W, vertical (from 1.0; this run only)
ionoprop -F list         # list of targets
ionoprop -F 2            # 24-hour forecast for target 2 (or -F FN20)
ionoprop -s              # data only, no band advice
ionoprop -C              # no colours (e.g. to write to a file)
ionoprop -f              # download even if fresh data exists
ionoprop -h              # help
```

`-p` power: 5, 10, 25, 50, 100, 200, 500, 1000 W; `-A` antenna: `short` (short/indoor), `vertical` (vertical/end-fed), `dipole`, `yagi3` (small yagi), `yagi5` (large yagi). By default the values set in the graphical program are used.

More options: `-n` number of ionosondes, `-a` maximum age of measurements in hours, `-c` minimum confidence (0–100, default 25).

## Checking against real spots

```
ionoprop -P 60           # collect from PSK Reporter for 60 minutes, then evaluate
ionoprop -V 7            # evaluate the log of the last 7 days
ionoprop -V 7 -W         # ... and save the suggested parameters
```

Details: [[Real spots]].

Note: the command-line program prints in Hungarian.