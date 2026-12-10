# RFID RC522 + STM32

Reading MIFARE cards with an RC522 module over SPI on an STM32F103C8T6 (Blue Pill). When a card is detected, the on-board LED on PC13 blinks for 500 ms. The card UID ends up in `CardID[]`, and I watched it with Live Expressions in STM32CubeIDE.

Hardware: STM32F103C8T6, RC522 module, ST-Link, 3.3 V supply.

![Wiring](schematic/schematic.jpg)

## Code

- `code/rc522.c`, `code/rc522.h`: small RC522 driver (register read/write over SPI, init, card check).
- `code/main.c`: only the parts I added to the CubeMX-generated `main.c` (the `USER CODE` sections).

To build it, create a CubeMX project for the F103C8, then enable SPI1 and set up three GPIO outputs labelled `RC522_CS`, `RC522_RST` and the LED on PC13. Copy the driver files into `Core/` and paste the `USER CODE` blocks into `main.c`.

The EasyEDA source of the schematic is in `schematic/schematic_easyeda.json`. The report (in Vietnamese) is in `docs/report.pdf`.

## Videos

- Walkthrough: https://youtu.be/5bsbJDN3KpU
- Demo: https://youtu.be/-p5AeXRZoq8

## Author

Giang Vinh Huy, HCMUTE

## License

MIT
