# tuya IoT interface module

<img src="https://github.com/msillano/tuyaDAEMON/blob/main/pics/iot-interface.jpg" width=400 /> 

From the manufacturing company ([Whadda](https://whadda.com/product/tuya-iot-interface-wpi354/)) documentation:
> Control your Arduino projects from anywhere in the world with a free app thanks to the Tuya IoT interface!
>
>Plug the Tuya IoT interface module into your Arduino by using the included 4 male wires. Then connect your Arduino with the IoT Tuya cloud by simply installing the Tuyav library, which is compatible with ATmega chipsets (or AVR platforming). This will enable you to connect with the Tuya app over WiFi and lets you control up to 5 outputs.
>
>- dimensions (W x H x D): 31.5 x 42.8 x 9.6 mm
>- power: 5 VDC
>- connectioncs: VCC, GND, TX, RX
>- available IO connections:
>    - 9 x AV (arbitrary value): string, max 255 chars
>    - 3 x DI (digital input): boolean, 1 or 0 (on or off)
>    - 3 x AI (analog input): integer, 0-4095 (suitable for 10-bit or 12-bit resolution dev boards)
>    - 5 x DO (digital out): boolean, 1 or 0 (on or off)
>    - 3 x AO (analog out): integer, 0-255
>- wireless frequency: 2.4 GHz (not compatible with 5 GHz frequency)
>- working temperature: 0-55 °C
>- typical operating power consumption: 60 mA
>- max. power consumption: 450 mA
-------------------
The description is correct but limited: Arduino is only an option. As in [Tuya documentation](https://developer.tuya.com/en/docs/iot/tuya-cloud-universal-serial-port-access-protocol?id=K9hhi0xxtn9cb), a _Tuya device_ is the union of two modules:

<img src="https://github.com/msillano/tuyaDAEMON/blob/main/pics/tuya-wifi.png" height=100 />

The MCU can be anything that can talk via serial protocol to the WiFi module. The 'tuya IoT interface' contains all unique ids and encryption keys required by the Tuya system, only is required an adequate MCU. This way it is possible to build a 'real custom Tuya device'!


Now some bad news: 
- The demo example is too big to fit in Arduino Uno, requires Arduino Mega.
- The protocol is the [standard Tuya protocol](https://developer.tuya.com/en/docs/iot/tuya-cloud-universal-serial-port-access-protocol?id=K9hhi0xxtn9cb#title-3-Protocol%20details), not so simple (see [also here](https://github.com/Velleman/Tuyav/blob/master/extras/Protocol%20Tuya%20IoT%20interface.pdf)).
- Of course, the manufacturing companies that produce tuya-enabled devices have a simplified plug-and-play [development environment](https://images.tuyacn.com/smart/aircondition/Guide-to-Interworking-with-the-Tuya-MCU.pdf), not available for a DIY user, making a custom MCU from scratch. 

So when to use this module? I think in medium projects, requiring remote control and limited integration (automation) with other tuya devices, e.g. _greenhouses control_: the logic that is not possible to implement using 'automation' is implemented in an _ad hoc_ controller with 'Tuya IoT interface': it can get the user parameters and sensor data, and execute the required policy. It can control as many actuators as required via 'automation'. The result is an integrated and homogeneous custom Tuya system, but still with the limits of [that ecosystem](https://github.com/msillano/tuyaDAEMON/wiki/why-tuyaDAEMON-%3F#5-integrations-and-customizations). 

Using **tuyaDAEMON** a designer is freer: whit the 'IoT interface module' connect directly to tuyaDAEMON, it is possible to utilize 4 string DPs to send any 'standard command' and one DP to get events: so the full _tuyaDAEMON event processor_ will become a real 'tuya device', with remote control not limited only to TRIGGERs. In this case, the protocol is implemented in js, because now **node-red** is the MCU. 

[ADDENDUM] 11-2024 <br>
Here is a new adapter DIY (arduino) Tuya: see https://www.kincony.com/esp32-tuya-iot-adapter-v2.html

