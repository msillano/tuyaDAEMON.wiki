With version 2.0 tuyaDAEMON reaches 2 important goals: the possibility of using the devices in a hierarchical OO perspective, and a more homogeneous ability to create distributed TuyaDAEMON networks.
The OO approach has many advantages, including:
 - A robust and accepted general model, a common language.
 - Ability to use UML tools, with the prospect of automating certain tasks.
 - Easily obtainable documentation and artifacts, from the earliest stages of the project, which help development.

As an example, we use the `class diagram` of the 'watering system', a _node-red_ app implemented as a second-level **tuyaDAEMON** device.

![](https://github.com/msillano/tuyaDAEMON/blob/main/pics/watering_sys_02a.png)

Let's start with some terminology, trying to unify OO, tuyaDAEMON, and Tuya-cloud.
1. A new second-level device (e.g. 'watering_sys' can use one or more existing devices, exclusively (`composition` ![](https://github.com/msillano/tuyaDAEMON/blob/main/pics/comp.png)) or partially (`aggregation` ![](https://github.com/msillano/tuyaDAEMON/blob/main/pics/agg.png)) or shared (`use` ![](https://github.com/msillano/tuyaDAEMON/blob/main/pics/use.png)).  

A flow can use the dashboard or other user interfaces: public UIs (+) to set values (dp, property or field) or to trigger actions (button. Method, SET, GET).

A device can have some values (#dp, #property) accessible with standard GET () and SET (), or inaccessible directly (-dp, -property) but communicated through #push ().