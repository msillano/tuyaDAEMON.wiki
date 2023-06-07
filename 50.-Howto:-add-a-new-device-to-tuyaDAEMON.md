# Howto: add a new device to tuyaDAEMON

## Step-by-step guide for real and virtual devices.

_The process of discovering the dP (data points) of a Tuya device is presented here. Although we refer to [TuyaDAEMON](https://github.com/msillano/tuyaDAEMON) and [tuyaDAEMON toolkit](https://github.com/msillano/tuyaDAEMON/wiki/tuyaDAEMON-toolkit), which simplify things a lot, the sequence of necessary steps can also be done using just `node-red` and the `tuya-smart-device` node, in a small test flow: these instructions are also useful in other contexts._

### 1. _Preconditions:_
   - Your new device MUST work in [_smartLife_](https://play.google.com/store/apps/details?id=com.tuya.smartlife) app.
   - You must know the **device ID** and the **device Key** of your new device:
        - See  ['Tuyapi'](https://github.com/codetheweb/tuyapi/blob/master/docs/SETUP.md) for a guide (see also [Issue#547](https://github.com/codetheweb/tuyapi/issues/547#issuecomment-1020675821)).
       - See also [here](https://github.com/iRayanKhan/homebridge-tuya/wiki/Get-Local-Keys-for-your-devices) for an alternative method (from [Issuye#104](https://github.com/vinodsr/node-red-contrib-tuya-smart-device/issues/104)).
       - I suggest the download of  [_tuyapi_](https://github.com/codetheweb/tuyapi) and [_tuyapi-cli_ ](https://github.com/TuyaAPI/cli) and use them in _'wizard' mode_: you will get the complete list of `IDs` and `key`s and `cid`s of all your devices. Example:
````
PS D:\USER\documenti\_PROGETTI\2022\tuya> tuya-cli wizard
? Do you want to use these saved API credentials? 123456789abcdef 123456789abcdef eu Yes
? Provide a 'virtual ID' of a device currently registered in the app: 123456789abcdef 
[
  {
    name: 'Zigbee Gateway',
    id: '123456789abcdef',
    key: '123456789abcdef',
    subDevices: [
      {
        name: '3 Gang ZigBee Remote',
        id: '123456789abcdef',
        cid: '123456789abcdef'
      },
. ...more...
      {
        name: 'Temperatura studio',
        id: '123456789abcdef',
        cid: '123456789abcdef'
      }    ]
  },
  {
    name: 'Smart IR 2',
    id: '56685573d8bfc0508488',
    key: '95e44e12dec93db9',
    subDevices: [
      {
        name: 'Screen pc',
        id: 'bf8b4b343edcf68869otv0',
        cid: 'b77a9d87fd94a8b3'
      }
    ]
  },
... more ...
  {
    name: 'Switch Watering main',
    id: '123456789abcdef',
    key: '123456789abcdef'
  }
]
````
- devices in **tuyaDAEMON**:
    - Your device must be a device with the MQTT always ON (['real' devices](https://github.com/msillano/tuyaDAEMON/wiki/tuyaDAEMOM-global.alldevices#tuyadaemon-devices), usually WiFi devices with USB power).
    - Or your device uses a gateway: e.g. a battery-powered ZigBee sensor: The device becomes a 'subdevice' (or [_'virtual' device_](https://github.com/msillano/tuyaDAEMON/wiki/tuyaDAEMOM-global.alldevices#tuyadaemon-devices)) of the gateway.
    - If not, you can't connect the device LOW-LEVEL. 
        - With TuyaDAEMON you can use it, you must create a [_'mirror' device_](https://github.com/msillano/tuyaDAEMON/wiki/tuyaDAEMOM-global.alldevices#tuyadaemon-devices) using [TRIGGERS](https://github.com/msillano/tuyaDAEMON/wiki/tuyaTRIGGER). 
        - See as a guide the ['smoke detector' device](https://github.com/msillano/tuyaDAEMON/wiki/mirror-device-'Smoke_Detector':-case-study).
  - _note: the use of ZigBee devices (and gateways) has several advantages:_
    - _Transforms 'mirror' devices to 'virtual' devices, because the gateway is always active._
    - _Reduces the WiFi requirements: many WiFi APs are limited to 20-30 devices, and this number is reached quickly (ZigBee gateway limits: 30..100)._
    - Extends the WiFi coverage, because any ZigBee device acts as a repeater for nearby devices (see [ZigBee and Wi-Fi Coexistence](https://support.metageek.com/hc/en-us/articles/203845040-ZigBee-and-WiFi-Coexistence)).
 - On **node-red**, install the last version of [_'node-red-contrib-tuya-smart-device'_](https://github.com/vinodsr/node-red-contrib-tuya-smart-device) module, the simple way is using `'Menage palette'` on main **node-red** menu. 
    - I recommend using a slightly modified version of `node-red-contrib-tuya-smart-device`: for ver. 4.1.1 see [ISSUE#83](https://github.com/vinodsr/node-red-contrib-tuya-smart-device/issues/83), for ver. 5.0.1 see [ISSUE#113](https://github.com/vinodsr/node-red-contrib-tuya-smart-device/issues/113). Replace only the file `<nodered>\node_modules\node-red-contrib-tuya-smart-device\src\tuya-smart-device.js`.

### 2.  tuyaDAEMON.CORE flow modifications 

![](https://github.com/msillano/tuyaDAEMON/blob/main/pics/add-device.png)
   - _A new node is added using the **BASIC** wiring. You can fine-tune the device behavior later with the use of subflows like: `explode`, `RT/AVG filter`, `REFRESH`, and `dynamic retry`_.

 - Add (or copy) a new `tuya-smart-device` node.
    - Set new node _properties_:  
       - set `device id`, `device key`, and `device name` (the name can be any, it is not used by tuyaDEAMON).
       - set 'interval for retry' and 'interval to find' to a big enough unique prime number, this solution reduces the load for devices that are temporarily not connected 
 - Select or duplicate the node `'static retry'` (`static retry` is a subflow, you can find it in _palette:subflows_):
      - Config the `'static retry'` property: _'deviceId'_ using the new device `'id'`.
 - Edit the properties of the existing _switch node_ `'*device selector'`: 
     - Add a new rule:  `msg.toDev == <device_id>` for the new output.<be>
     -  _note: the `<device_id>|<device_cid>` is used as the **primary key** to access the devices. For this reason, it is used in several nodes, where possible in fields of type 'credentials', unfortunately not in the `'*device selector'` node_
 - Connect the `'*device selector'`, `tuya-smart-device`, and `'static retry'` nodes as shown in the figure (**BASIC** case).
 - Later, add the new `tuya-smart-device` node from the list in the `'catch device and LAN errors'` node, so all useless and not caught messages from devices  (see [tuyaDAEMON CORE](https://github.com/msillano/tuyaDAEMON/tree/main/tuyaDAEMON#implementation)) will not go to debug pad.
 -  _To tests if your device accepts the 'REFRESH' operation  ([see 14](https://github.com/msillano/tuyaDAEMON/wiki/Howto:-add-a-new-device-to-tuyaDAEMON#14-some-devices-accept-also-a-refresh-command)), you must add a 'REFRESH'  node, see [REFRESH operation](https://github.com/msillano/tuyaDAEMON/wiki/ver.-2.0--milestones#refresh-operation)_.
     - Config the `'REFRESH` property: _'deviceID'_ using the new device `'id'`.
  
  _note: All `tuyaDAEMON` nodes having an asterisk on the name (e.g. '*real device selector') CAN/MUST be modified by the user in configuration, to add devices or for fine-tune **tuyaDEAMON**._

_note: a device has multiple names, used in different contexts (by default they can also be the same):_
 1. The _SmartLife_ name, is used in the APP, and returned by `tuya_cli wizard`. Not used in TuyaDEAMON.
 2. The _node-red node_ name, is used only by node-red to identify the `node-red-contrib-tuya-smart-device` node.
 3. The _**TuyaDAEMON**_ user-defined name, in `global.alldevices`. Rules:
    - used in external outputs: global.tuyastatus, debug pad, etc..
    - used in commands, shares, etc, in place of the `ID` (the "ID" is not portable, the "name" is portable only if predefined).
    - can almost always be changed by the user at any time (any language accepted).
    - if a name cannot be changed (predefined or for whatever reason) that name starts with an underscore (e.g. "_system")
    - for MQTT compatibility, avoid the chars '%', '$', '+', '#' in names.

### 3. Connecting the device

 - If you are lucky and your device is on the list of [known devices](https://github.com/msillano/tuyaDAEMON/tree/main/devices), nothing to do: jump to [step 20](https://github.com/msillano/tuyaDAEMON/wiki/Howto:-add-a-new-device-to-tuyaDAEMON#20-you-are-lucky-your-device-is-known-all-you-must-do-is-very-simple).

 - Else you must start a long discovering process of the new device (see [tuya devices capabilities as currently known](https://github.com/msillano/tuyaDAEMON/tree/main/tuyaDAEMON#tuya-devices-capabilities-as-currently-known) for all options).
You will use the **tuyaDAEMON** messages, and  [_smartLife_](https://play.google.com/store/apps/details?id=com.tuya.smartlife) app, and, optionally, [tuyadaemon-toolkit](https://github.com/msillano/tuyaDAEMON/wiki/tuyaDAEMON-toolkit) to get all useful _data point_ of your new device:
    - **tuyaDAEMON** is running, all '_info_' and '_trace_ debug' nodes are enabled. 
    - Your new device looks 'connected' on the CORE flow.
    - Clear the debug pad.
 - Using _smartlife_ send a simple command to the new device.
 - In the debug pad you must see:
````
    26/12/2020, 20:09:39node: updates global.tuyastatus, formats SQL'`
      function : (warn)`
        "ADD to alldevices the real deviceid: 12345678987654321abc"`
    or: 
        "ADD to alldevices the virtual device cid: 1234567321abc [gateway:12345678987654321abc]  `
````

### 4.  Good, now you must add your device to [`global.alldevices`](https://github.com/msillano/tuyaDAEMON/wiki/tuyaDAEMOM-global.alldevices) to advance further:

   - Edit the node _'Config'_ and open `alldevices`.
   - Don't delete the actual data.
   - For real devices, you must add your device in the 'real' branch.
   - For virtual devices (i.e. using a gateway: the 'gateway' itself must be present in the real section), you must add them in the 'virtual' branch.
       -    `'Id'` is the _device id_ you get doing "`tuya-cli wizard`".
       -    `'name'` is your name to identify the device in TuyaDAEMON (note: the `tuya-cli wizard` returns the name from the SmartLife APP, not used).                    
       -    `'cid'` is the _id_ used by the gateway. (only for 'virtual devices) 
       -    `'gateway'` is the id of the associate _gateway real device_. (only for virtual devices)
 
 ````
Example for 'real' device in the 'real' branch:
    {
        "id": "12345678987654321abc",
        "name": "<new-device-name>"
    },

Example for a 'virtual' device in the 'virtual' branch:
    {
        "id": "12345678987654321abc",
        "name": "<new-device-name>",
        "cid": "bcdef9876543",
        "gateway": "987654321012346789ab"
    },
````
  
 
### 5. That is minimal, but enough for now. 
  
  - Writing 'alldevices' you must make attention to commas, and use [format ISON] to check your data. Save and Deploy._ 
  - Resend a command using _smartlife_, in the debug pad you will see:
````
 "In alldevices missed the '<new-device-name>':dps[<dp-x>] definition."`
```` 

### 6. Now you know a  `dp` (<dp-x> = 1, or 2, or 101... ), associated with the command sent via _smartlife_.
  - You can edit again the node 'Config' and open `alldevices`: edit the list, you must add the new 'dp-x' data point (`dp`).
  - For 'new-x-value-name' it is better to use the same name used in _smartlife_, if it exists. Use `'unknownXX'` for data-point in the study phase. 
  - Save, deploy.
 
  ````
Example for 'real' device with two data points:
    { 
        "id": "12345678987654321abc",
        "name": "<new-device-name>"
        "dps": [
            {`
                "dp": "<dp-x>",
                "name": "<new-x-value-name>"
            },
            {`
                "dp": "<dp-y>",
                "name": "<new-y-value-name>"
            }
        ]
    },
  ````
### 7. Resend the same command using _smartlife_
  - in the debug pad you can see the standard info from **tuyaDAEMON**:

  _note: in the case of complex objects, you can expand the result._

 ````  
    27/12/2020, 13:02:09 node: info  
       ["RX: 'power strip'/'Switch1' ", "OFF"]
 ````

### 8. A first data point is found and added!
   - Well: now you must repeat steps 5, 6, and 7 for all commands and config options you fund in _smartlife_.
   - Because the device works, it is not necessary to update any time `alldevices`, you can only write them with the dp_nomes on a piece of paper (see next step 9). 
   - _"There is no way to autodetect dpId's and their functions"_ (says [Tasmota](https://tasmota.github.io/docs/TuyaMCU/#dpid-function-tables) about TuyaMCU).
   - You must keep calm: I found a _TRV_Thermostatic_radiator_valve_ with 28 data points!
   - You can also keep running **tuyaDAEMON** 24h, then you can explore the DB for all the records with 'undefined' or 'unknown' 'dp': you can find the new push-only data points.
   - The value you get can be more complicated than '7' or 'colour': maybe it is _coded_. Don't care about it for now.

-----------------------------
## 9. Now you have a collection of 'dp' and 'dp_nomes' for your device. 
_Time to go further on exploration, with some helps to better profile data points capabilities. Any [Tuya device](https://github.com/msillano/tuyaDAEMON/tree/main/tuyaDAEMON#tuya-devices-capabilities-as-currently-known) is different, they are built by different constructors, so you must expect any strange behavior.  The unique way is the test and reverse-engineering (see also [devices capabilities](https://github.com/msillano/tuyaDAEMON/tree/main/tuyaDAEMON#tuya-devices-capabilities-as-currently-known)):_

 You can do this by hand, but I make [**tuyaDAEMON toolkit**](https://github.com/msillano/tuyaDAEMON/wiki/tuyaDAEMON-toolkit) as a helper for this phase of function discovery and reverse engineering. You can use it.
  - Using the **toolkit**, do STEP 1 and create the records for the new device and all found `dp`, using all info collected just now. 
  - Create your first 'alldevices' JSON fragment for your device (STEP 3): it must be minimal, with all 'dp' but without any 'capability': for tests, we will use the defaults ('ALL' for device and 'RW' for all 'dp').
  - Use this JSON fragment to update your 'alldevices' on tuyaDAEMON: so you can test the device without warning messages.
  - Explore the data point capabilities with STEP 2. Looking also to tuyaDEAMON debug pad. You can get many different answers (see also [Tuya device capabilities](https://github.com/msillano/tuyaDAEMON/tree/main/tuyaDAEMON#tuya-devices-capabilities-as-currently-known):

     - [test GET/SET] good answer: _boolean, or plain number or string_
         - simplest case: `true`|`false` or a number '7' or a string 'colour'. ok.
     - [test GET/SET] good answer:  _code64 string_ (this is the more common, but you can found also different codes)
         - A string like 'BAAAAKABpADIA94A0gTsAKU=' maybe is coded. Some tests are required to re-engineering the codification used.
         - Copy the string and use the small flow 'TEST UNKNOW RESPONSES' (in `'extra.test'` flow): you can test if data are binary and coded using _'code64'_. 
         - Every coding type is defined by a 'typefield' and by two functions: encode() and decode().
         - Since 2.2.0, the decode() and decode() functions are in the CORE '*ENCODE/DECODE user library' node.
         - You can write your own `decode()` and `encode()` functions for a new `typefield`, and place it on the library.
         - Add the new `typefield` also in the DB 'lookupdecode' table (see [tuyaDAEMON.toolkit](https://github.com/msillano/tuyaDAEMON/wiki/tuyaDAEMON-toolkit)).

```` 
Example of binary data coded 'code64': (typefield: 'STRUCTARGETTEMP') 
from 'temperature day planning', used by 'TRV_Thermostatic_radiator_valve' device:

    data: BAAAAKABpADIA94A0gTsAKU=   [base64(Uint8Array[17])]
    
    decoded, JSON: 
            {
               "count":4,
               "changes":[
                    {"time":"00:00","temp":16},
                    {"time":"07:00","temp":20},
                    {"time":"16:30","temp":21},
                    {"time":"21:00","temp":16.5}
                ]
            }
````

### 10. [test GET/SET] Bad response 1: 'data hex' 
  - That minds an internal problem: _tuyapi_ library as failed the data decoding to a JSON standard structure. 
  - In all cases that have happened to me, the cause was an incorrect key. This happens also when you disconnect and reconnect a [device in the SmartLife app](https://github.com/codetheweb/tuyapi#-notes). Redo  "`tuya-cli wizard`" and update the key in the `tuya-smart-device` node. Example: see [ISSUE#407](https://github.com/codetheweb/tuyapi/issues/407#issue-787530319).
     
```` 
 Example:
    function : (warn)`
        "ERROR from <new device name>: data hex:332e330019001efbfb...  (3.3��...)"
````      
### 11. [test GET/SET] Bad response 2:  'json obj data unvalid'...
  - You must eval the message as _'command not implemented'_ by the device (see [issue338](https://github.com/codetheweb/tuyapi/issues/338#issuecomment-702932783)).  
  - Usually, it is about 'GET' and 'SCHEMA' commands, and a **tuyaDEAMON** user doesn't need really them: the `global.tuyastatus` structure stores all the last information from devices.
  - If this response is caused by a 'GET', try a 'SET' with 'NULL' data. Sometimes it works. If it is ok, you can use 'WW' or 'GW' as the capability for this 'dp': _tuyaDEAMOM_ will replace all 'GET' with 'SET:null' (see [alldevices, note#13](https://github.com/msillano/tuyaDAEMON/wiki/tuyaDAEMOM-global.alldevices#devices-definition-json-globalalldevices)).

### 12. [test GET/SET] Bad response 3: Null response, or error timeout from the device or the gateway (see [Tuya device capabilities](https://github.com/msillano/tuyaDAEMON/tree/main/tuyaDAEMON#tuya-devices-capabilities-as-currently-known)):
 - Also consider this as _'command not implemented'_, See 11.
 - Using TuyaDAEMON, CORE is responsible for msg correctness, but doing tests with ad-hoc node-red flows, check the `msg` JSON format several times, and check that the `dps` is always a string, while the `set` value can be boolean, number, string (same as the type returned by GET) or `null`. The complete syntax is in `CORE.'Low level IN'` and `CORE.'to logging'` nodes; simple cases:
````
      {                                 //  msg for a GET
       "payload": {                    
           "devId": "60a453fffe******", //cid, only for subdevices of a gateway (string)
           "operation":"GET",
           "dps":"103"                  // DP or pseudoDP (string)
           } }

       {                                //  msg for a SET
        "payload": {
           "devId": "60a453fffe*****",  // cid, only for subdevices of a gateway (string)
           "dps":"103",                 // DP or pseudoDP (string)
           "set":220                    // null, BOOLEAN, INT/ENUM, STRING
           } }
````
Example using TuyaDAEMON:
````
13/2/2021, 12:26:09node: 5a17a058.f17be
msg : string[72]
"Timeout waiting for status response from device id: 554301602cf4********"
````

### 13. [test SCHEMA/MULTIPLE] good answer:
   - green button (see also at the debug pad). This is for completeness, you don't really need it using **_tuyaDAEMON_**.
   - take care of SET MULTIPLE values: they must be coded if required.

### 14. Some devices accept also a **REFRESH** command.
 - Send it and see at the debug pad: the good response is a new data message for every|some `REFRESH`. You can try also (but using ad hoc nodes and 'low_level_IN' input node) the messages: `{operation: REFRESH, dps:20}` or  `{operation: REFRESH, schema: true}`, see [ISSUE#407](https://github.com/vinodsr/node-red-contrib-tuya-smart-device/issues/57#issue-863780858) and [ISSUE#469](https://github.com/codetheweb/tuyapi/issues/469#issue-891834622)

----------------------------------

### 15.  complete other fields for a device (see [global.alldevices info](https://github.com/msillano/tuyaDAEMON/wiki/tuyaDAEMOM-global.alldevices)):
    
  - On a **device** definition, to filter only the allowed requests, is used the _"capabilities"_ value (see [alldevices, note#7](https://github.com/msillano/tuyaDAEMON/wiki/tuyaDAEMOM-global.alldevices#devices-definition-json-globalalldevices)):
         - Array [ one or more of `('SET','GET','SCHEMA','MULTIPLE')|'NONE'|'ALL', (REFRESH)`] (default `ALL`)
 - You can classify the _real devices_ using the type of power supply (see [alldevices, note#7](https://github.com/msillano/tuyaDAEMON/wiki/tuyaDAEMOM-global.alldevices#devices-definition-json-globalalldevices)):
         - values: `'AC'|'BAT'|'UPS'` (default 'BAT') (see [alldevices, note#11](https://github.com/msillano/tuyaDAEMON/wiki/tuyaDAEMOM-global.alldevices#devices-definition-json-globalalldevices)):
         - note: if missed 'power' the device is skipped by '_system' tests.
 - URLs will be encoded: in case of multiple URLs use as separators only commas ',' and no spaces.
 - Do not use the '"' (double quotation mark) char in any tuyadaemon-toolkit field. In some fields, unallowed chars are replaced automatically.

    
### 16. complete other fields for data points (see [global.alldevices info](https://github.com/msillano/tuyaDAEMON/wiki/tuyaDAEMOM-global.alldevices)):_
   - On the single **dp**, you define a _"capability"_ that filters the user access  (see [alldevices, note#13](https://github.com/msillano/tuyaDAEMON/wiki/tuyaDAEMOM-global.alldevices#devices-definition-json-globalalldevices)):
       - values: `'RO' |'WO' | 'GW' |'RW' |'WW' |'PUSH'|'TRG'|'SKIP'` (default `RW`)
           - note `WW`: the 'GET' is replaced by 'SET:null'. SET allowed (same as 'RW').
           - note `GW`: the 'GET' is replaced by 'SET:null'. Other SET not allowed (same as 'RO').
           - note `PUSH`: the value is sent autonomously by the device, the user can't do 'GET'/'SET'
           - note `TRG:` the value is reserved to TRIGGER, the user can't do 'GET'/'SET'
           - note `SKIP:` do not send to the device.
 ---------------------
### 17. You finish when all 'dp' are tested and doing a [auto ALL TESTS] you get all green buttons.
  - Maybe you like now to set some fields to a different 'production' value (e.g. 'WW' in place of 'RW').
     - Create your final 'global.alldevices'  JSON fragment (STEP 3) and copy-paste it to do the final update of **tuyaDAEMON**.
     - Do 'SAVE' in **tuyaDAEMON** to get a backup copy of your complete 'global.alldevices' structure.

### 18. custom device
 - Do the same for your custom devices (see as an example [_system](https://github.com/msillano/tuyaDAEMON/blob/main/devices/_system/device__system.pdf))
 - I use tuyaDAEMON.toolkit also in the design phase of a custom device: the documentation is a good trace in implementation.

### 19. Share your results, on [**tuyaDAEMON toolkit**](https://github.com/msillano/tuyaDAEMON/wiki/tuyaDAEMON-toolkit):
 - Do STEP 3, to create the &lt;new-device-name>.json file
 - Do STEP 4, then load the  &lt;new-device-name>.odt file in OpenOffice4, and export it as &lt;new-device-name>.pdf file.
 - Do STEP 5, then send the zipped file. I will add it asap.

   Enjoy your device in **tuyaDAEMON**.
 
----------------------   
### 20. You are lucky, your device is known, and all you must do is very simple:
  - Download the &lt;your-device>.zip file
  - Unzip it and use the ready &lt;your-device>.json file to update your 'global.alldevices' in **tuyaDAEMON**.
  - If you like, use the &lt;your-device>.sql file to update the dB and to use [tuyaDAEMON toolkit](https://github.com/msillano/tuyaDAEMON/wiki/tuyaDAEMON-toolkit) on your new device.
 
 
