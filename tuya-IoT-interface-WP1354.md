# Tuya IoT inteface

> Tuya interface that allows you to control five Arduino module outputs via WiFi network using applications for Android and iOS mobile devices. The device communicates with Arduino via UART interface, is powered by 5 V.



- Power supply voltage: 5 V
- Typical power consumption: 60 mA
- Maximum power consumption: 450 mA
- Interface: UART
- Available I/O connections:
    - 9x AV (any value): string, max 255 characters
    - 3x DI (digital input): binary, 1 or 0
    - 3x AI (analog input): integer, 0 to 4095 (suitable for 10-bit or 12-bit modules)
    - 5x DO (digital output): boolean, 1 or 0
    - 3x AO (analog output): integer, from 0 to 255
- Wireless frequency: 2.4 GHz
- Operating temperature: 0°C to 55°C
- Dimensions: 42.8 x 31.5 x 9.6 mm