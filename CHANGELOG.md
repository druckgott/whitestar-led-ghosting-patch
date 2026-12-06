# Changelog

## v1.0.0 – 2026-12-06

First release.

### What it is

A browser tool that adjusts the lamp-matrix timing in your own Whitestar CPU ROM so LED lamps
no longer ghost. Nothing is installed or uploaded; the ROM stays in your browser. The version
text is not changed, so settings, audits and high scores are kept.

### Included

- Patcher page (`index.html`, `patch.js`) with description in English and German.
- Regular patch: old column data stay on until new data replace them; rows without a lit lamp
  are not switched on (row 1 gets a 2.5 µs pulse for the I/O board watchdog).
- Alternative patch (checkbox, not offered for TSPP): switches the row off earlier, for ROMs
  where the regular patch still leaves ghosting. Lamps about 5–8 % dimmer.
- Safety checks: the patcher finds the lamp driver itself and refuses any ROM where a check fails.
- Local start on Windows by double-click: `start.bat` + `serve.ps1` (web server on
  `http://localhost:8792`, reachable only from your own computer).
- Self-check for your own ROMs: `node test.js <your-cpu-rom> [...]`.
- MIT license with a requirement to link the original repository.

### Supported ROMs

| ROM | Status | Test-menu checksum after patch |
|---|---|---|
| The Simpsons Pinball Party CPU 5.00 | real machine, measured (ghost current 60–110 µA → 0.0 µA) | `$D9FF` |
| The Simpsons Pinball Party CPU 4.00 | emulator only | `$37FF` |
| The Simpsons Pinball Party CPU 3.00 | emulator only | `$A1FF` |
| The Simpsons Pinball Party CPU 2.04 | emulator only | `$59FF` |
| The Lord of the Rings CPU 10.02 (US) | real machine (user report, regular patch) | `$A4FF` |
| The Lord of the Rings CPU 8.00 | emulator only | `$7DFF` (alternative `$75FF`) |
| Playboy CPU 5.00 | real machine (user report): use the alternative patch | `$65FF` (alternative `$5EFF`) |
| Godzilla CPU 2.05 | emulator only (regular patch) | `$9AFF` |
| GoldenEye CPU 4.04 | not supported, refused by the safety checks | – |

Use at your own risk and always keep your original EPROM. This repository contains no ROM data.
