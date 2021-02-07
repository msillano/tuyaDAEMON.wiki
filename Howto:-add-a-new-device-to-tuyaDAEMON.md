# Howto: add a new device to tuyaDAEMON

### _ Step-by-step guide._

1. _Preconditions:_
   - Your new device MUST work in [_smartLife_](https://play.google.com/store/apps/details?id=com.tuya.smartlife) app.
   - You must know the **device ID** and the **device Key** of your new device:
        - See  ['Tuyapi'](https://github.com/codetheweb/tuyapi/blob/master/docs/SETUP.md) for a guide.
        - I suggest the download of  [_tuyapi_](https://github.com/codetheweb/tuyapi) and [_tuyapi-cli_ ](https://github.com/TuyaAPI/cli) and use them in _'wizard' mode_: you will get the complete list of `IDs` and `keys` of all your devices (but not the `cid`, see later).
    - On **node-red**, install last version of _'node-red-contrib-tuya-smart-device'_ module, the simple way is using `'Menage palette'` on main **node-red** menu.

2.  _tuyaDAEMON flow modifications_ 
    - Add (or copy) a new `tuya-smart-device` node.
        - Set new node _properties_:  `device id`, `device key` and `device name` (the name can be any, it is not used by tuyaDEAMON).
    - Edit the properties of the existing _switch node_ `'*real device selector'`: 
        - Add a new rule:  `msg.to == device id` for a new output.
        - Link the new output of the `switch node` to the input node of the new `tuya-smart-device` 
    - Select and duplicate the couple of nodes: `'spy status'` and `'connect'` (`connect` is a subflow, you can also find it in _palette:subflows_):
       - Config the `'spy status'` property:: _'Report status from'_ choosing on the list only the new `tuya-smart-device` node.
       - Config the `'connect'` property: _'deviceId'_ using the new device `'id'`.
       - Connect the output of the `'connect'` node with the input of _'filter and upadate'_ function node.
 
    _note: All the nodes having an asterisk on the name (e.g. *real device selector) CAN/MUST be modified by the user to add devices or for fine-tune **tuyaDEAMON**._

3. _Discovering device capabilitiees_

     - if you are lucky and your device is on the list of known devices, nothing to do goto step 4.
     - Else you will use tuyaDAEMON and  [_smartLife_](https://play.google.com/store/apps/details?id=com.tuya.smartlife) app to get all useful data point of your new device. 
         - tuyaDAEMON is running, all '_info_' and '_trace_ debug' nodes are enabled. 
         - Clear the debug pad.
         - Using _smartlife_ send a simple command to the new device.
         - In the debug pad you must see:
````
    26/12/2020, 20:09:39node: updates global.tuyastatus, formats SQL'`
      function : (warn)`
        "ADD to alldevices the real deviceid: 12345678987654321abc"`
````
or: 
````
        "ADD to alldevices the virtual device cid: 1234567321abc [gateway:12345678987654321abc]  `
````
        - Edit the node _'Config'_ and open `alldevice`.
             Don't delete the actual data.
             For real devices add to  `alldevice` some like this, using the rigth values, in the 'real' branch:
 ````
    {
        "id": "12345678987654321abc",
        "name": "<new-device-name>"
    },
````
             For virtual devices (i.e. using a gateway: the 'gateway' itself must be present in the real section), add in the 'virtual' branch:
```` 
    {
        "id": "12345678987654321abc"
        "cid": "bcdef9876543"
        "gateway": "987654321012346789ab"
        "name": "<new-device-name>"
    },
````
             Where: 
              -    `'gateway'` is the id of the associate _gateway real device_. 
              -    `'cid'` is the _id_ used by the gateway.  
              -    `'Id'` is the _device id_ you get doing "`tuya-cli wizard`".
 
 
 - That is minimal, but enough for now.
   Make attention to commas, use [format ISON] to check your data. 
 - Save. Deploy.

2.2

 - Resend a command using _smartlife_, in the debug pad you will see:
 ````
 "In alldevices missed the '<new-device-name>':dps[<dp-x>] definition."`
```` 
  - Now you know a  `dps` (<dp-x> = 1, or 2, or 101... ), associated to the command sended via _smartlife_.
  -  You must edit again the node 'Config' and open `alldevice`: edit the list, you must add some like this:
  ````
    { 
        "id": "12345678987654321abc",
        "name": "<new-device-name>"
        "dps": [
            {`
                "dp": <dp-x>,
                "name": "<new-x-value-name>"
            },
            {`
                "dp": <dp-y>,
                "name": "<new-y-value-name>"
            }
        ]
    },
  ````
 - For 'new-x-value-name' it is better to use same name used in _smartlife_, if it exist. Use `'unknow'` for data point on study phase. 
 - Save, deploy.
 - Resend same command using _smartlife_, in the debug pad you will see some like:
 ````  
    27/12/2020, 13:02:09node: updates global.tuyastatus, formats SQL
       function : (warn)
        "STATUS: '<new-device-name>'/'<new-value-name>' = 7"
 ````
This is the standard info from **tuyaDAEMON**. Done.

2.3
- You can explore further, doing the same with all _smartlife_ commands for your device.
   You must keep calm: I found some _thermostatic radiator valves_ with 28 data points... Keep running **tuyaDAEMON** 24h then collect all the records with 'undefined' or 'unknow' from DB: you can find new hidden data points.

 - The value you get can be more complicated than '7' or 'colour': maybe it is _coded_.
    - Some decode functions are in "_updates global.tuyastatus, formats SQL_" node.
    - Or you can write your `decode()` and `encode()` functions for a new `typefield`, and place it on top of "_updates global.tuyastatus, formats SQL_" and "_format command_" function nodes.
    -  Share your new functions... :)
    - Some tests are required to re-engeenering the codification used: useful is the little flow 'TEST UNKNOW RESPONSES' in `'TEST DEVICE'`: you can test if data are binary and coded using _'code64'_.
    - Example of binary data coded _'code64'_, the _temperature day planning_ (typefield: `STRUCTARGETTEMP` )
```` 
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

 - Found the correct decode function, you can update 'alldevice' like so:
````    
        {
            "dp": 103,
            "name": "target Temperature",
            "typefield": BYTESMALLFLOAT"  
        }
````
   `BYTESMALLFLOAT` transforms a byte like `8FH = 143` to a _decimal temperature_ value: `"14.3"`  


- Else, if you unlucky, you can get some like this:
````  
    function : (warn)`
        "ERROR from <new device name>: data hex:332e330019001efbfb  (3.3��)"
````      
 That minds an internal problem: _tuyapi_ library as failed the data decoding to a JSON standard structure. 
 You can not Read or Write this device. Signal the problem in github [_'tuyapi'_](https://github.com/codetheweb/tuyapi), and wait for a new release.
      
_Conclusions:_

 Testing the device commands with _smartlife_ you can get:

 * a) a 'standard' JSON structure: unique problem can be the _data decoding_.
 
 * b) an ERROR: "`.. not JSON data but 'json obj data unvalid'...`": rare using _smartlife_, but common testing with _node-red_. It minds "operation not allowed" on dps basis.
 
 * c) an ERROR "`...not JSON data but HEX:...`" on device basis.
 
_Strategies:_
   - The case (b) usually is about 'GET' and 'SCHEMA' commands, and a **tuyaDEAMON** user don't need really it: the `global.tuyastatus` structure stores all last infomations from devices.
   - Case (c) you can't use (at the moment) the _smart_tuya_device_ with tis device. But you can use **any device in tuyaDAEMON**, getting/setting all relevant events using the **tuyaTRIGGER** mirrowing (see **tuyaTIGGER** flow). 
      
2.4 more **capabilities**
 
- On a **device**, to filter only the allowed requests, can be added the _"capability"_ value: Array [ one or more of `('SET','GET','SCHEMA'.'MULTIPLE')|'NONE'|'ALL'`] (default `ALL`)
- You can classify **real devices** using the type of power supply, values `'BAT'` | `'AC'` | `'UPS'`.
    That is optional (default 'BAT') and used by `system` device.
- On single **dps**, you can also add a _"capability"_: String, one of: `'RO' |'WO' |'RW' |'PUSH'|'TRG'` (default `RW`)
     (`PUSH:` the value is send autonomously by the device. `TRG:` the value is read/write only using TRIGGERS, not directly.

2.5 notes
 - We can also add to `alldevice` some `commentxx` values, to remember important things about a device or single dps: limits, meanning etc... For private use.

- Usually, when a value is changed by _smartlife_ or _node-red_, the new status is send back by the device. Becose the global structure `tuyastatus` keeps trace of all last values, we don't need really the GET operation.

  
 - The `SAVE` input node triggers the creation of the file `'alldevices.json'` in the working directory of the Node-RED process.
 You can use it as beckup. You can edit it using _Notepad++_ and the _'JSON Viewer'_ plugin.
 
 
