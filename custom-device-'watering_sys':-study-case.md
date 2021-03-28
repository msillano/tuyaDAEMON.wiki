# custom device 'watering_sys'

Time changes requirements and options, so even good designs become obsolete when new solutions are possible. This is the case of the [Sonoff-watering (2018)](https://github.com/msillano/sonoff_watering) project, my terrace irrigation timer.
Points for improvement to achieve a safer and "greener" irrigation device:

1. Remote control from any distance for emergencies.
2. Weekly programming.
3. Irrigation controlled by the weather. 
4. Fault tolerance.

The use of **tuyaDAEMON** and the excellent [smart breaker](https://github.com/msillano/tuyaDAEMON/blob/main/devices/smart_breaker/device_smart_breaker.pdf) facilitate the implementation of an advanced smart watering timer.

![](https://github.com/msillano/tuyaDAEMON/blob/main/pics/water_sys_05.jpg)

## terrace irrigation specifications ##

1. The days of irrigation can be user chosen: this is a function of the local regulations, of the year period, and plant's exigencies.
2. Another user value, roughly corresponding to the max volume (liters) of water in a week, controls the timer.
3. The real irrigation volume will be controlled also by environmental variables (temperature, humidity, ...) from tuya sensors.
3. Irrigation must be carried out at night, to reduce water evaporation, roots thermal shock, and the nuisance of leachate to the housemates of the floors below.
4. The terrace irrigation nighttime is better if divided into many `short` periods because a single long period does not favor the soil absorption and increases the leachate.
5. A short ON period, during the day, at the time I am at the home, is useful for monitoring the status of the tubes (the tubes often come off and the nozzles clog).
6. The project, also if targeted to my terrace watering, must be as 'general-purpose' as possible.

## project ##

Between many options I chose:

1. To use a [smart breaker](https://github.com/msillano/tuyaDAEMON/blob/main/devices/smart_breaker/device_smart_breaker.pdf) as 'watering timer', because its 'circulate' mode simplifies the project and guarantees data memorization.
2. A fuzzy logic algorithm takes into count all environment variables available (for now 'temperature' and 'humidity'). I choose a 'fuzzy' logic control because it is easy to customize and expand. The result is an 'adjust' factor (0...100%).
3.  The user defines the watering days and max. 3 intervals of time for the irrigation.
4. In all irrigation intervals, the timer cycles between an 'ON' phase, with a fixed duration (in CONFIG, e.g. 6 min), and an 'OFF' phase, with variable duration calculated by the timer: this way we have a strong water control via *pulse-duration modulation* (PDM). 
5. Fault tolerance. *The maximum cost of malfunctions is not the situation of lack of irrigation (only the value of the plants) but is the situation of too much water (it can cause significant damages to other apartments).*
5. Events scenarios:
    - `AC off`: no irrigation and nothing to do, the solenoid valve works at 220 V.
    - `WiFi off`: the 'watering timer' guarantees the data storage: the last cycle will be repeated every week.
    - `tuyaDAEMON shut down`: same as `WIFI off`.
    - `broken water pipe`: as we know it, we can set OFF the timer from anywhere.
    - `watering timer stuck OFF`: no irrigation.
    - `watering timer stuck ON`: the only solution is redundancy: a second emergency switch normally ON: as we know, we can turn the emergency switch OFF from anywhere (think the emergency switch as an insurance fee).
6.  I chose as second switch this ['watering switch'](https://github.com/msillano/tuyaDAEMON/blob/main/devices/Smart_Switch01/device_Smart_Switch01.pdf), used to give power to the  'watering timer'. This solution allows:
     - to cut-off the irrigation in emergencies.
     - to suspend for some time the irrigation without de-programming the 'watering timer'.
7. This **watering system** is a *custom device tuyaDAMON* with a *node-red* user interface, because its features are not possible using only "smartlife" and "automation". I used in the project some [OO tecniques](https://github.com/msillano/tuyaDAEMON/wiki/ver.-2.0--milestones#oo-devices).


## custom device definitions ##

![](https://github.com/msillano/tuyaDAEMON/blob/main/pics/watering_sys_02a.png)

In any custom device, we can choose the DPs. Using 'inheritance' I defined the following criteria:

- ON/OFF main control (for long periods and emergency), UI and TRIGGER
- TOGGLE  the current watering status, UI and TRIGGER 

*Dynamic control*:
- status of the 'watering timer' and the 'watering switch' (UI)
- water/week, liters (0...1000) (UI)
- days of the week (UI)
- adjust (0..100%) calculated by fuzzy logic control.

*Short cycles* definitions. We can have until 3 irrigation intervals per day (I use only 2: day and night):
  - start time HH:MM (UI)
  - end time HH:MM (UI)
  - on-time constant, defined in CONFIG
  - off-time, variable, calculated by fuzzy control.
  - all timing info, plus water/week and last 'adjust', are handled as a unique variable, 'circulate', saved and read in the 'watering timer'. This value is stored in non-volatile memory, so it can be found also after a power off.

The detailed definition of all DPs is on [custom device 'watering_sys']() definition.


## *watering system* implementation ##
![](https://github.com/msillano/tuyaDAEMON/blob/main/pics/watering_sys01.png)

6.  create a new flow, called "irrigation timer", also a "custom device" tuyaDAEMON, which manages the command and configuration of the target "smart switch".
 - the 'watering timer' also accepts some TRIGGERs, so it can be controlled by tuya 'scenes' and 'automations' from anywhere (in this case tuya-cloud is our guarantee).

  - the 'watering timer' is equipped with a simple configuration interface (node-red) that can be used locally via WiFi from any smartphone.
  note: By using a 'dynamic DNS', such as [no-ip](https://www.noip.com/), you can get public access to your node-red server from anywhere. This can be risky, so you need to think carefully before starting this route).
 
