# STM32 Smart Temperature Monitor

## Project Overview
Real time temperature and humidity monitoring system
using STM32F103C8T6 with DHT22 sensor and FreeRTOS.

## Hardware Required
- STM32F103C8T6 Blue Pill board
- ST-Link V2 programmer
- DHT22 temperature and humidity sensor
- Jumper wires and breadboard

## Software Used
- STM32CubeIDE 2.1.1
- STM32CubeMX 6.17.0
- FreeRTOS

## Pin Configuration
| Pin | Function |
|---|---|
| PC13 | Onboard LED |
| PA1 | DHT22 Data Pin |
| PA9 | UART TX |
| PA10 | UART RX |

## Features
- [ ] Read temperature from DHT22 sensor
- [ ] Read humidity from DHT22 sensor
- [ ] Display data over UART serial monitor
- [ ] FreeRTOS task for sensor reading
- [ ] Alert LED when temperature crosses 40 degree C

## Project Status
🔨 Currently building — components arriving soon

## What I am learning from this project
- STM32 HAL library
- I2C/UART communication
- FreeRTOS task management
- Sensor interfacing
