# ver. 2.0: Object-Oriented devices and distributed tuyaDAEMON


_With version 2.0 tuyaDAEMON reaches 2 important goals: the ability to model the Tuya and custom devices in an OO perspective, and the ability to create distributed devices on TuyaDAEMON network:_
* [OO devices](https://github.com/msillano/tuyaDAEMON/wiki/ver.-2.0--milestones#oo-devices)
     * [OO extensions]( https://github.com/msillano/tuyaDAEMON/wiki/ver.-2.0--milestones#oo-extensions)
     * [OO patterns implementation](https://github.com/msillano/tuyaDAEMON/wiki/ver.-2.0--milestones#oo-patterns-implementation)
* [Networking tuyaDAEMON](https://github.com/msillano/tuyaDAEMON/wiki/ver.-2.0--milestones#networking-tuyadaemon)
  * [Net extensions](https://github.com/msillano/tuyaDAEMON/wiki/ver.-2.0--milestones#net-extensions)
  * [network patterns implementation](https://github.com/msillano/tuyaDAEMON/wiki/ver.-2.0--milestones#network-patterns-implementation )
* [More ver. 2.0 features](https://github.com/msillano/tuyaDAEMON/wiki/ver.-2.0--milestones#more-ver-20-features )
  * [pseudoDP](https://github.com/msillano/tuyaDAEMON/wiki/ver.-2.0--milestones#pseudodp)
  * [REFRESH devices](https://github.com/msillano/tuyaDAEMON/wiki/ver.-2.0--milestones#refresh-operation)
  * [devices control](https://github.com/msillano/tuyaDAEMON/wiki/ver.-2.0--milestones#devices-control)
  * [refactoring the SYSTEM device](https://github.com/msillano/tuyaDAEMON/wiki/ver.-2.0--milestones#refactoring-the-system-device)
  * [refactoring the CORE and core_TRIGGER devices](https://github.com/msillano/tuyaDAEMON/wiki/ver.-2.0--milestones#refactoring-the-core-and-core_trigger-devices)


------------------------------------------
## OO devices
The Object-Oriented approach has many advantages, including:
 - A robust and accepted general model, a common language.
 - Some OO concepts, like _inheritance_ and _data hiding_, are powerful and very useful in simplifying the projects.
 - Ability to use UML tools, with the prospect of automating certain tasks.
 - Easily obtainable documentation and artifacts, from the earliest stages of the project, which help the development.

As an example, we use the `class diagram` of the ['watering system'](https://github.com/msillano/tuyaDAEMON/wiki/derived-device-'watering_sys':-case-study), a _node-red_ app implemented as a 'derived' **tuyaDAEMON** device.

![](https://github.com/msillano/tuyaDAEMON/blob/main/pics/watering_sys_02a.png)

Let's start with some terminology, trying to relate the three contexts: **OO**, **tuyaDAEMON**, and **Tuya-cloud**.
1. A new second-level device (e.g. 'watering_sys') or `derived` device can use one or more `base` devices, exclusively (`composition` ![](https://github.com/msillano/tuyaDAEMON/blob/main/pics/comp.png)) or partially (`aggregation` ![](https://github.com/msillano/tuyaDAEMON/blob/main/pics/agg.png)) or shared (`use` ![](https://github.com/msillano/tuyaDAEMON/blob/main/pics/use.png)):
    - _All 'smart_breaker' resources are required by the 'irrigation system' device. No interference is allowed._
    - _The 'Smart_Switch01' device has the 'countdown' resource which can still be used, e.g. as '[tuya_bridge](https://github.com/msillano/tuyaDAEMON/tree/main/tuyaTRIGGER#implementation)' by some tuyaDAEMON instance._
     - _The sensor 'temperature' data can be_ used _by many other devices_

      For a device with a `component` role, this leads to an immediate consequence: the device can be `hidden` in tuyaDAEMON, i.e. not reachable via SET, GET, and without any log in DB.
  

2. A device can use the node-red dashboard or other user interfaces: they are UI to set a `publicly accessible` (`+`) `attribute` (dp, property, or field), listed in UML at the top of the `class`, or to do actions using a `public method`(`+`) (SET, GET, push, trigger, command, function), presented at the bottom of the `class`.

3. A device can have some `attributes` (values, data points) `accessible` with standard GET() and SET() (`#`dp, `#`property), or `inaccessible` directly (`-`dp, `-`property) but communicated through `#`push() `method` on the initiative of the device (timed or in case of changes).

So this `class diagram` contains many pieces of information about the new device: 
 - the  'inheritance' defines some attribute specification (i.e. the 'circulate' in 'watering_sys' is the same as in 'smart_breaker').
 - Regarding the 'methods', they can be `inherited`. In the example, watering_sys.relay `overrides` smart_breaker.relay by adding some side effects (button color change) to the inherited ON/OFF functionality.

## OO extensions 
New features are added to tuyaDAEMON since ver. 2.0 to handle the OO paradigm.

1. A _new entry point '**fast_cmds**'_ for fast command processing is defined in _tuyaDAEMON CORE_: it works like the standard '`std_cmd`', but with some differences:
      - Implements SET, GET, SCHEMA and MULTIPLE
      - It doesn't check the `device` and `dp` capabilities defined in `alldevices` (exception: "WW", "GW", "SKIP" dp capabilities).
      - The request is 'quiet' processed: no info on the debug pad and doesn't store a log on DBs.

     _pros:_
     - faster process
     - commands are directly sent to any device (also to devices with 'capabilities' = 'NONE'). So a base device can be protected from any direct access, still receiving fast_cmds from a derived device.
 
     _cons:_
     - the control absence makes the use limited to tested and safe operations: essentially for internal use.
 
2. _**'share'** option in 'global.alldevices'_ JSON structure: it can be added to any `dp`, allowing tuyaDAEMON to send automatically a new command triggered by the answer. The "share" command uses the "fast_IN" entry point. For the syntax details see [alldevices documentation](https://github.com/msillano/tuyaDAEMON/wiki/tuyaDAEMOM-global.alldevices).

3. _**SKIP** new `dp` capability_: _gosth DP, the cammands are NOT sended to device_. Any command produces an immediate response, and the DP can have a 'share'. Added to handle extra `dp` (like "_connected") as a standard property, or to add derivated DPs without code, but implented only via 'share' (e.g. `trigger._testPing24H`).

## OO patterns implementation

**use**

_The_ watering_sys _'uses' the temperature data pushed by a_ sensor _to update the chart and control the output_.

![](https://github.com/msillano/tuyaDAEMON/blob/main/pics/share03.jpg)

The device pushes a message (same format as the answer for a GET(103) command) when data change. 
You must update 'alldevices' adding to "sensor", dp.name = "temperature", the following 'share' object, where '201' is the `dp` reserved to the temperature in the "watering_sys":

````
           "share": [{
                 "action": [{
                       "device": "watering_sys",
                       "property": "201"           //SET: value is missed => inherited from input msg.
                 }] }]
  ````
Implementing the "watering_sys" flow, the "pick" function node does a function of demultiplexer and format changer. In the "pick" node, inside a `switch(msg.infodp)` you must change the `msg` as required by the chart UI, and send it to the "chart" node:
 ```` 
          case "201":
                return [null, null, null, {
                     payload: msg.payload.value,   
                     topic: "Temp." } ];             // out[4] is the output for the chart node.      
 ````


**inheritance**

_The smart_breaker.relay (dp 1) is inherited by watering_system (dp 1):_

![](https://github.com/msillano/tuyaDAEMON/blob/main/pics/inheritance02.jpg)

A command SET(1) to "watering_system" is processed by 'do_pre', in the  in the "pick" function node, inside a `switch(msg.infodp)` to build the message for the "smart_breaker":
 ```` 
          case "1":
                return [null, { payload: {
                                 device:"smart_breaker", 
                                 property:"relay", 
                                 value: msg.payload.value}}];    // out[2] is the output for the 'fast IN' node.  
````
 This is processed as usual, and the smart_breaker sends the answer. In `alldevices.real.smart_breaker.dps.dp = 1` is defined the 'share':
````    
          "share": [{ "action":[{
                         "device":"watering_sys",
                         "property":"1ans" }]}] 
````
Note that the property is "1ans" and not "1": if we send a new command to "1" we will get an infinite loop.
The shared message is a SET(1ans), processed by 'do_post', also in the "pick" function node, inside the `switch(msg.infodp)`.  Here is built also the answer message, but now for dp(1), and not for '1ans'!.
````
            case "1ans":
                // optional, here more side effects code...
                return [null, null, { payload: {
                                 "deviceId": "watering_sys_ID",
                                 "data":{
                                      "1" : msg.payload.value
                                   }}}];                         // out[3] is the output for the 'logging' node.
````

This closes the processing of the initial command SET(1) to the "watering_system".  

**encapsulation**

To hide the internals of the `derived` device we can limit the visibility of a `component` device:
 - using 'fast IN' and setting the `device capability` to 'NONE': this will not allow standard commands.
 - setting `device hide='K'`  to filter the `component` device logs (since 2.2.0).
    

**remote control**

Using the 'smartLife' application, we cannot see a fake device like "watering_sys", but we can see the 'base' devices: "smart_breaker" and  "Smart_Switch01". So, to send commands to  "watering_sys" from anywhere:

1. We can define some [TUYATRGXXXX](https://github.com/msillano/tuyaDAEMON/wiki/tuyaTRIGGER-info) associated with actions on "watering_sys", and defined in 'smartLife' as automation 'Tap to run' (they are also required to use voice control). Fast and intuitive. Example TUYATRG1700, as 'STOP watering'. 
  On 'smartLife': 
````
       set tuya_bridge:countdown = 1700
````
  On tuyaDAEMOM:

![](https://github.com/msillano/tuyaDAEMON/blob/main/pics/ScreenShot_ws.png)

2. In 'smartLife' we can access directly the 'base devices'. As you can see in the `Sequence Diagram`,  a 'smartLife' command to a base device (e.g. the "smart_breaker") is correctly sent, by inheritance, to the "watering_sys" device. This way is not really user-friendly, but much information and control can be done directly on the base devices.
---------------------------------------------------------------      
## Networking tuyaDAEMON

The need for a distributed tuyaDAEMON system can derive from very different exigencies, such as:
   - To have separate node-red dashboard UI for different purposes. 
   - Required security (UPS, battery, ...) and [access](https://nodered.org/docs/user-guide/runtime/securing-node-red) (local, public,...) different levels.
   - Redundancy for better fault tolerance.
   - Limits on devices, divers, node-red versus OS (e.g. the [PM_sensor](https://github.com/msillano/tuyaDAEMON/wiki/custom-device-'PM-detector':-case-study) requires a 'serial node' that doesn't work on Android).
   - WiFi capacity limits, network segmentation. 
   - tuyaDAEMON limits, better performances.
   - Centralization or specialization of DB... etc.

In any case, in version 2.0 new tuyaDAEMON features can satisfy different requirements, enabling exchanges between distributed tuyaDAEMON servers.

### Net extensions

1.  **remotemap** for tuyaDEAMON network.
This global structure (in the CORE.CONFIG node) maps all instances of tuyaDAEMON, with local and remote URLs. The `itself` identifies the local tuyaDAEMON instance, the 'NAMEx' (any) is used to identify the instances, and it is used also on DB, in the new field `tuyathome.messages.daemon`, to identify the record provenience. Only 'itself' must be updated in any instance. Example:
````
        {    "itself":"TEST1",    
             "local": {
                    "TEST1" : "http://localhost:1984",
                    "WIN"   : "http://localhost:1985",
                    "ANDROID" : "http://localhost:1880" },
             "remote": {
                    "TEST1" : "http://192.168.1.3:1984",
                    "WIN"   : "http://192.168.1.3:1985",
                    "ANDROID" : "http://192.168.1.43:1880"   } }
````
Since ver. 2.2.0: `global.remotemap.itself` is obsolete, the value is now stored in `global.instance_name`.

2.  **New message format** for remote access.
A new optional field is added to the standard messages: `"remote": "NAMExx"` to access a device in a remote tuyaDAEMON instance.
The 'remote'  style command can be used in standard tuyaDEAMON inputs ("IN command" and "fast IN") and also in "share" definitions. Example:
````
      {    "remote": "ANDROID",
           "device": "switch module #1",  // name|id
           "property": "switch",          // name|dp: in 'share' can be missed or start with '@' to be evalued
           "value": "OFF"   }             // any: with 'share' can be missed or start with '@' to be evalued
````

3. **_system._proxy**: the communication process is implemented as a new property of `_system`, named `_proxy`, and it utilizes the REST channel. So the remote message in the example is equivalent to the standard message:
````
        {    "device": "_system",
             "property": "_proxy",
             "value":    {  
                   "remote": "ANDROID",
                   "device": "switch module #1",  
                   "property": "switch",          
                   "value": "OFF" } }             
````        
    
4. The **answer**, if required, is available in local at `global.tuyastatus._system._proxy` but it will be overwritten by any new remote message:

- remote SET:  `{"remote": "xxx", "device": "yyy", "property": "zzz",  "value": "vvv"}` The SET is fired on the remote server, and the answer is:
               `{"from": "xxx", "device": "yyy", "property": "zzz",  "status": "sent"}`.
- remote GET:  `{"remote": "xxx", "device": "yyy", "property": "zzz" }` The GET read the value from the remote `tuyastatus`:
               `{"from": "xxx", "device": "yyy", "property": "zzz",  "value": "www"}`.
- remote SCHEMA: `{"remote": "xxx", "device": "yyy" }` The SCHEMA is read from the remote `tuyastatus`:
               `{"from": "xxx", "device": "yyy", "schema": {"pp1":"vv1", "pp2":"vv2",...}}`.
- remote LIST: `{"remote": "xxx"}` returns the LIST of devices found in 'tuyastatus' (not in `alldevices`): 
               `{from: "xxx", "list":["dev1","dev2",...]}`


## Network patterns implementation

### Multiple instances of tuyaDAEMON in the same server.

Any node-red instance as one and only one dashboard. One solution is to run more node-red instances to have many separate UI for different purposes (security, climatization, watering, etc.). 
Or you like to test and update a tuyaDEAMON development version while a second stable instance runs your devices.

Once installed node-red, this can be done this way:
- You  must use different directories (e.g. "D:/node-red/flow-1984", "D:/node-red/node-1985"..) and different ports (e.g. 1984, 1985..)  for each instance. 
- _To do this easily, I use the following 'start_node1984.bat' (Windows) to start the node-red instance at `d:/node-red/flow-1984`, using the port 1984:_
````
            REM nodered/flows-1984: tuyaDEAMON project
            REM (if required) set DEBUG=*
            start /b cmd /c node-red -p 1984 -u d:/nodered/flow-1984
            ping -n 6 127.0.0.1 > nul
            REM  to start the interface:
            start chrome http://localhost:1984
            REM to start the dashboard:
            REM      width=  (7*60)        //Widh  of content window  (7 modules)
            REM      height= (11*60)+40    //Height of content window (11 modules)
            REM  all next in a single line!
            start "" "C:\Program Files\Google\Chrome\Application\chrome.exe" 
                           --chrome-frame 
                           --user-data-dir=D:\temp 
                           --window-size=420,700
                           --app=http://localhost:1984/ui/#/0
   ````
On first run <code>node-red</code> will create the required structures in your working directory.<br>
The default flowFile is:   <code>d:/nodered/flow-1984/flows&lowbar;&lt;hostname&gt;.json</code><br>
It is easy to update flows between instances: use the standard flow import-export with the clipboard.

In the development phase, all my tuyaDAEMON flows are equals, so it is easy to update the network. 
    
 _**Instance installation checklist**_ (since 2.2.0):
   - in `Global CORE config` node set the `instance_name`
   - in `Global CORE config` node set `alldevice_file_path` to a local value.
   - in `Global TRIGGER config` node set only one `is_master` = true.
   - in all CORE `DB node` verify the correct  associations with the DB configuration nodes
   - in `core_MQTT` enable/disable the broker, and verify clients associations
   - in 'core.MQTT', update the `client MQTT in: commands` node setting the topic to:`tuyaDAEMON/<instance_name>/+/command/#`
   - disable some `tuya-device-nodes`, to reduce the 'device duplication' to only really useful cases.
   - disable the `mirror` and `fake` device flows not handled by the instance.

 In production, the fine-tuning will produce more differences. 

### device duplication
 The same device can be handled by more than one tuyaDAEMON instance (with the limit of the max number of MQTT connections available per device [see 6](https://github.com/msillano/tuyaDAEMON/blob/main/tuyaDAEMON/README.md#implementation)). This is the case of my 'Zigbee Gateway' device, car I wanna handle the sub-devices (virtual devices) in more than one tuyaDAEMOM instance.

 To cancel the pushed data by some device in one instance, you can use hide in `global.alldevices`.

 To process remote devices from local, the local `global.alldevice` MUST also contain info about the remote devices, as the response/event is processed locally. 


--------------
## More ver. 2.0 features

### pseudoDP

To handle some old and new features in `tuya-smart-device` node (see [ISSUE#54](https://github.com/vinodsr/node-red-contrib-tuya-smart-device/issues/54#issuecomment-819603939) and [ISSUE#57](https://github.com/vinodsr/node-red-contrib-tuya-smart-device/issues/57#issue-863780858)) in tuyaDAEMON ver. 2.0 is introduced the concept of _pseudo-dp_. 

They are like standard DP, automatically added to devices but not sent to devices, used internally to perform special tasks. 
For the `pseudoDP` the presence in `global.alldevices` is required only to define a user-friendly name (see table).
Some are for internal use only, but some can be used in standard tuyaDAEMON commands:

|  DP  | capability | value|name| description |
| --- | :---: | --- | :---: | --- |
| list| NONE | NONE || internal, only in `msg.infodp`, signals a device LIST operation |
| schema | NONE | NONE || internal, only in `msg.infodp`, signals a tuya SCHEMA operation |
| multiple| WO  | `{ dp:value,... }` || in cmd and `msg.infodp`, signals a tuya MULTIPLE operation |
| _connected | PUSH|  `true\|false` || for all devices, also in `tuyastatus` |
| _t      | PUSH| timestamp [s]|| all devices, time of the last device update, only in `tuyastatus` |
| _refresh | WO | `any` |yes| trigger, sends a [REFRESH](https://github.com/msillano/tuyaDAEMON/wiki/ver.-2.0--milestones#refresh-operation) operation, only for some devices|
| _refreshCycle | RW | 1..N\|(false\|OFF\|NONE\|NO) |yes| to auto-repeat the tuya [REFRESH](https://github.com/msillano/tuyaDAEMON/wiki/ver.-2.0--milestones#refresh-operation) operation, only for some devices|
| _findTimeout | WO| `1000...` [ms] |yes| the interval between re-connection tentatives, for real/custom devices|
| _standby | WO | `true\|false` |yes| sets the device in a hibernate disconnected state, for real/custom devices|

notes:
  - Some `pseudoDP` can be implemented also on custom 'fake' devices, if possible and useful (e.g.  `_refreshCycle` in [PM_detector](https://github.com/msillano/tuyaDAEMON/blob/main/devices/PM_detector/device_PM_detector.pdf)).

### Subflow implementation
  Some new features are implemented as subflows, that the user can use on-device basis, as in the figure:

![](https://github.com/msillano/tuyaDAEMON/raw/main/pics/add-device.png)

  
### REFRESH operation

With [tuyapi ver. 7.1.0](https://github.com/codetheweb/tuyapi) is introduced a new command, `refresh()`.  This command, in some new devices (e.g. 'AC power meters'), forces a data sample, while a GET returns the last PUSHed value. An application can control the sampling rate of a device by repeating the `refresh()` command.
_So does `smartLife`, using sec 5 rate, only when required (e.g. UI open) to not waste resources._

![](https://github.com/msillano/tuyaDAEMON/blob/main/pics/refreshdevice.jpg)

From ver 2.0, tuyaDAEMON can handle the refresh of such devices by adding the 'REFRESH' subflow.  That adds to the device 2 pseudoDP  "_refresh" (any) and "_refeshCycle" (interval|END).
- The "_refresh" pseudoDP sends a single REFRESH, that forces an immediate data sampling.
- In the 'cycle' mode, many REFRESHs are sent: the sampling rate for the device is set in the command argument `interval[seconds]`. Two limits exist, max-Loop (hardcoded to 1'000'000) and max-Time, set in the node properties. 
- To get a neverending cycle mode, the user can use a 'timer' to send a '_refreshCycle' before the max-Time.
- `REFRESH` device command can take many forms and the REFRESH subflow takes this into account: you can try `{operation: REFRESH, dps:20}` or  `{operation: REFRESH, schema: true}` or `{operation: REFRESH, requestedDPS:[1,18,19,20]}`, see [ISSUE#407](https://github.com/vinodsr/node-red-contrib-tuya-smart-device/issues/57#issue-863780858) and [ISSUE#469](https://github.com/codetheweb/tuyapi/issues/469#issue-891834622).

_note: Usually a device sends only the changed values after a REFRESH. So it is possible to send a REFRESH and not get any value._

### devices control

From  `node-red-contrib-tuya-smart-device ver 4.0.x` two new device commands are available: `'findTimeout'` and `'standby'`, to have better control on connected/disconnected devices.

From ver. 2.0 tuyaDAEMON uses the new features:

- **_standby(true|false)**  is a new `pseudoDP` valid for all real devices (and for the custom devices that implement this), to enter/exit from the 'standby' status on request.
- **_findTimeout(time)** is a new `pseudoDP` for all real devices for the user dynamic control of the interval between connections retry.

  _It is better to have a fast (2-10 s) timeout when the device is working (to reconnect it soon in case of any problem) and a very slow (60-600 s) timeout when the device is OFF (so tuyaDAEMON is polling it, and auto-reconnect when the device is turned on)._ 
  
A new subflow, **dynamic retry** can automatically handle the devices often OFF (e.g. power plugs, bulbs, etc), using `_findTimeout` without user intervention. This subflow has two parameters:
  - MinTimeout: the timeout of fast attempts, in sec (default 1).
  - MaxTimeout: the timeout of slow attempts, in sec (default 60).

With these default settings, the minimum retry connection interval is approximately 10 seconds (affected by many factors). If the device is disconnected, the interval increases to approximately sec. 70 in 9/10 minutes.  The increments are randomized, tho spread better the connection operations. 

The user can never use the `_findTimeout` pseudoDP; it must choose, for any device, between the `static retry` or the  `dynamic retry` subflow, i.e. a fixed interval defined in the `'tuya-smart-device'` node, or a variable delay.

### early data process: RT/AVG, explode

Tuya devices normally use atomic data points (`dP`), with values of simple types:  `boolean` or `number` or `string` (e.g. '7', 'OFF').

There may be devices that push too much data, causing problems for both TuyaDAEMON and the database.
In these cases, the [RT/AVG filter](https://github.com/msillano/tuyaDAEMON/wiki/case-study:-433-MHz-weather-station#8-notes-about-rtavg-filter-subflow) can be used, which can be transparent, or which accumulates the data arriving from some dPs and presents them in output only on request, as average, maximum, or minimum (example: [BreakerDIN](https://github.com/msillano/tuyaDAEMON/blob/main/devices/BreakerDIN/device_BreakerDIN.pdf). dP 6, PUSHed every 1 s (for the UI interface) and averaged every 10 s).<br>

Some dP provide strings that actually represent encoded data structures (usually base64). The `encode()` and `decode()` functions are in the `CORE.'*ENCODE/DECODE user library'` node, and in `global.alldevices` a decoding function can be associated with a `dP`. <br>
But the use of structures is undesirable in some cases:
1) It is preferable to have atomic values in the DB for subsequent processing.
2) Maybe you want to use the `'RT/AVG filter'` node, which only processes atomic values.

In these cases, the [explode subflow](https://github.com/msillano/tuyaDAEMON/wiki/case-study:-433-MHz-weather-station#9-notes-about-explode-subflow) can be used to process a `dP` output.
This subflow is a filter that decodes the data structures of any deep and pushes the atomic data as new `dPs`. <br>
note: you must add in `global.alldevices` the new `dPs` (see  [BreakerDIN](https://github.com/msillano/tuyaDAEMON/blob/main/devices/BreakerDIN/device_BreakerDIN.pdf), `dP` 6 is a structure, that is exploded in `_6.V`, `_6.A`, `_6.W`, `_6.Leack` new atomic `dPs`).

## refactoring the SYSTEM device

 The fake device '_system' has been updated to be more performant in a multi-server environment, and to work with a super-system general app. Since ver. 2.0 '_system' is implemented in a dedicated flow. See ['_system' intro.](https://github.com/msillano/tuyaDAEMON/wiki/custom-device-_system) and, for details, the standard [device documentation](https://github.com/msillano/tuyaDAEMON/blob/main/devices/_system/device__system.pdf).

The _system ver. 2.0 introduces:

1. **timers for tasks**
   Now it is possible to schedule any tuyaDAEMON command (local or remote) using the [_timerON](https://github.com/msillano/tuyaDAEMON/wiki/custom-device-_system#timer-functions) property. More, because there is used a ['share' structure](https://github.com/msillano/tuyaDAEMON/wiki/tuyaDAEMOM-global.alldevices#share-actions), any timer can handle many tasks, and any task can be conditioned and parametrized.

2. **new properties**
   In version 2 are added many new properties to `_system`, so now is present a rich set of utilities: see [details](https://github.com/msillano/tuyaDAEMON/wiki/custom-device-_system).

## refactoring the CORE and core_TRIGGER devices

Since ver. 2.2.0 also **CORE** and **core-TRIGGER** are implemented as 'fake' devices, to get better module independence and test facilities. 

### the tuyaDAEMON _three-step STARTUP process_

Since ver. 2.2.0 TuyaDAEMON's main data structure, `alldevices`, and all shared libraries are implemented as
`global singletons` objects, accessible by any flow and node (see [Implemention notes](https://github.com/msillano/tuyaDAEMON/wiki/tuyaDAEMOM-global.alldevices#implementation-notes)).

The TuyaDAMON STARTUP is a three-step process, to grant:
   - Execution of all `On-start` functions and all `config` nodes, in any flow.
   - CORE builds all `global singleton` objects/libraries.
   - Then all `xxxx flow startup` nodes can do their own initialization, also using `global singletons`.
   - Easy user access for updates to: `global xxx config` nodes, `CORE.ENCODE/DECODE user library` node.

More in detail:

  **On-start**:
  - All `Global MODULE config` nodes update `global/flow values`
  - `On-Start function` in any flow/node (usually in `module_x flow startup` node): can do init tasks, and set
       `global|flow|context values`, but **CAN NOT** use  `global singletons`.
 
 _`node-red` grants that all 'On-start' code is executed before the flow start, but none is defined about the order of execution in different flows_.

  **CORE setup (first)**
  - builds libraries and singleton objects in `context.global`
  - runs in sequence `core flow setup` function node (can use `global singletons`)

  **other MODULES setup (delayed)**
  - _note: after `CORE setup`_
  - run a `module_x flow setup` function node from any module (can use `global singletons`)
  - ERROR msg if `CORE setup` not finish (to fine-tune the 'startup delay')
  -  _note: the execution order is undefined_


