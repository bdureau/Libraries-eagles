# Libraries-eagles
This repository contains my Eagle libraries for my altimeters

`bear_altimeters_lib.lbr` contains the symbols, packages and devices that I use to draw the boards. It was saved with Eagle 7.6.

## Main components

- **Microcontrollers**: ATmega328, ATtiny84, STM32F103C8T6 module, ESP-WROOM-03, ESP32-C3F
- **Pressure sensors**: BMP180, GY-68 BMP180 module, BMP280
- **Load cell amplifier**: HX711
- **Memory**: 24 series I2C EEPROM
- **LoRa modules**: E22-900T30S, E220-400T30
- **Power**: IRLZ44Z and NMOS transistors, 78xx and REG1117 regulators, diodes
- **Connectors**: screw terminals, JST, DF13, pin headers
- **Others**: buzzers, switches, crystal, resistors and capacitors

## How to use it

1. Download `bear_altimeters_lib.lbr`
2. Copy it to your Eagle `lbr` folder
3. In Eagle, choose **Library > Use...** and select the file

Some of the parts come from other Eagle libraries such as the SparkFun ones. Credit goes to those who made them.

## Website

Documentation and more information about my altimeters and my rocketry projects: [Bear Altimeters](https://bear.altimeter.bdureau.com/)
