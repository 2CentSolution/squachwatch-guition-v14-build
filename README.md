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
