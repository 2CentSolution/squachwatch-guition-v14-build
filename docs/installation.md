# Installation report

Date: December 4, 2026.

The boxed mini-manual specified a USB-A to USB-C cable. USB2 powered the board, and macOS exposed the USB-to-serial interface. Espressif esptool 5.7.0 identified the ESP32 and read its entire factory flash over USB2. The private 4 MiB image matched a second independent read. A restore has not been attempted.

Safari displayed the flasher's Web Serial compatibility notice before any write started. Desktop Brave reached the serial chooser and installer. The browser held the serial port during the session. Quitting and reopening Brave released it. Closing only the tab was suggested but its result was not reported.

| Attempt | Selected profile | 80 MHz | Full erase | Display outcome |
| --- | --- | --- | --- | --- |
| 1 | ST7789, v1.51.2 | On, default | Off | White screen |
| 2 | ST7789, v1.51.2 | Off | On | White screen |
| 3 | DIYmalls JC2432W328C, v1.51.2 | On | Unreported | White screen |
| 4 | Generic 2.8-inch CYD · ILI9341 | Off | Unreported | Display worked |

The chosen firmware release for attempt 4 was planned as v1.51.2. The installed version and elapsed flash time were not established.

## Notes for WARCHALK

- The flasher defaults to 80 MHz on the first tested profile. In Step 2, expand **Advanced: overclock** and change the checkbox before **Connect & Install**.
- The DIYmalls name on the retailer listing corresponds here to the resistive ESP32-2432S028R kit. The flasher's DIYmalls profile is labeled for the capacitive JC2432W328C model.
- **Identify My Board** returned the chip family, major revision, and device MAC. The displayed result omitted the firmware version.
- **Set Time & Zone** reported sending US Central without a reply on two attempts. Manual setup was proposed and its outcome is unreported.
- The repurposed 63.2 GB microSD was formatted on macOS as one MBR/FAT32 partition. With the card fitted, no on-screen error appeared. Both serial captures ended at the ROM boot handoff without application SD status.

The chronology includes failed flashes and the configuration change that produced a working display. The match between the working ILI9341 profile and the physical LCD controller remains an inference.
