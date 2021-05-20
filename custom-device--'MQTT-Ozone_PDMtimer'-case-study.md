# custom device  'MQTT Ozone_PDMtimer' 

### timer features

<img src="https://github.com/msillano/tuyaDAEMON/blob/main/pics/ozone01.jpg" height=220 /> <img src="https://github.com/msillano/tuyaDAEMON/blob/main/pics/ozone02.jpg" height=220 /> <img src="https://github.com/msillano/tuyaDAEMON/blob/main/pics/node-red-oz.jpg" height=220 /> <img src="https://github.com/msillano/tuyaDAEMON/blob/main/pics/android_oz.jpg" height=220 />

This is a specialized [timer for Ozone generators](https://github.com/msillano/Ozone-coronavirus-sonoff/blob/master/PROJECTS-DIY/timerPDM/timerPDM_sonoff_en.pdf) for domestic sanitation, build starting from Sonoff S20 (power plug) or a Sonoff basic and [esp_MQTT](https://github.com/martin-ger/esp_mqtt). The Sonoff switches are perfects, as price and form factors, for this application, and easy to use. The features of the timer are:
 - PDM power control: 2%-100% to better control the Ozone production.
 - Mode LOOP: for continuous cyclic use, for low concentrations. Time ON 1min..6h, time OFF 1min..6h.
 - Mode AUTO: only one cycle for chock sanitation, with a manual or remote or timed start. The manual start is delayed by 1 minute to allow the user to leave.
 - Wifi: AP for the Wifi setup and for use without a router, STA for use with a router, OTA for the software update.

This MQTT timer disposes of two interfaces: _node-red_ and smartphone (_Android_), this last built using [IoT MQTT Panel](https://play.google.com/store/apps/details?id=snr.lab.iotmqttpanel.prod).

The 'MQTT Ozone_PDMtimer' can be used:
- **Standalone**: the timer is used alone, controlling it with its button. Portable, but the timer must be configured in advance.
- **SoloAP**: The timer is configured as AP, the client (e.g. a smartphone) must have the WiFi connected directly to the timer AP. 
- **LanRouter** The timer is configured as STA and connects to the router's WiFi. The timer uses an NTP server to get the exact time. 

The details of the full 'Ozone_PDMtimer' project can be found here: [https://github.com/msillano/Ozone-coronavirus-sonoff/blob/master/PROJECTS-DIY/timerPDM/timerPDM_sonoff_en.pdf](https://github.com/msillano/Ozone-coronavirus-sonoff/blob/master/PROJECTS-DIY/timerPDM/timerPDM_sonoff_en.pdf).

### tuyaDAEMON integration

Why integrate this _MQTT Ozone_PDMtimer_ in **tuyaDAEMON**?
 - With TRIGGER we can control the timer and get notifications from any distance.
 - The DB data logging can enable statistical and commercial extensions.
 - Automations can be build to do sanification in an automatic way (e.g. when the home is empty).
 - It is a simple but good example of MQTT devices integration in **tuyaDAEMON**, easily reusable.
 
![](https://github.com/msillano/tuyaDAEMON/blob/main/pics/ScreenShot_20210520191036.png)

For this simple integration, I make a subflow that replaces the `tuya-smart-device` node, so the MQTT device is, for tuyaDAMON, a 'real' device. It can be used as a model for other MQTT devices. I use the 'dynamic retry' node because the timer and the ozone generator are often unplugged from the power outlet.

![](https://github.com/msillano/tuyaDAEMON/blob/main/pics/ScreenShot_20210520191202.png)

I [defined the DPs](), using _tuyaDAEMON.toolkit_, with the same names used in MQTT, so the implementation is a simple protocol change.
Because the Ozone_PDMtimer sends an `_info` message every second, I implemented  `refreshCycle` inside the subflow, mostly to reduce the rate.

