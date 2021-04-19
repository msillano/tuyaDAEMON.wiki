# SW custom device: _system

With **version 2.0** the '_system' device has undergone refactoring and now is a device, in a separate flow. The goal of this _SW-only custom device_ is to group some useful extra functionalities. Here an overview of the `_system` features, for details see the [standard documentation]().

### _laststart

This _system property (and the related **start_DEAMON** node) is SET only one time, some seconds after a **node-red** restart.
Used to do some delayed startup operations on custom devices or check the devices' status.

### _proxy

This _system property implements the [message exchange](https://github.com/msillano/tuyaDAEMON/wiki/ver.-2.0--milestones#networking-tuyadaemon) between tuyaDAEMON on lan. It uses the REST interface to connect a remote tuyaDAEMON server. A map of the URLs for the existing tuyaDAMON instances is in CORE, in config 'global' node, named 'remotemap'. **_name** returns the user-friendly name of this tuyaDAEMON instance. The user doesn't use this property, enough to extend the tuyaDAEMON standard messages so:

````
       {
          "remote": "ANDROID",
          "device": "switch module #1",
          "property": "switch",
          "value": "OFF"
       }
```` 

### Timer functions

The timer functions are build around the ['node-red-contrib-jsontimer'](https://flows.nodered.org/node/node-red-contrib-jsontimer). This implementation allows to define and add a temporized start to any task (local or remote tuyaDAEMON standard command) only by using a standard msg. The timer itself is simple: it has only one function, _to send a 'share' message at a specific time_. The time can be defined in three ways: `timeout` (in ms), `time` (as 22:13:36.010), and `datetime` (unixtimestamp).

The timer doesn't offer any kind of repetitions. But it can handle many timers, identified by an 'id'. 
* **_timerON** sets a new timer. 
* **_timerOFF** deletes an existing timer. 
* **_timerList** gets the list of all active timers.

_Because any timer uses a structure ['share'](https://github.com/msillano/tuyaDAEMON/wiki/ver.-2.0--milestones#oo-extensions), a timer can handle many tasks, and any task can be conditioned and parametrized._
 
A timer can be used also inside a standard share, to have a delay effect on a task triggered by an event.

Use example for **_timerON**: _this new timer sends a TRIGGER5000 to Tuya-cloud, 100 seconds later._
````
    {
          "device": "_system",
          "property": "_timerON",
          "value": {
               "id": "test1",
               "timeout": 100000,        // or time|datetime
               "alarmPayload": {         // the 'share' structure
                     "share": [{   
                           "action": [{
                                 "device": "_system",
                                 "property": "_doTrigger",
                                 "value": 5000
                             }]
                     }]
               }
         }
   }
````

### _trgPing

Offers a measure of the [roundtrip time](https://github.com/msillano/tuyaDAEMON/wiki/tuyaTRIGGER-info#tuyadaemon_system_trgping) for TRIGGERs: from tuyaDAEMON to tuya-cloud, and back. Can be compared with tuya [official data](https://developer.tuya.com/en/docs/iot/introduction-of-tuya/tuya-smart-cloud-platform-overview?id=K914joiyhhf7r#title-9-Network%20acceleration). Example (times in ms)
````
      {
          count: 5
          avg: 343
          max: 481
          min: 274
      }
````

### security and recovery

A group of properties is present to help the user to build robust and fault-tolerant applications. This is one strong [motivation](https://github.com/msillano/tuyaDAEMON/wiki/why-tuyaDAEMON-%3F#5-integrations-and-customizations) for the tuyaDAEMON project.

Random or malicious events can cause serious problems: here some accident scenarios
1. **_DBase** and **DB_ALARM** node control the MySQL connections (note: this is placed in the CORE flow).
2. _loss of remote connection:_ tuya-cloud is out. Also the user control from remote. Only tuyaDAEMON works. **_LANnet** 
(and the related **LAN_ALARM** node) are triggered by this event.
3. _local WiFi down:_ all devices are offline. Only the cabled LAN and devices (a siren?) can works. **_WiFinet**, **WiFi_ALARM** and **_WiFiunconnected** (a list of unconnected devices, includes 'disabled' devices) can handle this event.
4. _AC power off:_ blackout or external action? Only the UPS devices are available. Good to provide for the WiFi router, one tuyaDEAMON server, the siren, also the IP cams... **_ACpower**, **AC_ALARM** and **_ACunconnected** are triggered by this event. 

_It is now common for apartment thieves to interrupt the AC power and to use a jammer to disrupt communications. If you build your own security alarm think carefully to choose a good solution._

### helper functions

These are some low-level properties that offer access to CORE functions via messages. This way can be useful for applications that use `REST` or `share` or for remote control:

1. **_doTrigger(number)**
    Offers an alternative way to send TRIGGERs to tuya-cloud. The advantage is that it can be used in 'share' structures (see timer example).
2. **_toLowIN(toDev, msg)**
    The `msg` is sent directly to the tuya-smart-device node, selected by `toDev` ('core.low_level_IN' node). To test new device functions.
3. **_toFastIN(std_msg)**
    The `standard message` is sent to the 'core.fast_cmds' node to be executed.
4. **_toStdCmd(std_msg)**
    The `standard message` is sent to the 'core.std_cmd' node to be executed.
5. **_toShare(share)**
    The `share` structure is sent to the 'core.share_IN' node to be processed.
6. **_toLogging(out_msg)**
    The `out_msg` is processed as a device message (to the 'core.logging' node).
7. **_toDebug(string|obj)**
    The `string|obj` is printed on the debug pad by a `debug` node. To share results and info between tuyaDAEMON servers.
8. **_toWarn(string|obj)**
    The `string|obj` is printed on the debug pad by a `node.warn()` call. To share alarms between tuyaDAEMON servers.
9. **_tuyastatus(msg)**
    To access the `global.tuyastatus` structure, regardless of dp capabilities. We can get a device list (if `msg` is undefined), a SCHEMA for a device, if `msg.property` is undefined, a GET from some property if `msg.value` is undefined, or also an unconditioned SET (take care: potentially dangerous) if the `msg` is full. 

### Call entry point

   A new `_system` entry point, `call_cmd`, accepts all `standard commands` (they are processed by **Fast_cmds**) and the result value is available in the payload from the `call_return` node. In case of error, a timeout signals the problem. This new entry point makes it easier to think _any msg as a function call_, and simplifies the custom applications.
Example:
````
// Standard GET cmd, using 'call_cmd':
       {
            "device":"HAL@home",
            "property":"_laststart"
       }

// Result from 'call_return':
       {
             payload: "2021-04-18 11:27:41",
             from: "_system",
             infodp: "_laststart",
             _msgid: "49d75a82.c55534"
       }

// The same, but indirect, using _system._tuyastatus
       {
             "device":"_system",
             "property":"_tuyastatus",
             "value":{
                     "device":"HAL@home",
                     "property":"_laststart"
             }
        }

// Result from 'call_return':
       {
            payload:{
                  device: "HAL@home",
                  property: "_laststart",
                  value: "2021-04-18 12:12:23"
           },
           from: "_system",
           infodp: "_tuyastatus",
           _msgid: "92261c4a.71901"
        }
````

