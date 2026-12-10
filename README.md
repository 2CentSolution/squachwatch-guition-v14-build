# SquachWatch on a GUITION V1.4 CYD

A Systems Lab build report for the SquachWatch firmware featured by WARCHALK. This report covers one DIYmalls ESP32-2432S028R kit with a GUITION V1.4 PCB.

**Working display profile:** Generic 2.8-inch CYD · ILI9341, with 80 MHz off.

| Tested item | Result |
| --- | --- |
| Factory display | Factory demo rendered before flashing |
| USB2 | USB-A to USB-C powered the board and provided serial bootloader access |
| Factory backup | Two complete 4 MiB reads matched byte-for-byte. Restore untested. |
| SquachWatch display | Worked with the ILI9341 profile at the standard clock |
| Web clock setup | Time and US Central sent twice without acknowledgement |
| microSD | 63.2 GB FAT32 card inserted and no on-screen error. Mount and writes unverified. |

The installed firmware version was not independently confirmed on the successful attempt. Touch response and repeatable cold boot remain open.

- [Installation report](docs/installation.md)
- [Hardware and evidence](docs/hardware.md)
- [Upstream firmware and operating guide](https://github.com/skizzophrenic/SquachWatch-CYD)
- [Official web flasher](https://squachwatch.com/)

---

## December 10, 2026 — Investigation Closeout

### CYD01: GUITION V1.4 / ILI9341

**Status: Investigation closed.**

The original board successfully renders the display and detects physical touch input, but touchscreen calibration remains unsuccessful.

Four experimental firmware iterations were conducted:

- EXP001: Bypass capacitive touch initialization.
- EXP002: Instrument resistive touch acquisition.
- EXP003: Investigate raw coordinate behavior.
- EXP004: Record accepted calibration coordinates.

### Final Calibration Results

Testing was performed using a stylus.

| Target | Attempt 1 X/Y | Attempt 2 X/Y |
| --- | --- | --- |
| Upper left | 3347 / 3040 | 3340 / 3062 |
| Upper right | 1430 / 2534 | 1425 / 2506 |
| Lower right | 896 / 661 | 884 / 666 |
| Lower left | 2461 / 1410 | 2476 / 1386 |
| Center | 2131 / 1882 | 2119 / 1879 |

- Attempt 1 residual: 26.6 pixels
- Attempt 2 residual: 21.2 pixels
- Permitted residual: 9.6 pixels

Both calibration attempts failed despite reasonably repeatable raw measurements.

### Comparative Testing

A second board, designated CYD02, successfully operated SquachWatch v1.50.0 using the ST7789 firmware variant.

CYD02 passed five consecutive cold-boot tests with functional display and touchscreen operation.

### Conclusion

Hardware-related touch distortion is suspected but has not been conclusively isolated. There is insufficient evidence to identify a defect in SquachWatch itself.

Calibration tolerances were not increased simply to force acceptance.

### Final Disposition

- CYD01 retained for future non-touch applications.
- EXP004 firmware remains installed on CYD01.
- Experimental source changes, firmware and diagnostic logs are archived locally.
- Future SquachWatch testing will use CYD02.

### Attribution

SquachWatch remains the work of its original developer and contributors. Systems Lab modifications were experimental diagnostic changes.

This investigation was conducted with ChatGPT-assisted troubleshooting, source analysis and documentation.
