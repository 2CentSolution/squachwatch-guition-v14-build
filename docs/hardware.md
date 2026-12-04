# Hardware and evidence

| Item | Observation |
| --- | --- |
| Package | DIYmalls ESP32-2432S028R, 2.8-inch resistive touchscreen kit |
| PCB | ESP32-2432S028 · GUITION · V1.4 |
| SoC | esptool reported ESP32-D0WD-V3 rev 3.1 and a 40 MHz crystal |
| Flash | 4 MiB detected |
| Touch controller | XPT2046 marking visible |
| USB1 | Micro-B connector |
| USB2 | USB-C connector. Power and bootloader access verified with USB-A to USB-C. |
| Antenna | Printed antenna and miniature RF socket visible. Socket routing unverified. External antenna deferred. |
| Display | Factory demo rendered. SquachWatch ILI9341 profile worked at standard clock. Physical controller ID unverified. |

Purchase reference: [DIYmalls ESP32-2432S028R kit on Amazon](https://www.amazon.com/dp/B0D8W9DSYZ). The tested unit carried the GUITION V1.4 marking shown in the photos. Verify the revision and panel on any unit received.

### Seller pinout reference

The [Amazon product images](https://www.amazon.com/dp/B0D8W9DSYZ) show a dual-port board and label the Micro-USB and USB-C connectors, TF slot, BOOT and RST buttons, UART header, speaker header and expansion headers. One expansion-header image shows a PCB marked V1.2. Treat these drawings as seller reference material for the board family.

| Circuit | Seller's pin labels |
| --- | --- |
| microSD SPI | MISO GPIO19, MOSI GPIO23, SCK GPIO18, CS GPIO5 |
| Light sensor | GPIO34 |
| P3 | GND, GPIO35, GPIO22, GPIO21 |
| CN1 | GND, GPIO22, GPIO27, 3.3 V |

The SD and light-sensor assignments agree with the supplied GUITION V0.1 schematics. The seller's CN1 GPIO22 label agrees with the tested V1.4 silkscreen. The listing also calls out GPIO21 as the display backlight signal and recommends assigning custom I²C pins when using CN1. These comparisons establish documentation and label agreement. Electrical continuity and SD mounting on the tested V1.4 remain unverified.

### Manufacturer drawings

The GUITION package contained V0.1 LCM and MCU schematic sheets. The MCU sheet shows a single Micro-B connector. The V1.4 PCB has a second USB connector and its CN1 silkscreen shows IO22 where V0.1 leaves a pin unconnected. The exact V1.4 schematic and USB-C CC wiring remain open.

- [Rear PCB](../photos/WARCHALK-0001-rear.png)
- [USB receptacles](../photos/WARCHALK-0002-usb.png)
- [Front display before assembly](../photos/WARCHALK-0003-front.png)

These project photo copies were checked for embedded metadata. The package includes original project photos and links to external references. Upstream firmware is available from its own repository.

- [GUITION downloads](https://www.guition.com/model-selection)
- [SquachWatch source and documentation](https://github.com/skizzophrenic/SquachWatch-CYD)
