With version 2.0 tuyaDAEMON reaches 2 important goals: the possibility of using the devices in a hierarchical OO perspective, and a more homogeneous ability to create distributed TuyaDAEMON networks.
## personation OO of tuyaDAEMON devices
The OO approach has many advantages, including:
 - A robust and accepted general model, a common language.
 - Some OO concepts, like _inheritance_ and _data hiding_, are powerful and very useful in simplifying the projects.
 - Ability to use UML tools, with the prospect of automating certain tasks.
 - Easily obtainable documentation and artifacts, from the earliest stages of the project, which help the development.

As an example, we use the `class diagram` of the 'watering system', a _node-red_ app implemented as a second-level **tuyaDAEMON** device.

![](https://github.com/msillano/tuyaDAEMON/blob/main/pics/watering_sys_02a.png)

Let's start with some terminology, trying to relate the three contexts: **OO**, **tuyaDAEMON**, and **Tuya-cloud**.
1. A new second-level device (e.g. 'watering_sys') can use one or more existing devices, exclusively (`composition` ![](https://github.com/msillano/tuyaDAEMON/blob/main/pics/comp.png)) or partially (`aggregation` ![](https://github.com/msillano/tuyaDAEMON/blob/main/pics/agg.png)) or shared (`use` ![](https://github.com/msillano/tuyaDAEMON/blob/main/pics/use.png)).  _In fact the 'Smart: Switch01' device has the 'countdown' resource which can still be used as '[tuya_bridge](https://github.com/msillano/tuyaDAEMON/tree/main/tuyaTRIGGER#implementation)' by tuyaTRIGGER_.

      For a device with a `component` role, this leads to an immediate consequence: the device can be `hidden` in tuyaDAEMON, i.e. not reachable via SET, GET, and without any log in DB.
  

2. A device can use the node-red dashboard or other user interfaces: they are UI to set a `publicly accessible` (`+`) `attribute` (dp, property, or field), listed in UML at the top of the `class`, or to do actions using a `public method`(`+`) (SET, GET, trigger, command, function), presented at the bottom.

3. A device can have some `attributes` (values, data points) `accessible` with standard GET() and SET() (`#`dp, `#`property), or `inaccessible` directly (`-`dp, `-`property) but communicated through `#`push() `method` on the initiative of the device (timed or in case of changes).

So this `class diagram` contains many pieces of information about the new device: the  _inheritance_ defines some specifications, 