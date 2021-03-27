# TuyaDAEMON ver. 2.0: Network and 00

_With version 2.0 tuyaDAEMON reaches 2 important goals: the possibility of using the devices in a hierarchical OO perspective, and a more homogeneous ability to create distributed TuyaDAEMON networks._

## personation OO of tuyaDAEMON devices
The OO approach has many advantages, including:
 - A robust and accepted general model, a common language.
 - Some OO concepts, like _inheritance_ and _data hiding_, are powerful and very useful in simplifying the projects.
 - Ability to use UML tools, with the prospect of automating certain tasks.
 - Easily obtainable documentation and artifacts, from the earliest stages of the project, which help the development.

As an example, we use the `class diagram` of the 'watering system', a _node-red_ app implemented as a second-level **tuyaDAEMON** device.

![](https://github.com/msillano/tuyaDAEMON/blob/main/pics/watering_sys_02a.png)

Let's start with some terminology, trying to relate the three contexts: **OO**, **tuyaDAEMON**, and **Tuya-cloud**.
1. A new second-level device (e.g. 'watering_sys') or `derived` device can use one or more `base` devices, exclusively (`composition` ![](https://github.com/msillano/tuyaDAEMON/blob/main/pics/comp.png)) or partially (`aggregation` ![](https://github.com/msillano/tuyaDAEMON/blob/main/pics/agg.png)) or shared (`use` ![](https://github.com/msillano/tuyaDAEMON/blob/main/pics/use.png)):
    - _All 'smart_breaker' resources are required by the 'irrigation system' device. No interference is allowed._
    - _The 'Smart_Switch01' device has the 'countdown' resource which can still be used as '[tuya_bridge](https://github.com/msillano/tuyaDAEMON/tree/main/tuyaTRIGGER#implementation)' by tuyaTRIGGER._
     - _The sensor 'temperature' data can be_ used _by many other devices_

      For a device with a `component` role, this leads to an immediate consequence: the device can be `hidden` in tuyaDAEMON, i.e. not reachable via SET, GET, and without any log in DB.
  

2. A device can use the node-red dashboard or other user interfaces: they are UI to set a `publicly accessible` (`+`) `attribute` (dp, property, or field), listed in UML at the top of the `class`, or to do actions using a `public method`(`+`) (SET, GET, push, trigger, command, function), presented at the bottom of the `class`.

3. A device can have some `attributes` (values, data points) `accessible` with standard GET() and SET() (`#`dp, `#`property), or `inaccessible` directly (`-`dp, `-`property) but communicated through `#`push() `method` on the initiative of the device (timed or in case of changes).

So this `class diagram` contains many pieces of information about the new device: 
 - the  'inheritance' defines some attribute specification (i.e. the 'circulate' in 'watering_sys' is the same as in 'smart_breaker'.
 - Regarding the methods in general, they are `inherited`, but, for example, watering_sys.relay `overrides` smart_breaker.relay by adding some side effects (button color change) to the inherited ON/OFF functionality.

## OO extensions since ver. 2.0
New features are added to tuyaDAEMON to handle the OO paradigm.

1. A _new entry point **fast IN**_ for fast command processing is defined in _tuyaDAEMON CORE_: it works like the standard `IN commands`, but with some differences:
      - it doesn't check the device and dp capabilities (exception: the 'SKIP' dp capability).
      - it doesn't update the global.status variable and doesn't store a log on DB.

     _pros:_
     - faster process
     - commands are directly sent to all devices, also to devices with 'capabilities' = 'NONE'. So a base device can be protected from direct access, still receiving 'share' commands from a derived device.
 
     _cons:_
     - the control absence makes the use limited to tested and safe operations.
     - duplication of the `dataencode` function() array in 'Fastformat' and 'Format commands' nodes.

2. _**'share'** option in 'alldevices'_ JSON structure: it can be added to any `dp`, allowing tuyaDAEMON to send automatically a new command triggered by the answer. The "share" command uses the "fast_IN" entry point. For the syntax details see [alldevices documentation](https://github.com/msillano/tuyaDAEMON/wiki/tuyaDAEMOM-global.alldevices).

3. _**SKIP** `dp` capability_: do not send a GET/SET command to the device. Added to handle extra `dp` (like "_connected") as a standard property. 

## OO Patterns implementation

**use**

_The_ watering_sys _'uses' the temperature data pushed by a_ sensor _to update the chart_.

![](https://github.com/msillano/tuyaDAEMON/blob/main/pics/share03.jpg)

The device pushes a message (same format as the answer for a GET(103) command) when data change. 
You must update 'alldevices' adding to "sensor", dp.name = "temperature", the fallowing 'share' object, where '201' is the `dp` reserved to the temperature in "watering_sys":

````
           "share": [{
                 "action": [{
                       "device": "watering_sys",
                                 "property": "201"
                 }] }]
  ````
Implementing the "watering_sys" flow, the "pick" function node does a function of demultiplexer and format changer. In the "pick" node, inside a `switch(msg.payload.dp)` you must change the `msg` as required by the chart, and send it to the "chart" node:
 ```` 
          case "201":
                return [null, null, null, {
                     payload: msg.payload.value,
                     topic: "Temp." } ];             // out[4] is the output for the chart node.      
 ````


**inheritance**

_The smart_breaker.relay (dp 1) is inherited by watering_system (dp 1):_

![](https://github.com/msillano/tuyaDAEMON/blob/main/pics/inheritance02.jpg)

A command SET(1) to "watering_system" is processed by 'do_pre', in the  in the "pick" function node, inside a `switch(msg.payload.dp)` to build the message for the "smart_breaker":
 ```` 
          case "1":
                return [null, { payload: {
                                 device:"smart_breaker", 
                                 property:"relay", 
                                 value: msg.payload.value}}];    // out[2] is the output for the 'fast IN' node.  
````
 This is processed as usual, and  smart_breaker sends the answer. In `alldevices.real.smart_breaker.dps.dp = 1` is defined the 'share':
````    
          "share": [{ "action":[{
                         "device":"watering_sys",
                         "property":"1ans" }]}] 
````
Note that the property is "1ans" and not "1": if we send a new command to "1" we will get an infinite loop.
The shared message is a SET(1ans), processed  by 'do_post', also in the  in the "pick" function node, inside a `switch(msg.payload.dp)`.  Here is built the answer message, but for dp(1), and not for '1ans'!.
````
            case "1ans":
                // optional, here more side effects code...
                return [null, null, { payload: {
                                 "deviceId": "watering_sys_ID",
                                 "data":{
                                      "1" : msg.payload.value
                                   }}}];                         // out[3] is the output for the 'logging' node.
````
**encapsulation**

To hide the internals of the `derived` device we can limit the visibility of a `component` device:
 - using 'fast IN' and set the `device capability` to 'NONE': this will not allow standard commands.
 - setting the '*DB mux-filter' and '*info messages filter' nodes to filter the device.
    

**remote control**

Using the 'smartLife' application, we cannot see the fake "watering_sys" device, but we can see the 'base' devices: "smart_breaker" and  "Smart_Switch01".  To send commands to  "watering_sys":

1. We can define some [TUYATRGXXXX](https://github.com/msillano/tuyaDAEMON/wiki/tuyaTRIGGER-info) associated with actions on "watering_sys", and defined in 'smartLife' as automation 'Tap to run' (they are also required to use voice control). Fast and intuitive. Example TUYATRG1700, as 'STOP watering'. On 'smartLife': 
````
       set tuya_bridge:countdown = 1700
````
  On tuyaDAEMOM:

![](https://github.com/msillano/tuyaDAEMON/blob/main/pics/ScreenShot_ws.png)

2. In 'smartLife' we can access directly the 'base devices'. As you can see in the `Sequence Diagram`,  a 'smartLife' command to  "smart_breaker" is correctly sent to the "watering_sys" device. So much information and control can be done directly on base devices.
                           
## Networking tuyaDAEMON

The need of many tuyaDAEMON servers can derive from very different exigencies, such as:
   - To have separate node-red dashboard UI for different purposes. 
   - Required security (UPS, battery, ...) and access (local, public,...) different levels.
   - Limits on devices, divers, nodes versus OS (e.g. the 'PM_sensor' requires a 'serial node' that doesn't work on Android).
   - WiFi capacity limits, network segmentation. 
   - Server limits.

In any case, in version 2.0 new tuyaDAEMON features can satisfy different exigencies, enabling exchanges between distributed tuyaDAEMON.

1.  **DEAMONmap** for tuyaDEAMON network.
This global structure (in the CONFIG node) maps all instances of tuyaDAEMON, with local and remote URLs. The `self` identifies the local tuyaDAEMON instance, the 'NAMEx' (any) is used to identify the instance, and it is used also on DB, in the new field `tuyathome.messages.daemon`, to identify the record provenience. Only 'self' must be updated in any instance. Example:
````
        {    "self":"NAME1",    
             "local": {
                    "NAME1" : "http://localhost:1984",
                    "NAME2" : "http://localhost:1985",
                    "NAME3" : "http://localhost:1880" },
             "remote": {
                    "NAME1" : "http://192.168.1.3:1984",
                    "NAME2" : "http://192.168.1.3:1985",
                    "NAME3" : "http://192.168.1.43:1880"   } }
````

2.  **New message format** for remote access.
A new optional field is added to the standard messages: `"remote": "NAMExx"` to access a remote tuyaDAEMON. Example:
````
      {    "remote": "ANDROID",
           "device": "switch module #1",
           "property": "switch",
           "value": "OFF"   }
````
This _remote_ command can be used in standard tuyaDEAMON inputs ("IN command" and "fast IN") and also in "share" definitions in `global.alldevices`.

3. **_system._proxy** Remote messaging implementation
The communication process is implemented as a new property of `_system`, named `_proxy`, and utilizes the REST channel. So the message in the example is equivalent to:
````
        {    "device": "_system",
             "property": "_proxy",
             "value":    {  
                   "remote": "ANDROID",
                   "device": "switch module #1",
                   "property": "switch",
                   "value": "OFF" } }
````
The answer, if required, is available in local at `global.tuyastatus._system._proxy` but it will be overwritten by any new message:

- remote SET: `{"remote": "xxx", "device": "yyy", "property": "zzz",  "value": "vvv"}` The SET is fired in the remote server, and the answer is:
               `{"from": "xxx", "device": "yyy", "property": "zzz",  "status": "sent"}`.
- remote GET:`{"remote": "xxx", "device": "yyy", "property": "zzz" }` The GET read the value from the remote `tuyastatus`, and the answer is:
               `{"from": "xxx", "device": "yyy", "property": "zzz",  "value": "www"}`.
- remote SCHEMA: `{"remote": "xxx", "device": "yyy" }` The SCHEMA is read from the remote `tuyastatus`, and the answer is:
               `{"from": "xxx", "device": "yyy", "schema": {"pp1":"vv1", "pp2":"vv2",...}}`.
- remote LIST: `{"remote": "xxx"}` returns the LIST of devices found in 'tuyastatus' (not in `alldevices`): `{from: "xxx", "list":["dev1","dev2",...]}`



1. **More instances of tuyaDAEMON in the same server.** 

Any node-red instance as one and only one dashboard. One solution is to run more node-red instances to have many separate UI for different purposes (security, climatization, watering, etc.). This can be done this way:
- You  must use different dirs (e.g. "D:/node-red/flow-1984", "D:/node-red/node-1985"..) and different ports (1984, 1985..). 
- To do this easily, I use the following 'start_node1984.bat' (Windows) to start node-red:
````
             REM node-red/flow-1984 (project tuyaDEAMON security) user interface
             REM (if required) set DEBUG=*
               start /b cmd /c node-red -p 1984 -u d:/node-red/flow-1984
               ping -n 8 127.0.0.1 > nul
             REM the dashboard:
               dashboard-1984.html
             REM the interface:
               start chrome http://localhost:1984
````
- the UI is fired by this 'dasboard-1984.html' file, to get a browser window of the right size:
````
                   <head>
                     <script class="code" type="text/javascript">
	             //  creates and sizes a window for node-red/flow-1984,  9x8 interface
                     var features =  ""  
                        + "menubar=no,titlebad=no,toolbar=no,location=no,personalbar=no"
                        + ",status=no,chrome=yes,resizable=no,centerscreen"
                        + ",width="+(9*56+6)        //Width of content window
                        + ",height="+(8*56+ 26)     //Height of content window
                        + ",top=500"
                        + ",left=600";
                      window.open("http://localhost:1984/ui/#/0","_blank",features);
                     //Can only close windows opened by the script.
                      window.close();
                     </script></head><body></body>
````
2. **Data exchange between tuyaDAEMON instances.**
    - Different flows can share the same 'global.tuyastatus' variable, but only on the same instance.
    - the **DEAMONmap**, since ver. 2.0
          - This global structure (in the CONFIG node) maps all instances of tuyaDAEMON, with local and remote URLs. The 'self' identifies the local tuyaDAEMON instance, the 'NAMEx' (any) is used also on DB, in the new field `tuyathome.messages.daemon`, to identify the record provenience. Only 'self' must be updated in any instance. The DB info is in the 'MySQLdatabase' nodes. Example:
````
             self:"NAME1",    
             local: {
                    NAME1 : "http://localhost:1984",
                    NAME2 : "http://localhost:1985",
                    NAME3 : "http://localhost:1880" },
             remote: {
                    NAME1 : "http://192.168.1.3:1984",
                    NAME2 : "http://192.168.1.3:1985",
                    NAME3 : "http://192.168.1.43:1880" }
````
3. **device duplication**
    The same device can be handled by more than one tuyaDAEMON (with the limit of the max number of MQTT connections available per device [see 6](https://github.com/msillano/tuyaDAEMON/blob/main/tuyaDAEMON/README.md#implementation)). This is the case of 'Zigbee Gateway' car I wanna handle the sub-devices (virtual devices) in more than one tuyaDAEMOM instance.

    To hide pushed data by some device in an instance, update the "*check and kill answer" node.
    

4. **_system refactoring**
   The fake device '_system' has been updated to be more performant in a multi-server environment, and to work with a super-system general app. Since ver. 2.0 '_system' is implemented in a dedicated flow.

5.  **New _system __proxy_ property**.  

This is a new feature for the '_system' device: the ability to send a request via **REST** to a remote server. Can be used with 'share', to send some event or value between tuyaDAEMON instances. The result, if it exists, can be read on local `tuyastatus._system.proxy`:
````
                    { 
                    device: "_system",
                    property: "_proxy";
                    value: {
                           remote : "NAMEx",
                           device : "remote_device|id", 
                           property: "name|dp",         // with 'share' can be missed or start with '@' to be evalued
                           value: any }}                // with 'share' can be missed or start with '@' to be evalued
````
                           
               
