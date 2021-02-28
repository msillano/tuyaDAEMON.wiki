# case study: **Smoke detector 'mirror' device**
![](https://github.com/msillano/tuyaDAEMON/blob/main/pics/Smoke_Detector.jpg)
_My ['Smoke detector'](https://github.com/msillano/tuyaDAEMON/blob/main/devices/Smoke_Detector/device_Smoke_Detector.pdf) (WiFi, BATT) is a WiFi device connected only in case of events: so the smoke detector cannot be caught at low level by tuyapi (see [notes](https://github.com/codetheweb/tuyapi#-notes)).
**tuyaDAEMON** can nevertheless exchange information via TRIGGER, i.e using a 'mirror' device._

### Smoke Alarm capabilities 
From the _smartlife_ interface (using menu 'add automation: device changes: smoke alarm') I found the following _state changes_ of the  smoke alarm device (unknown data points): 
- `alarm`: BOOL, ON/OFF (RO)
- `smoke` level: string, [0.0..10.0] ppm  (RO)
- `battery` level1: ENUM (GOOD|MEDIUM|LOW) (RO)
- `battery` level2: int 0..100 % (RO)
- Alarm `silence`: BOOL, ON/OFF (RW)

From the _smartlife_ interface (using menu 'add automation: tape to run: device actions: smoke alarm') I found the following _actions_ for the  'smoke alarm' device (unknown data points): 
- Alarm `silence`: BOOL, ON/OFF (RW)

### 'mirror' device capabilities
   _To reduce complexity I chose to implement in the 'mirror' device only an optimized subset of 'smoke alarm' capabilities: my interest is only on dynamic options and security issues: alarm ON/OFF,  the battery status._ 
-  _For the 'battery status' I choose for now the simplest way: the 'LOW' level._

_status update_  device => node_red events:
````
   - alarm:ON                         trigger 1800
   - alarm:OFF                        trigger 1810
            (two triggers are required for a BOOL status)
   - battery level:LOW                trigger 1820
   - battery level:OK                 trigger 1830
            (The automation does a battery status polling every 24H, 3 automations)
   - silence: ON                      trigger 1840
   - silence: OFF                     trigger 1850
  ````     
_commands node-red => device_ to change status:
 ````
   - SET silence:ON                   trigger 5800
   - SET silence:OFF                  trigger 5810
 ````

The total count is 9 automation on  `smartlife`, all called 'smokeXXXXY' for simplicity.

### description in global.alldevices.fake 
````
  {
         "name": "smoke detector",
         "id": "12345678987654321",
         "power": "BAT",
         "dps": [
            {
               "dp": 1800,
               "name": "alarm",
               "capability": "PUSH",
               "type": "string",
               "comment_01": "Values: 'ON'|'OFF'"
            },
            {
               "dp": 1820,
               "name": "battery",
               "capability": "PUSH",
               "type": "string",
               "comment_01": "Values: 'OK'|'LOW'"
            },
            {
               "dp": 1840,
               "name": "silence",
               "capability": "WO",
               "type": "string",
               "comment_01": "Values:  'ON'|'OFF'"
            }
         ]
      },

````
### automations required in _smartlife_

- smoke1800:   `if "smoke"alarm:on, "tuya_bridge"countdown:1800`
- smoke1810:   `if "smoke"alarm:off, "tuya_bridge"countdown:1810`
- smoke1820:   `if "smoke"battery:low + timer: 3:00H every day, "tuya_bridge"countdown:1820` 
- smoke1830A:  `if "smoke"battery:medium + timer: 3:00H every day, "tuya_bridge"countdown:1830` 
- smoke1830B:  `if "smoke"battery:good + timer: 3:00H every day, "tuya_bridge"countdown:1830`
- smoke1840:   `if "smoke"silence:on, "tuya_bridge"countdown:1840`
- smoke1850:   `if "smoke"silence:off, "tuya_bridge"countdown:1850`	

- smoke5800:   `if "tuya_bridge"countdown:5800, "tuya_bridge"countdown:0 + 'smoke'silence:on`
- smoke5810:   `if "tuya_bridge"countdown:5810, "tuya_bridge"countdown:0 + 'smoke'silence:off` 

### implementation
This flow in "tuyaDAEMON.mirror" implements the 'mirror' device (in `tuyaDAEMON.mirror.devices` flow): 

![](https://github.com/msillano/tuyaDAEMON/blob/main/pics/tuyadaemon03.jpg)

- PUSH: The 'triggers selector' switch node selects the incoming TUYATRG1800..TUATRG1850 TRIGGERs, then each 'mirror message' node converts it into the usual `device/property/value` format for the 'smoke mirror' device. Lastly **_tuyaDAEMON_** processes this message in a standard way (dB and 'global.tuyastatus' update).

- SET/GET/SCHEMA/MULTIPLE: first **_tuyaDAEMON_** updates the dB, then extracts all the messages for the 'fake' devices. The 'pick and execute' function node for the 'smoke mirror' device is just a selector but with an implementation a little complicated. It must detect only the SET requests for the 'smoke mirror' device (GET/SCHEMA/MULTIPLE are not required), evaluating all possible user variations: name|id, property|dp, and all value variants. Then the selected 'red trigger' node builds the 'payload' for the corresponding REDTRG5800...REDTRG5810 TRIGGER and sent it directly to the 'Tuya_bridge' device.