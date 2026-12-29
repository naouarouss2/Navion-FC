# Navion FC

## What is it
It is a small all-in-one flight controller used for autonomous vehicles.

It will run Ardupilot and is compatible with any type of autonomous vehicles.

## Features ✅
-  Barometer
-  IMU
-  Magnometer
-  10 PWM outputs
-  PPM/SBUS input
-  4 Neopixel outputs
-  MicroSD Card Reader
-  USB-C Connector
-  SWD Debugging Interface
-  3 UART Headers
-  1 USART Header
-  1 I²C Header
-  Safety Switch Header
-  16MB External Flash
-  Battery Voltage Monitoring
-  Up to 40V battery input voltage
## Why do I want to make it ? 🛠️

I have always been passionate about autonomous vehicles and wanted to build a universal solution that can run all of the vehicles I'll be building in the future.

That's why I made my flight controller extremely modular and versatile.

## How does it work ?

-  You attach all of your ESCs and Servos to the PWM outputs.

-  Attach neopixel strips to the top neopixel headers (You should power them externally).

-  Connect a standard Pixhawk 2.4.8 (or similar) GPS module (You need to swap the connectors for JST-XH connectors) to the GPS and I²C headers.

-  Connect the battery to the battery header.

-  Connect the RC receiver to the PPM/SBUS header (and configure it accordingly later).

-  Connect a telemetry module to the USART2 header.

-  You can connect other UART accessories like a Lidar to the UART2 and UART3 headers.

-  Then you configure your peripherals in **Mission Planner**, setup your flight controller, plan a mission, and you should be good to go !

## PCB 

### Schematic

<img width="4096" height="2896" alt="image" src="https://github.com/user-attachments/assets/71846872-0f1b-4185-89c0-578cdbc98237" />

### Routing

<img width="1053" height="801" alt="image" src="https://github.com/user-attachments/assets/1aa17a6e-e775-4749-b414-447b372fd61a" />

## 3D Deisgn 🎨

<img width="901" height="717" alt="image" src="https://github.com/user-attachments/assets/f7469d78-7478-428b-be6f-12c3d8ba1a74" />

<img width="852" height="701" alt="image" src="https://github.com/user-attachments/assets/e3d9691a-3380-4c3d-80c9-2940a213f71c" />

## Firmware

This flight controller will run a custom ported version of the **[Ardupilot firmware](https://github.com/ArduPilot/ardupilot)**

## Disclaimer ⚠️

This project is still untested.

Please do not order yet, as this PCB design hadn't been confirmed for manufacturing yet.

## Credits ❤️
Project made by : **Oussama NAOUAR**

Total logged working hours : **46 hrs**

Made as part of the **Hack Club Forge** program.

## BOM 💵

|Part             |Quantity|Service Provider     |Link                                                                                                              |Unit Price (USD)|Total Price|
|-----------------|--------|---------------------|------------------------------------------------------------------------------------------------------------------|----------------|-----------|
|PCB              |1       |JLC PCB              |N/A                                                                                                               |18.61           |18.61      |
|PCB Assembly     |1       |JLC PCB              |N/A                                                                                                               |215             |215        |
|Shipping         |1       |FedEx                |N/A                                                                                                               |35.01           |35.01      |
|JST-XH Connectors|1       |Tuni Smart Innovation|https://tuni-smart-innovation.com/products/kit-connecteur-xh-2p-3p-4p-5-broches-2-54mm?_pos=4&_sid=b86ec507d&_ss=r|5.87            |5.87       |
|Push Buttons     |2       |Tuni Smart Innovation|https://tuni-smart-innovation.com/products/bouton-poussoir-4pin-6x6x14mm?_pos=9&_sid=8aa0d1645&_ss=r              |0.16            |0.32       |
|2.54mm Male Pins |3       |Tuni Smart Innovation|https://tuni-smart-innovation.com/products/barrette-secable-2-54-m-m-40-pines?_pos=6&_sid=9c7679a70&_ss=r         |0.16            |0.48       |
|MicroSD Card     |1       |Tuni Smart Innovation|https://tuni-smart-innovation.com/products/carte-memoire-sandisk-32gb-classe-10?_pos=15&_sid=e830af131&_ss=r      |7.45            |7.45       |
|Total            |        |                     |                                                                                                                  |                |282.74     |
