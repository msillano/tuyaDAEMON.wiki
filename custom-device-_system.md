# SW devices: _core, _trigger, _system

Since ver 2.2.0 'core' and 'trigger' are devices, with few DPs: this increases independence and test capabilities.

## CORE [properties](https://github.com/msillano/tuyaDAEMON/blob/main/devices/_core/device__core.pdf):

* **_name** GET only, returns `global.instance_name`
* **_DBase**  PUSH and GET, `true` if all DBs connected
* **_heartbeat** periodical timestamp, decoded as 'HH:MM;SS' (for easy test). PUSH and GET.
* **_info** SET(any) fills a structure with the enabled flows and all connected devices. GET returns last value.

### CORE tips and tricks
**Simple cron**<br>
It is possible to use the `core/_heartbeat` as simple _cron_, adding one or more `'share'` in `global.alldevices`. Template:
````
             "share": [ {
                            "test": [                   // every day at 6:00 +1..30 s
                                "(msg.info.value > '06:00:00' && msg.info.value < '06:00:31')"
                            ],
                            "action": [
                                 {			// here the required task + value
				 "device": ...,
				 "property": ...,
				 "value": ...
                                 } 
			    ]  
                      } ]
````
  - Test to limit the days of the week (0=sun):  `" ... && (new Date().getDay() in [0,1,   6])"`,
  - Test to limit mounth (0=jan):  `" ... && (new Date().getMonth() in [0,1,  11])"`,
   
   _I use some like this to start a 'stored procedure' in MySQL server, 'do_purge', that deletes records older than 10 days from the DB 'message table'._
	

## TRIGGER extra [properties](https://github.com/msillano/tuyaDAEMON/blob/main/devices/_trigger/device__trigger.pdf):

* **_tstPing**  Roundtrip tuya-cloud time.  For details [see the wiki, trigger info](https://github.com/msillano/tuyaDAEMON/wiki/tuyaTRIGGER-info#tuyadaemon_trgping).
* **_testPing24H**   For details [see wiki, trigger info](https://github.com/msillano/tuyaDAEMON/wiki/tuyaTRIGGER-info#tuyadaemon_testping24h).

# SW custom device: _system

With **version 2.0** the '_system' device has undergone refactoring and is now a device, in a separate flow. The goal of this _SW-only custom device_ is to group some useful extra functionalities. Here is an overview of the `_system` features, for details see the [standard documentation](https://github.com/msillano/tuyaDAEMON/blob/main/devices/_system/device__system.pdf).

### _laststart

This __system_ property (and the related **start_DEAMON** node) is SET only once, some seconds after a **node-red** restart.
Used to do some delayed startup operations on custom devices or to check devices' status.

### _proxy

_This __system_ property implements the [message exchange](https://github.com/msillano/tuyaDAEMON/wiki/ver.-2.0--milestones#networking-tuyadaemon) between tuyaDAEMON instances on lan._ It uses the REST interface to connect a remote tuyaDAEMON server. A map of the URLs for the existing tuyaDAEMON instances is in CORE, in the config 'global' node, named 'remotemap'.<br>


The user doesn't use directly this property, enough to extend the _tuyaDAEMON standard messages_ so:

````
       {
          "remote": "ANDROID",
          "device": "switch module #1",
          "property": "switch",
          "value": "OFF"
       }
```` 
### tuyastatus
The `global.tuyastatus` variable is the storage of all last values got from devices, structured in `device.property.value`, plus some pseudoDP (`_t`, `_connected`).
The `tuyastatus` is automatically updated with any `GET` and `SET`. Some `_system` functions allow more control over it.

* **_tuyastatus(std_cmd)**
    Alternative and indirect access to the `global.tuyastatus` structure, regardless of dp capabilities. We can get:
    - the list of devices of an instance (if `std_cmd` is empty `{}`)
    - the SCHEMA for a device, if `std_cmd.property` is undefined
    - the last value of a property: GET, if `std_cmd.value` is undefined 
    - an unconditioned SET (take care: potentially dangerous) if the `std_cmd` is full. 

* **_doSCHEMA(device)**
    Does a SCHEMA simulation for any device (real, virtual, fake) sending ALL GETs available (from `alldevices` definitions), and update tuyastatus.
    Returns a list of all DPs tested + the output for any GET.

* **_doUPDATE(NULL|real|virtual|fake)**
     For all devices connected, does a 'doSCHEMA' command. That can fully update `tuyastatus`, e.g. after a startup. Returns a list of devices.
     `This can be a good check for 'alldevices' definitions: it must run without 'warning messages.`

* **_toGlobal(variable, value)**
     To GET (if value === 'NULL')  the `global.variable`, or SET a `global.variable`, e.g. in remote. Take care: SET is potentially dangerous. Returns {variable, value}.


### _exec
Runs a system command and returns its output.

### DB functions
Any used DB can be controlled via `_system`, for DB maintenance and DB data access: 
* **_sqlDBlocal(SQL)** allows to send a _sql-string_ to a DB and get the answer 
    - more **_sqlDBxxxx** properties can be user-defined for all DB used. See core.


### Timer functions

The timer functions are built around the ['node-red-contrib-jsontimer'](https://flows.nodered.org/node/node-red-contrib-jsontimer). This implementation allows to _define a temporized start for any task_ (local or remote tuyaDAEMON standard command) using a _standard command_ or a _share_. The timer itself is simple: it has only one function, _to send a stored message at a specific time_. The time can be defined in three ways: `timeout` (in ms), `time` (as 22:13:36.010), and `datetime` (unixtimestamp).

The timer doesn't offer any kind of repetition. But it can handle many timers, identified by an 'id'. The running timers are maintained with the 'Deploy' and 'Restart Flows' operations.
* **_timerON ((id,) timeout:xx|time:yy|datetime:zz, alarmPayload:{&lt;std_cmd&gt;|&lt;share&gt;})** sets a new timer. 
    - `alarmPayload` can be a _standard command_ (more simple) or a _share_ (more powerful).
    - `id` is mandatory only if you use `_timerOFF` else `id` is auto.
* **_timerOFF(id)** deletes an existing timer selected by `id`, mandatory. 
* **_timerList()** gets the list of all active timers.

A timer can be used also inside a standard share, to have a delay effect on a task triggered by an event, see `_system._beep_loop` implementation in `global.alldevices`.

Use of **_timerON**: _this command sets a timer to send a TRIGGER5000 to Tuya-cloud, 100 seconds later._
````
    {
          "device": "_system",
          "property": "_timerON",
          "value": {
               "timeout": 100000,        // or time|datetime
               "alarmPayload": {         // the delayed command                
                      "device": "_system",
                      "property": "_doTrigger",
                      "value": 5000
               }
         }
   }
````

### benchmark

Benchmarks can be done by _repeatedly running a task in freerunning and counting the number of runs_ performed by tuyaDAEMON in a given time. 

Some `_system` properties simplify the benchmarks:
- **_zeroTask**: the fastest SW-only task, does nothing, and it is without any logging (no debug pad, no DB).
- **_zeroLog**: like _zeroTask, but with logging (debug pad and DB) and SET returns the coded 'value'.
- **_benchmark**: to SET/GET the task (default _zeroTask) and the benchmark duration (default 10000 ms).
- **_doBenchmark**: SET: trigger to execute a benchmark.

To do a benchmark, choose the task (`device` and `property`), then:

1. To retrigger in free-run the chosen task, add to `global.alldevice.<device>.<property>` the `share`:

````
                    "share": [{
                            "action": [{
                                    "device": "_system",
                                    "property": "_benchmark_step"
                                }]}]
````

  _note: the `_benchmark_step` does is retrigger action only inside a running benchmark, so this `share` can be permanent (see `global.alldevices._system._zeroTask` and `global.alldevices._system._zeroLog`), or you can delete it after the benchmark._

2. Use the `_benchmark` property to SET the task: 

````
                  "payload":{
                            "device": "_system",
                            "property": "_benchmark",
                            "value" {
                                    "device":"_system",              // the chosen task GET _system._zeroTask
                                    "property":"_zeroTask",
                                    "value": if_required,            // to do GET/SET test
                                    "timeout": 20000                 // optional, default 10000 ms
                                }}
````
3. Use `_doBenchmark` (SET: trigger) to start the benchmark.

  - _In my old test server (i7-4777, 3.40 GHz, Win 10) and tuyaDAEMON 2.0 I get 15300/20s for `_zeroTask`, 11700/20s for `_zeroLog`, and a good 480/20s for a GET from the tuya_bridge real device._ 
  - _Using ver. tuyaDAEMON 2.2.0 (new server i9-11900, 2.50 GHz, win 11) zeroTask more than 2000 run/s and zeroLog more than 1400 run/s._
  - _On ANDROID 11 (H96 Max-V11, CPU RK3319 1.5 GHz 4core) I get 448/10s (zeroTask) and 309/10s (zeroLog)._

_Using [MQTTExplorer](https://github.com/msillano/tuyaDAEMON#mqtt-interface), the benchmark results are visible in a chart (In the example zeroTask, min:12148/5s, max:12595/5s):_

![](https://github.com/msillano/tuyaDAEMON/blob/main/pics/Immagine%202022-04-01%20205330.png?raw=true)


_Nevertheless, I impose the very conservative limit of 30/10s to MQTT messages for all real devices, to keep low the Tuya-cloud stress._

**note on _zeroLog**
_SET `_zeroLog(value)` returns the user `value` encoded (see [alldevices](https://github.com/msillano/tuyaDAEMON/wiki/tuyaDAEMOM-global.alldevices)note[8]) using the `default` or `_zeroLog.type` or  `_zeroLog.typefield` rules: this allows to do encoding tests changing the `_zeroLog`   definitions in `alldevices`._

**about tests**
_Also `_doUPDATE`, with all trace enabled, is a good stress test: if you get any warning, fine-tune `global.alldevices`.

### User interface

Some `_system` features are about the UI:

- **_toDebug(string|obj)**
    The `string|obj` is printed on the debug pad by a `node.debug()` call. To share results and info between tuyaDAEMON servers.
- **_toWarn(string|obj)**
    The `string|obj` is printed on the debug pad by a `node.warn()` call. To signals problems or share alarms between tuyaDAEMON servers.
- **_play(WAV|string)**
    Play a sound (WAV) or does text-to-speech function ([browser  dependent](https://flows.nodered.org/node/node-red-contrib-play-audio): set language on interface)
- **_beep**  
     Plays the short beep stored in `globals.beep64` as WAV code64.
- **_beep_loop(count, interval)**
     Example of **tuyaDAEMON-chain**: repeats the 'beep' `count` times, with an `interval` in ms.

### security and recovery

A group of properties is present to help the user to _build robust and fault-tolerant applications_. This is one strong [motivation](https://github.com/msillano/tuyaDAEMON/wiki/why-tuyaDAEMON-%3F#5-integrations-and-customizations) for the tuyaDAEMON project.

Random or malicious events can cause serious problems. Here are some accident scenarios:
1. **_DBase** and **DB_ALARM** node control the MySQL connections (note: this is placed in the CORE flow).
2. _loss of remote connection:_ tuya-cloud is out. Also the user control from the remote. Only tuyaDAEMON works. **_LANnet** 
(and the related **LAN_ALARM** node) are triggered by this event.
3. _local WiFi down:_ all devices are offline. Only the cabled LAN and devices (a siren?) can work. **_WiFinet**, **WiFi_ALARM** node, and **_WiFiunconnected** (a list of unconnected devices, including 'disabled' devices) can handle this event.
4. _AC power off:_ blackout or external action? Only UPS devices are available. Good to provide for the WiFi router, one tuyaDEAMON server, the siren, and also the IP cams... **_ACpower**, **AC_ALARM** node and **_ACunconnected** are triggered by this event. 

_It is now common for apartment thieves to interrupt the AC power and to use a jammer to disrupt communications. If you build your own security alarm think carefully to choose a good solution._

### helper functions

These are some low-level properties that offer access to CORE functions via messages. This way allows meta-Programmation and can be useful for applications that use `REST` or for remote control:

1. **_doTrigger(number)**
    Offers an alternative way to send TRIGGERs to tuya-cloud. Useful used in 'share' structures (see timer example).
2. **_toLowIN(toDev, dev-msg)**
    The `dev-msg` is sent directly to the tuya-smart-device node, selected by `toDev` (see 'core.low_level_IN' node). To test new device functions.
3. **_toFastIN(std_msg)**
    The `standard message` is sent to the 'core.fast_cmds' node to be executed.
4. **_toStdCmd(std_msg)**
    The `standard message` is sent to the 'core.std_cmd' node to be executed.
5. **_toShare(share)**
    The [`share`](https://github.com/msillano/tuyaDAEMON/wiki/tuyaDAEMOM-global.alldevices#share-actions) structure is sent to the 'core.share_IN' node to be processed. 
6. **_toLogging(out_msg)**
    The `out_msg` (see 'core.logging' node)  is processed like any device event.

### SYSTEM tips and tricks

## share examples
Some shares are used to implement SYSTEM capabilities, You can see in `global.alldevices` the implementation of `_beep_loop` and the definitions of `_zeroTask` and `_zeroLog` used by _doBenchmarks (a mix of share and internal tasks: `_benchmark_step` and `_benchmark_end`).

## user libraries
This _system v 2.0 is now a collection of heterogeneous and basic utilities. It can be extended to meet the user's application needs. Better, it can be split into many SW-only devices, by application fields, to become specialized user "task libraries".
