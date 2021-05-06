With version 2 tuyaDAEMON reaches its maturity and it is now possible to try to come up with more formal definitions.

### events
- Any **devices** (tuya-smart or fake) can do many ** tasks**,  described in [alldevices structure](https://github.com/msillano/tuyaDAEMON/wiki/tuyaDAEMOM-global.alldevices). Any _task_ is defined by two values:

                                    thask := <device>.<property>
                   
- Any _task_ can produce **events**: 
  - proactively (PUSH) as a response to internal or external changes (sensor, switch...),
  - as the effect of executing [**commands**](), (SET, GET, SCHEMA) from the user or from tuyaDEAMON.
 
 - **tuyaDAEMON** is an _event processor_ as it produces, starting from an `event`: 
     - real-time info on debug pad.
     - storage of last value on 'tuyastatus' node-red structure.
     - historical logging in a DB table. 
     - new commands.

- core _internal event format_, used only to define some filter nodes, or to access event data in a ['share'](https://github.com/msillano/tuyaDAEMON/wiki/tuyaDAEMOM-global.alldevices#share-actions):
````
            msg: {
                 from: <deviceID>|<deviceCid>
                 infodp: <dp>
                 info: {
                       device: <usr-dev-name>|<deviceCid>|<deviceId>    // user defined name in alldevice structure
                       property: <usr-dp-name>|<dp>                     // user defined name in alldevice structure
                       value: <decoded-value>
                       }
                 }
````
- _native `event` format (defined by ['tuya-smart-device'](https://github.com/vinodsr/node-red-contrib-tuya-smart-device) node, used by any device, see core.logging node)_:
````
             msg: { 
                 payload:{
                    deviceId: <deviceId>|<gatewayId>  // <gatewayId> only for virtual devices 
                    deviceName: <deviceName>          // from 'tuya-smart-device' node, optional, not used 
                    data: {
                          t: <timestamp>              // timestamp (sec), optional 
                          cid: <deviceCid>            // only for virtual devices
                          dps:{
                             <dp>: <value>            // <value> can be encoded, one or more <dp> 
                             ... more ...
                              }
                }}}
````

### commands
- a _command _actives a task process, that can 
    - SET single or MULTIPLE device status values 
    - GET single or full SCHEMA status values 
    - trigger operations in devices (e.g. [WiFi_IP_camera.'start SD format'](https://github.com/msillano/tuyaDAEMON/blob/main/devices/WiFi_IP_Camera/device_WiFi_IP_Camera.pdf) 
    - in _fake custom devices_ anything you can program in **node-red**.
 - A _command_ defines: the tuyaDAEMON server **remote** (default _locale_), the _task_, and, if required, some input data (**value**).

                           command := <remote>|(<remote>)<device>(<property>(<value>))

_standard tuyaDAEMON commands_ format, very tolerant (see `core.std_cmd` for details)
````
           msg: { 
                 payload:{
                        remote:   undef|<remote-name>           //  remote tuyaDEAMON ID, optional: see global.remotemap. 
                        device:   undef|<usr-dev-name>|<deviceCid>|<deviceId>      // mandatory if remote missed
                        property: undef|<usr-dp-name>|<pseudoDP>|<dp>  
                        value:    undef|<any> 
                        }
                  }                      
````
Rich _internal `normalized` format_, e.g. sent to 'fake' devices (see `core.fake_cmds node`), to reduce the processing
````
            msg: { 
                 to:      <deviceCid>|<deviceId>                    // used as key
                 toDev:   <gatewayId>|<deviceId>                    // to select the tuya-smart-device node, not for 'fake' devices.
                 infodp:  <pseudoDP>|<dp>                           // used as key
                 payload:{
                       device:   <usr-dev-name>|msg.to              // used with tuyastats
                       property: undef|<usr-dp-name>|<msg.infodp>   // used with tuyastats
                       value:    undef|<any>                       
                       }
                 }
````
- _native devices format_, defined by ['tuya-smart-device'](https://github.com/vinodsr/node-red-contrib-tuya-smart-device):
````
 simple SET command (see `core.low_level_IN` for all options):
 
             msg: { 
                 payload:{
                     devId: <deviceCid>           // only for virtual devices 
                     dps : <pseudoDP>|<dp>     
                     set: <value>     
                     }
                 }  
````

### share and command chains
The [share](https://github.com/msillano/tuyaDAEMON/wiki/tuyaDAEMOM-global.alldevices#share-actions) structure was born to allow the building of derived devices from base devices in [OO style](https://github.com/msillano/tuyaDAEMON/wiki/ver.-2.0--milestones#oo-patterns-implementation). But the share is the key of meta-programming in the tuyaDAEMON environment, offring to users a Turing complete language to **chain** task in complex commands.

The more concise definition: a share conditionally transforms an event into one or more commands.

                   share(<event1>) := [ if (<test1>(<event1>, tuyastatus) && <test2>(<event1>, tuyastatus) &&...)
                                             do [<command2>(<event1>, tuyastatus), <command3>(<event1>, tuyastatus)...]
                                        if ... more...]

The exact format is simple: see [alldevices](https://github.com/msillano/tuyaDAEMON/wiki/tuyaDAEMOM-global.alldevices#share-actions) for details.


### sequences and fork
The default for null test is true, i.e. do command. The following share will start unconditionally command2 after event1:
                  
                   share(<event1>) := if (empty) do <command2>(<event1>, tuyastatus)

The `command2.value` can be set by an eval(), so, because both &lt;event1&gt; and tuyastatus are defined, `command2.value` can be defined as function of both. i.e:

                   "share": [{ "action": [{
                                    "device":   "<device2>",
                                    "property": "<foo>",
                                    "value":    "@msg.info.value"
                                     }]}]
 
Here the share acts like a pipe: the device2.foo receives as value the previus event.value (is in msg.info.value) doing sequences of filters.
This share acts like a fork, genarating two chains working in parallel:

                  share(<event1>) := if (empty) do [<command2>(<event1>, tuyastatus), <command3>(<event1>, tuyastatus)]

### selection

It is simple build share that acts like `if...then...else`  or like `switch...case...case`:

                share(<event1>) := [{ if (event1.value  > n) do <command2>(<event1>, tuyastatus)},
                                    { if (event1.value <= n) do <command3>(<event1>, tuyastatus)}]
   

### iteration

Using recursion it is natural implement shares that acts like _for()..._  or `while() do...` like in the following example:
--------------
We wont a function that repeat a beep n times, with the t [ms] interval. In pseudo-code it is easy to write a recursive function:

                              repeatBeep(n,t) := 
                                          if (n <= 0)  done
                                          call beep()
                                          wait(t)
                                          call repeatBeep(n-1, t)

To implemet it in tuyaDAEMON environment, using `_sistem._beep`, we must define a new dp (e.g. `_beep_loop`), in any device (e.g. `_system`) so:

                    {
                    "dp":         "_beep_loop",
                    "capability": "SKIP",                               // SKIP: do not require code, _system is not called
                    "share": [{
                            "test": [ "msg.info.value.count > 0"],  // until count > 0
                            "action": [
                                   {"device":    "_system",         // fork 1:  _system._beep
                                    "property":  "_beep",
                                    "value":     any },
                                   {"device":    "_system",         // fork 2:  _system._timerON
                                    "property":  "_timerON",
                                    "value":     "@ _xy = {timeout:msg.info.value.timeout,
                                                       alarmPayload:{        // after timeout command for _system._beep_loop
                                                               device:   '_system', 
                                                               property: '_beep_loop',
                                                               value: {
                                                                      count:   (msg.info.value.count -1),     // with count-1
                                                                      timeout: msg.info.value.timeout     // and same timeout   
                                                                      }}}; _xy "  
                                      }]                               // note: the "@_xy =...;_xy" are required by the eval()                                    
                              }]
                     },
 

