# E-Paper badge project

A compact e-paper badge project built around the ESP32-C3 SuperMini. Fully open-source hardware.

## Hardware

| Component | Description |
|-----------|-------------|
| ESP32-C3 SuperMini | Main microcontroller with Wi-Fi |
| WeAct 1.54" e-Paper | 200x200 resolution, 4-line SPI |
| TP4056 (USB-C, with protection) | LiPo charger |
| LiPo 402030 3.7V 200mAh | Battery |

## PCB

- 2-layer PCB, 50x40mm
- Front side: e-paper connector
- Back side: ESP32, TP4056, JST LiPo connector
- Designed with KiCad 9

## Pinout

| ESP32-C3 GPIO | e-Paper |
|---------------|---------|
| GPIO4 | SCL |
| GPIO6 | SDA |
| GPIO7 | CS |
| GPIO2 | D/C |
| GPIO1 | RES |
| GPIO0 | BUSY |

## Power

- LiPo charged via TP4056 USB-C
- TP4056 OUT+ → ESP32 5V pin
- ESP32 3.3V regulator powers the e-paper

## Schematic

![schema](./assets/badge_eink.svg)

## Firmware

WIP

## Resources

WeAct github project : https://github.com/WeActStudio/WeActStudio.EpaperModule

