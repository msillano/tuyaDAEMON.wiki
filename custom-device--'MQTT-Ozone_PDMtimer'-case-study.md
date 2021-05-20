# custom device  'MQTT Ozone_PDMtimer' 

<img src="https://github.com/msillano/tuyaDAEMON/blob/main/pics/ozone01.jpg" height=250 /> <img src="https://github.com/msillano/tuyaDAEMON/blob/main/pics/ozone02.jpg" height=250 /> 

This custom device is a specialized [timer for Ozone generators](https://github.com/msillano/Ozone-coronavirus-sonoff/blob/master/PROJECTS-DIY/timerPDM/timerPDM_sonoff_en.pdf), build starting from Sonoff S20 (power plug) or a Sonoff basic and [esp_MQTT](https://github.com/martin-ger/esp_mqtt). The features of this timer are:
     - PDM power control: 2%-100% to better control the Ozone production.
     - Mode LOOP: for continuing cyclic use, low concentrations.
     - Mode AUTO: only one cycle, manual or timed start. The manual start is delayed by 1 minute to allow the user to leave.
     - Wifi: AP for setup and use without a router, STA for use with a router, OTA for the software update.

The device disposes of two interfaces: node-red or Android, this last built using [IoT MQTT Panel](https://play.google.com/store/apps/details?id=snr.lab.iotmqttpanel.prod).


<img src="https://github.com/msillano/tuyaDAEMON/blob/main/pics/node-red-oz.jpg" height=250 />  <img src="https://github.com/msillano/tuyaDAEMON/blob/main/pics/android_oz.jpg" height=250 />