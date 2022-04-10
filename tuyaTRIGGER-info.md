
The TRIGGERs do not connect to individual devices, but create a direct and bidirectional connection with Tuya-cloud events and 'automation', allowing complete control of both the _smartlife logic_ and the devices not _handled by the LOW-LEVEL MQTT_ channel. This [technique](https://github.com/msillano/tuyaDAEMON/tree/main/tuyaTRIGGER) produces a fast and reliable HI-LEVEL communication channel, stable over time because it is not very affected by the evolution of Tuya ecosystem. 

[TuyaSmart App and SmartLife App limits (2021-01-07)](https://support.tuya.com/en/help/_detail/K9q79msw3accz)

````
  Item                             Description                                                               Limit
Device Schedule quantity         The maximum number of timers that can be added to a single device         30
Number of household devices      Maximum number of devices that can be added in a single home              120
Number of scenes                 The maximum number of Tap-to-Run that a single home can create            100
Number of automations            Maximum number of Automations that can be created in a single home        100
Number of scene actions          The maximum number of tasks that can be added in a Tap-to-Run             150
Number of automation actions     The maximum number of tasks that can be added in an Automation            150
Number of automation conditions  The maximum number of conditions that can be added in an Automation       10
Number of multi-terminal logins  The maximum number of mobile devices that 
                                                can simultaneously log in to an account                    200
Number of homes                  The maximum number of Homes that can be created by a single App account   20
Number of home members           The maximum number of home members that can be added in a single home     20
Number of rooms                  The maximum number of rooms that a single home can create                 20
Number of room equipment         The maximum number of devices that can be added in a single room          50
Number of equipment groups       The maximum number of devices that can be added in a single device group  100
Number of home equipment groups  The maximum number of device groups that a single home can create         20
Number of users                  The maximum number of each device group that
     shared by device group                     can be shared with other users                             20
Number of users sharing devices  The maximum number of each device that can be shared with other users     20
Number of homes invited          The maximum number of each App account that can be invited by other homes 20
 ````
 more
- [Number of Zigbee devices](https://support.tuya.com/en/help/_detail/K8xu0c86wlte1) : gateway theoretical limit is 128 wired and 50 WiFi.

The total number of automations is limited (100 + 100) but this limit is on a "home" basis. If we use the classification "home" as "scope" (such as 'safety', 'irrigation', 'climate' ...) this limit can be easily overcome and the interrelationships between 'homes' can be entrusted by tuyaDAEMON.

###  tuyaDAEMON:_trgPing
The `tuya_bridge` fake device handles the `_trgPing` property: that is, a measure of the time taken by a complete _TRIGGER round trip_, to verify the real performance of TRIGGER:
  1) A `TRIGGER1050` command is executed by **tuyaDEAMON** and an MQTT message is sent to the _device_: _SET `tuya_bridge":countdown to 1050`_
  2) The _device_ receives the MQTT message, sets its counter to 1050, then broadcasts an MQTT message: _`tuya_bridge:countdown` changed to 1050_
  3) (_**tuyaDEAMON** receives and processes the message_)
  4) Also _tuya-cloud_ receives this MQTT message, looks for automation, and executes: _`if "tuya_bridge"countdown:1050, "tuya_bridge"countdown:0`_
  5) _Tuya-cloud_ sends an MQTT command to the _device_:  _SET `tuya_bridge":countdown to 0`_
  6) The _device_ receives the MQTT message, sets its counter to 0, then broadcasts an MQTT message: _`tuya_bridge:countdown` changed to 0_
  7) This MQTT message is captured by **tuyaDEAMON** and decoded.

So tstPing is the sum of <_tuyaDAEMON_ send MQTT> + <_device_ RX + broadcast update> + <_tyua-cloud_ RX + find automation + send MQTT> + <_device_ RX + broadcast update> + <_tuyaDAEMON_ RX MQTT> + <_network_ delays for 4 MQTT links>

Using my actual PC, 1G FTTH router, and a switch [MOES QS-WIFI-S03](https://github.com/msillano/tuyaDAEMON/blob/main/devices/switch-1CH/device_switch-1CH.pdf) as tuya_bridge, I get (2022, Rome/it, in ms):
````
_trgPing: object
     count: 5
       avg: 114
       max: 123
       min: 112
````
Compare these values with the tuya [response time](https://github.com/msillano/tuyaDAEMON/wiki/why-tuyaDAEMON-%3F#4-why-tuya) and with the PING data from  the `smartlife-configuration-network test`.


###  tuyaDAEMON:_testPing24H

On ANDROID, using `_testPing24H` (does `_tstPing` every 20 min),  I get the following results:

![](https://github.com/msillano/tuyaDAEMON/blob/main/pics/Immagine%202022-04-07%20184055.png?raw=true)

This show the PING time variations in 24H:<br>
_The minimum values are in the range [100-250] ms, often even less than 100. The average values rise in the time interval [01: 00-14: 00] (local, UTC + 2): further investigation could pinpoint the cause. Some sporadic maximum values can be very high, up to 1450 ms. The [slow Android O.S.](https://github.com/msillano/tuyaDAEMON/wiki/custom-device-_system#benchmark) does not seem to significantly affect the measurements._

### Old triggers map  
This is only an example. New actual map is in 'triggerMAP' node in **core-trigger** flow (since 2.2.0):

1) _TUYATRGs (1000-1990) are used to handle 'mirror' devices._

   - the device changes status
   - an automation is fired by this event and it sends a TUYATRG to _node-red_.
   - on receiving the TUYATRG, _node-red_ remaps the trigger as a usual device message, to log them,  using a fake dps         (convention: same as the trigger value). The mirror device and dps must be defined in `global.alldevice.fake` branch.
   - _node-red_ sends an ACK (reset the 'counter' to 0)
   
    example in tuyaTRIGGER: 

    the WiFi '_Motion Detector_' device is battery powered. But a trigger is send at any status change by _tuya-cloud_ to _tuyaDAEMON_:

    - **TUYATRG1010**: is mapped as `Motion Detector [123410408caab8e79837]:alarm[dps:1010]:OFF`

      In Tuya Automation we need: _`If sensore di movimento:normale, tuya-bridge:countdown:1010`_ 

    - **TUYATRG1020**: is mapped as `Motion Detector [123410408caab8e79837]:alarm[dps:1010]:ON`

      In Tuya Automation we need: _`If "sensore di movimento:Allarme", tuya-bridge:countdown:1020`_ 


2) _TUYATRGs (1000-1990) are also used fired by_ smartlife _to signal some user/device/weather/geolocation action_ 

    example in tuyaTRIGGER:

   - **TUYATRG1030**: free
   - **TUYATRG1040**: free

3) _REDTRG (2000-2990) can be fired by_ node-red, _to activate_ smartlife _automations:_  

    example in tuyaTRIGGER:
   - **REDTRG2010**: free
   - **REDTRG2020**: free

4) _more TRIGGERs, with conditions defined by the user, can fire node-red flows asynchronously, without `global.alldevices` polling, or implement conditions not allowed by_ smartlife _automatitions._

   example in tuyaTRIGGER:
   - **EVNTRIGGER00A**: fired if temperature > 20 °C  (from a virtual device)
   - **EVNTRIGGER00B**: fired on PIR alarm (from a mirror device)

### Applications

- See [tuyaTRIGGER for tuyaDAEMON](https://github.com/msillano/tuyaDAEMON/tree/main/tuyaTRIGGER)
- See [tuyaTRIGGER for node-red users](https://github.com/msillano/tuyaDAEMON/tree/main/extra/tuyaTRIGGER%20for%20node-red%20users#tuyatrigger-for-node-red-app)
 - See [mirror device 'Smoke_Detector': case study](https://github.com/msillano/tuyaDAEMON/wiki/mirror-device-'Smoke_Detector':-case-study)
