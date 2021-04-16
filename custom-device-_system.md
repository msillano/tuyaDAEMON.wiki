# SW custom device: _system

With **version 2.0** the '_system' device has undergone refactoring and now is in a separate flow. The goal of this _SW-only custom device_ is to group together some useful extra functionalities. Here an overview of the `_system` features, for details see the [standard documentation]().

### _laststart

This _system property (and the related **start_DEAMON** node) is SET only one time, some seconds after a restart.
Used to do some delayed startup operations on custom devices, or to check the status of the devices.

### _proxy

This _system property implements the [message exchange](https://github.com/msillano/tuyaDAEMON/wiki/ver.-2.0--milestones#networking-tuyadaemon) between tuyaDAEMON on lan. It uses the REST interface to connect a remote tuyaDAEMON server. A map of the URLs for the existing tuyaDAMON instances is in CORE, in config 'global' node, named 'remotemap'. **_name** returns the user-friendly name of this tuyaDAEMON instance.

### Timer functions

The timer functions are build around the ['node-red-contrib-jsontimer'](https://flows.nodered.org/node/node-red-contrib-jsontimer). This implementation allows to define and add a temporized start to any task (local or remote tuyaDAEMON standard command) only by using a standard msg. The timer itself is simple: it has only one function, _to send a 'share' message at a specific time_. The time can be defined in three ways: `timeout` (in ms), `time` (as 22:13:36.010), and `datetime` (unixtimestamp).
The timer doesn't offer any kind of repetitions. But it can handle many timers, identified by an 'id'. 
**_timeON** sets a new timer, **_timerOFF** deletes an existing timer. **_timerList** gets the list of all active timers.
Because any timer uses a structure ['share'](https://github.com/msillano/tuyaDAEMON/wiki/ver.-2.0--milestones#oo-extensions), a timer can handle many tasks, and any task can be conditioned and parametrized.

### _trgPing

Offers a measure of the [roundtrip time](https://github.com/msillano/tuyaDAEMON/wiki/tuyaTRIGGER-info#tuyadaemon_system_trgping) for TRIGGERs: from tuyaDAEMON to tuya-cloud, and back. Can be compared with tuya [official data](https://developer.tuya.com/en/docs/iot/introduction-of-tuya/tuya-smart-cloud-platform-overview?id=K914joiyhhf7r#title-9-Network%20acceleration).

### _trigger

This is a helper utility, offers an alternative way to send TRIGGERs to tuya-cloud. The advantage is that it can be used in 'share' structures.

### security and recovery

A group of properties is present to help the user to build robust and fault-tolerant applications. This is one strong [motivation](https://github.com/msillano/tuyaDAEMON/wiki/why-tuyaDAEMON-%3F#5-integrations-and-customizations) for the tuyaDAEMON project.

Random or malicious events can cause serious problems: here some accident scenarios
1. **_DBase** and **DB_ALARM** node control the MySQL connections (note: this is placed in the CORE flow).
2. _loss of remote connection:_ tuya-cloud is out. Also the user control from remote. Only tuyaDAEMON works. **_LANnet** 
(and the related **LAN_ALARM** node) are triggered by this event.
3. _local WiFi down:_ all devices are offline. Only the cabled LAN and devices (a siren?) can works. **_WiFinet**, **WiFi_ALARM** and **_WiFiunconnected** (a list of unconnected devices, includes 'disabled' devices) can handle this event.
4. _AC power off:_ blackout or external action? Only the UPS devices are available. Good to provide for the WiFi router, one tuyaDEAMON server, the siren, also the IP cams... **_ACpower**, **AC_ALARM** and **_ACunconnected** are triggered by this event. 

_It is now common for apartment thieves to interrupt the AC power and to use a jammer to disrupt communications. If you build your own security alarm think carefully to choose a good solution._

