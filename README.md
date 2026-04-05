BME280 data (temperature, air pressure and humidity) displayed on the Waveshare ILI9341 LCD by Texas Instruments' LaunchPad TMS570LS1224. The drivers are generated with Halcogen.

![BME280 and 2.4" LCD](/Doc/IMG_5060.jpg)

BME280 and 2.4" LCD


| LCD      | Port     | Function     | Pinmux | Pin Name      | MCU Pin Nr. |
|----------|----------|--------------|--------|---------------|-------------|
| VCC      | 3,3V     | Vcc          | -      |               |             |
| GND      | GND      | GND          | -      |               |             |
| DIN      | J10.35   | SPI1_MOSI    | No     | MIBSPI1SIMO   | 93          |
| CLK      | J10.32   | SPI1_CLK     | No     | MIBSPI1CLK    | 95          |
| CS       | J10.26   | Chip Select  | Yes    | MIBSPI1NCS[0] | 105         |
| DC       | J10.11   | Data/Command | Yes    | MIBSPI1NCS[1] | 130         |
| RST      | PB9      | Reset        | Yes    | MIBSPI1NCS[5] | 91          |
| BL       | -        | Backlight    |        |               |             |


| BME280   | Port     | Function     | Pinmux | Pin Name      | MCU Pin Nr. |
|----------|----------|--------------|--------|---------------|-------------|
| VCC      | 3,3V     | Vcc          | -      |               |             |
| GND      | GND      | GND          | -      |               |             |
| SCK      | J11.38   | SPI2_CLK     | Yes    | MIBSPI3CLK    | 53          |
| MOSI     | J11.37   | SPI2_MOSI    | Yes    | MIBSPI3SIMO   | 52          |
| MISO     | J11.36   | SPI2_MISO    | Yes    | MIBSPI3SOMI   | 51          |
| CS       | J11.30   | Chip Select  | Yes    | MIBSPI3CCS[1] | 37          |


![BME280 raw data burst via SPI](/Doc/bmp_125_000.bmp)

BME280 raw data burst via SPI

![Writing BME register](/Doc/bmp_125_001.bmp)

While writing the BME280 register the CS line has to stay low. On the picture the Register 0xF2 is written by value 1.



Hardware

BME280: https://seengreat.com/product/207/bme280-environmental-sensor?srsltid=AfmBOorvlymsT9w0Ea-JBnftBbgADYcXMKpadnPHUyHl7X1wOO5TTgUa

LCD: https://www.waveshare.com/wiki/2.4inch_LCD_Module?srsltid=AfmBOoqtv3bq-mZfPtsi2BxiewwQnIkomXrloIzpVwGw_HnrOcmvQZar

Launchpad TMS570LS1224: https://www.ti.com/tool/en-us/LAUNCHXL2-TMS57012

Launchpad Pinlayout: Doc folder

Video: https://youtube.com/shorts/uoJX7bs-fbc?si=4HY7b4SKRz2t9hCB



Software

Halcogen: https://www.ti.com/tool/en-us/HALCOGEN

CCS: https://www.ti.com/tool/en-us/download/CCSTUDIO/12.8.1


![Halcogen](/Doc/Halcogen.png)

Halcogen

![CCS](/Doc/CCS.png)



