# case study: **alarm siren**
![](https://github.com/msillano/tuyaDAEMON/blob/main/pics/siren01.jpg)
_My ['USB alarm siren'](https://github.com/msillano/tuyaDAEMON/blob/main/devices/Alarm_siren/device_Alarm_siren.pdf) (WiFi, USB  + BATT, USD 18) don't works with `smart_tuya_devices` (2.0.0): all answers catch using `smartlife` are undecoded strings like this:_
````
ERROR from 'USB siren': not JSON data but HEX:332e3300000000000000efbfbd00000001efbfbdefbfbd6f300861efbfbd31efbfbd20efbfbdefbfbdefbfbd7e161610180671efbfbdefbfbdefbfbdefbfbd0451efbfbd530aefbfbdefbfbdefbfbdefbfbd08efbfbd01efbfbdefbfbddf8dc7a41eefbfbd0cefbfbd7defbfbd2ac8baefbfbd6314efbfbdefbfbdefbfbd0cefbfbd135b5f6c02efbfbd28efbfbdefbfbd2c32efbfbd0463efbfbd112f366d1d  ('3.3���o0a�1� ���~q����Q�S
�������ߍǤ��}�*Ⱥ�c����[_l�(��,2�c�/6m')     
````
i.e. total useless: you can't even find the dp number! _But while I'm waiting for `tuyapi` and `smart-tuya-device `  updates (see [issue#338](https://github.com/codetheweb/tuyapi/issues/389#issuecomment-744064261)),  I need it. So I will use a 'mirror' device._

### siren capabilities 
From smartlife interface (using 'add automation: device changes: siren') i found following 'state changes' of the siren device (unknown data points): 
- `alarm`: BOOL, ON/OFF (RW)
- `duration` of the alarm: INT, [1..60]s  (RW)
- `battery` level: ENUM (USB|FULL|GOOD|MEDIUM|LOW|DOWN) (RO)
- Alarm `sound`: ENUM [1..10] (RW)

This siren can produce 10 different sounds, so it can be used also as a doorbell, phone repeater, etc. As Alarm, sound #7 (and #8) are preferred. see EN 50131-4, EN 54-3, DIN 33404-3.

The local regulation (Rome, Italy) fixes a max of 180s with a modulated sound, and the max volume to 100 dB (external) and 80 dB (internal). I  measured 70 dB.

### 'mirror' device capabilities
   _To reduce complexity I chose to implement in the 'mirror' siren device only an optimized subset of siren capabilities: my interest is only on dynamic options and security issues: function ON/OFF,  the battery status._ 
   _I can implement some 'setup' automation to force 'sound' and 'duration' parameters to the correct values.  So I can still use the same device for more functions (intrusion alarm, fire alarm, doorbell...) using a different 'setup'._
   The rule is simple: fire anyway the required 'setup' before doing the ON command.

_status update_ from device events:
````
   - alarm:ON                         trigger 1800
   - alarm:OFF                        trigger 1810
            (two triggers are required for a BOOL status)
   - battery level:LOW                trigger 1820
   - battery level:DOWN               trigger 1820  
            (The automation does a battery status polling every 24H)
   - setup:alarm                      trigger 1830
            (The echo from the automation)
   - setup:todo (reserved)            trigger 1840, 1850 	    
 ````     
_commands node-red => device_ to change status:
 ````
   - SET alarm:OFF                    trigger 2800
   - SET alarm:ON                     trigger 2810
   - SET setup:alarm                  trigger 2820
   - SET setup:todo (reserved)        trigger 2830, 2840 
````

The total count is 7 automation on  `smartlife`, all called 'sirenXXXXY' for simplicity.

### description in global.alldevices.fake 
````
      {
	 "id": "_USB_siren_mirror",
	 "name": "USB siren",
         "power": "UPS",
         "capability": ["SET"],
         "dps": [
            {
               "dp": 1800,
               "name": "alarmSwitch",
               "capability": "WO",
               "typefield": "BOOLEANONOFF"
            },
            {
               "dp": 1820,
               "name": "battery",
               "capability": "PUSH",
               "type": "string",
               "comment_01": "Values: 'OK'(default)|'LOW'"
            },
            {
               "dp": 1830,
               "name": "setup",
               "capability": "WO",
               "type": "string",
               "comment_01": "Values: 'alarm'|(more todo)"
            }
         ]
      }

````
The flow "Siren device" implements that. _You CAN put all your 'mirror' devices on **"tuyaTRIGGER"** flow, but I keep this flow separate to make it a simpler example_.


### automations required in _smartlife_

- siren1800: ` if "siren"alarm:off, "tuya_bridge"countdown:1800`
- siren1810: ` if "siren"alarm:on, "tuya_bridge"countdown:1810`
- siren1820A:` if "siren"battery:Low + timer: 3:00H every day,"tuya_bridge"countdown:1820`  
- siren1820B:` if "siren"battery:critic + timer: 3:00H every day,"tuya_bridge"countdown:1820`

- siren2800:  ` if "tuya_bridge"countdown:2800, "siren"alarm:off + "tuya_bridge"countdown:0`
- siren2810:  ` if "tuya_bridge"countdown:2810, "siren"alarm:on + "tuya_bridge"countdown:0`
- siren2820:   `if "tuya_bridge"countdown:2820, "siren"durata:20 + "siren"type:7 + "tuya_bridge"countdown:1830`

### implementation

![](https://github.com/msillano/tuyaDAEMON/blob/main/pics/tuyadaemon03.jpg)

- PUSH: The 'triggers selector' switch node selects the incoming TUYATRG1800..TUATRG1820 TRIGGERs, then each 'mirror message' node converts it into the usual `device/property/value` format for the 'siren mirror' device. Lastly **_tuyaDAEMON_** processes this message in a standard way (dB and 'global.tuyastatus' update).

- SET/GET/SCHEMA/MULTIPLE: first **_tuyaDAEMON_** updates the dB, then extracts all the messages for the 'fake' devices. The 'pick and execute' function node for the 'siren mirror' device is just a selector but with an implementation a little complicated. It must detect only the SET requests for the 'siren mirror' device (GET/SCHEMA/MULTIPLE are not required), evaluating all possible user variations: name|id, property|dp, and all value variants. Then the selected 'red trigger' node builds the 'payload' for the corresponding REDTRG2800..REDTRG2820 TRIGGER and sent it directly to Tuya_bridge.