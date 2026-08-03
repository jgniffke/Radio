# Radio

Example firmware code for a Silicon Labs Si477x AM/FM receiver, driven by a
Silicon Labs C8051F340 microcontroller. Sourced from the Silicon Labs
Si47xx example code package (Silicon Labs IDE / HI-TECH toolchain project).

## Layout

- `src/commanddefs.h` — Si47xx command and status-bit definitions (POWER_UP,
  FM_TUNE_FREQ, FM_RDS_STATUS, AM_TUNE_FREQ, etc.)
- `src/FMRXautoseek.c` — Band-scan routine that populates a 15-slot preset
  array with the strongest stations found.
- `src/FMRXrds.c` — RDS/RBDS decoding: PI, PTY, Program Service, Radio Text
  (basic and error-tolerant variants), alternate frequency list, and clock
  time, plus block-error-rate tracking.
- `ide/cyglink.txt` — Linker object list from the original Silicon Labs IDE
  project.
- `ide/example.wsp` — Original Silicon Labs IDE workspace file.

## Missing pieces

The two C files reference headers and modules that are part of the full
Silicon Labs example package but are not yet in this repo:

- `typedefs.h`, `portdef.h`, `FMRXrds.h`, `si477xFMRX.h`
- `main.c`, `io2w.c` / `io2w_aux.c` (two-wire/I2C layer), `si477x_low.c`,
  `si477xFMRX.c`, `FMRXtest.c`, `AMRXtest.c`, `AMRXautoseek.c`,
  `si477xAMRX.c`, `STARTUP.A51` (see `ide/cyglink.txt` for the full object
  list the original project linked)
