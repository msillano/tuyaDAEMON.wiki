# Welcome to the tuyaDAEMON wiki!

_"TuyaDAEMON's goal is not to control some Tuya devices but to integrate the entire Tuya ecosystem in node-red, creating a new level of abstraction that includes both Tuya-cloud and all possible extensions: custom devices and logic of extended automation."_

![](https://github.com/msillano/tuyaDAEMON/blob/main/pics/tuyadaemon09.jpg)

**tuyaDAEMON is a complete framework for advanced IOT projects.**

_TuyaDAEMON is very experimental, the CORE_devices flow MUST be modified for every new device. Any effort is made to make it modular, small, fast, easy to modify, and fully documented._ 

Some **_tuyaDAEMON_** presentation pages: 
- [Why tuyaDEAMON ?](https://github.com/msillano/tuyaDAEMON/wiki/10.-why-tuyaDAEMON-%3F), introduces to motivations of the tuyaDEAMON project. Anche in italiano: [perché-tuyaDEAMON](https://github.com/msillano/tuyaDAEMON/blob/main/perch%C3%A9-tuyaDEAMON.pdf).
- [TuyaDAEMON project](https://github.com/msillano/tuyaDAEMON),  the project overview.
- [tuyaDAEMON as event processor](https://github.com/msillano/tuyaDAEMON/wiki/30.-tuyaDAEMON-as-event-processor) some more formal definitions for tuyaDAEMON ver. 2.0

In deep the **_tuyaDAEMON CORE_**: 
- [TuyaDAEMON core](https://github.com/msillano/tuyaDAEMON/tree/main/tuyaDAEMON) details on the CORE implementation.
- [tuyaDAEMOM `global.alldevices`](https://github.com/msillano/tuyaDAEMON/wiki/40.-tuyaDAEMOM-global.alldevices) definitions for the main user-maintained tuyaDAEMON data structure.
- [DAEMON-REST](https://github.com/msillano/tuyaDAEMON/wiki/70.-tuyaDAEMON-REST), details on two REST interfaces.
- [DAEMON-MQTT](https://github.com/msillano/tuyaDAEMON/blob/1896ec5a969e51af062c8b91253b779dcbecf3c2/README.md#mqtt-interface), details about the MQTT interface. 
- [Object Oriented devices and distributed tuyaDAEMON](https://github.com/msillano/tuyaDAEMON/wiki/20.-ver.-2.0--milestones): introduces to ver. 2.0 new features.
- [Tuya Cloud API](https://github.com/msillano/tuyaDAEMON/tree/main/Tuya_cloud_API) optional full access via REST, implemented in the core_OPENAPI device. 

The **_TRIGGER_** technique:
- [tuyaTRIGGER](https://github.com/msillano/tuyaDAEMON/tree/main/tuyaTRIGGER) implementation of the TRIGGER technique.
- [tuyaTRIGGER info](https://github.com/msillano/tuyaDAEMON/wiki/60.-tuyaTRIGGER-info) notes on TRIGGERs performances and limits.
- [remote and voice control](https://flows.nodered.org/flow/1d03176c75458f2665c780cb56265bf3) for node-red users: a `tuyaTRIGGER` downsizing.

### new devices

How to **_add a new smart device_** to tuyaDAEMON?
- Step-by-step guide '[add a new device](https://github.com/msillano/tuyaDAEMON/wiki/50.-Howto:-add-a-new-device-to-tuyaDAEMON)'. Update using [core_OPENAPI](https://github.com/msillano/tuyaDAEMON/wiki/55.-Howto:--add-a-new-device-since-v.-2.2.4).
- [tuyaDAEMON toolkit](https://github.com/msillano/tuyaDAEMON/wiki/90.-tuyaDAEMON-toolkit) uses a MySQL database to store all information about the devices and creates some useful artifacts.
- [tuyaDAEMON things](https://github.com/msillano/tuyaDAEMON/tree/main/tuyaDEAMON.things): An application for managing all things to/from `global.alldevices` structures of one or more tuyaDAEMON servers (extends toolkit).

How to  **_design a custom device_**? some case studies can help you:
- [SW only device: _system](https://github.com/msillano/tuyaDAEMON/wiki/custom-device-_system) An example of 'SW only' device. You can think of 'SW only' devices as libraries of features.
- [case study: smoke alarm](https://github.com/msillano/tuyaDAEMON/wiki/55.-Howto:--add-a-new-device-since-v.-2.2.4) An example of _'mirror' device_, using `core_OPENAPI` and `core_TRIGGER`. This _case study_ can be used as a model for custom 'mirror' devices.
- [case study: PM detector](https://github.com/msillano/tuyaDAEMON/wiki/custom-device-'PM-detector':-case-study) An example of _'custom' device_, not Tuya compatible, using **USB-serial**, handled by an ad hoc flow.
- [case study: MQTT Ozone PDMtimer](https://github.com/msillano/tuyaDAEMON/wiki/custom-device--MQTT-'Ozone_PDMtimer'-case-study) The interface with an **MQTT** DIY _specialized timer_ is simple and implemented as a direct replacement for the `tuya-smart-device` node.

- [Application note 5: Watchdog for IOT](https://github.com/msillano/tuyaDEAMON-applications/wiki/note-5:-Watchdog-for-IOT) This custom device uses an ESP-01 and MQTT or HTTP protocols for data exchange.

- [case study: 433 MHz gateway - weather station](https://github.com/msillano/tuyaDAEMON/wiki/custom-device:-433-MHz-weather-station) This module is a general-purpose **RF gateway** for sensors, which includes (for now) two devices: [Auriol_IAN_114435](https://github.com/msillano/tuyaDAEMON/blob/main/devices/433%20gateway/device_Auriol_IAN_114435.pdf) for the meteo data and [extra_temperature]() for other temperature probes. Easy customizable, can be used to connect any RF sensor.
- [case study: watering system](https://github.com/msillano/tuyaDAEMON/wiki/derived-device-'watering_sys':-case-study) An example of specialized _'derived' device_ with UI, developed using the [**Object-Oriented** perspective](https://github.com/msillano/tuyaDAEMON/wiki/20.-ver.-2.0--milestones#oo-devices) from some 'base' Tuya devices.

An open collection of **_known devices info_**: 
- [Devices availables](https://github.com/msillano/tuyaDAEMON/tree/main/devices) see also the wiki lateral menu.

### more

Notes on **tuyaDAEMON installation and use**:
 - [Standard installation](https://github.com/msillano/tuyaDAEMON/tree/main/tuyaDAEMON#first-time-installation-core).
 - [Deployement on an Android server](https://github.com/msillano/tuyaDAEMON/wiki/80.-deployment:-android-server): an economical 24/7 solution.

 - **[tuyaDEAMON-applications](https://github.com/msillano/tuyaDEAMON-applications)** presents some applications built with tuyaDEAMON and a collection of  **programmers's notes** about solutions of  common IOT challenges. 

_All contributions and criticisms are welcome._ Thanks.