# custom device 'PM detector' 

![PM detector](https://github.com/msillano/tuyaDAEMON/blob/main/pics/PM_detector.jpg) ![display](https://github.com/msillano/tuyaDAEMON/blob/main/pics/PM_detector02.jpg)

This device measures PM1.0, PM2.5, PM10 (μg/m³), T (°C), RH (%), AQI (0..500) and n@0.3, n@0.5, n@1.0, n@2.5, n@5.0, n@10 (number of particles). 
About *atmospheric particulate matter* see [Wikipedia](https://en.wikipedia.org/wiki/Particulates) for info and limits and [aqicn](https://aqicn.org/) or [sensor.community](https://sensor.community/en/) for actual values.

![aqi](https://github.com/msillano/tuyaDAEMON/blob/main/pics/PM_detector03.png)

This device has a double-colored screen and can exchange data via USB. It shows, sends, and also stores the measurements. 

The protocol is USB-serial, 115200:8N1. 

## Installation notes (Windows)

The basic application is ['PM2.5'](https://myosuploads3.banggood.com/products/20191218/20191218210409MR-pm2.5.rar).
On Windows is required a [driver for CH340](https://www.driverscape.com/download/usb-serial-ch340) or also [here](https://www.wch-ic.com/downloads/CH341SER_ZIP.html). 

1) Download the 'PM2.5' software   
2) Download the 'driver for CH340'  
3) Connect the device to a USB port 
4) Select START > Device Manager - you will see an "unknown USB device" with a question mark under the USB devices 
6) Click > Update Driver - browse to the downloaded driver file 
7) Check the Port assignment after updating the driver - COM port number 
8) Launch PM2.5.EXE from the download
9) Click the last option in the top menu to change language (English)
10) Click the Equipment > Config menu and set the COM Port from that in the device manager and the baud rate to 115200 
11) SAVE.

## protocol reverse engeenering

Using the basic application 'PM2.5' and 'SerialMon', (by [DuNovo](https://www.dunovo.com/)) I captured the following 'functions': 

     
     send to device				receive from device

     {"fun":"01","sendtime":"002"}}             {"res":"1"}
     {"fun":"02","storetime":"004"}}            {"res":"2"}  
     {"fun":"03","clock":"21-03-05 20:57:24"}}  {"res":"3"}                     (YY-MM-DD hh:mm:ss)
     {"fun":"04"}}                              {"res":"10","total":"004354"}   (start dump historical data)
        (push RT/dump historical data)          {"res":"4","y":"2021","m":"03","d":"05","h":"11","min":"53","sec":"03", 
                                        "cpm2.5":"0033","cpm1.0":"0022","cpm10":"0037",   (cpm: Condensable Particulate Matter)
                                        "apm2.5":"0036","apm1.0":"0023","apm10":"0037",   (apm: Ambient Particulate Matter)
                                        "aqi":"033","t":"19.6","r":"45"}  ...             (aqi: Air Quality Index) 
                                                {"res":"0"}                     (end historical data)
     {"fun":"05","flag":"1"}}                   {"res":"5"}                     (start to push RT data)
     {"fun":"05","flag":"0"}}                   none                            (stop push RT data)                                                                             
     {"fun":"06"}}                              {"res":"6"}                     (clear internal memory)
     {"fun":"80"}}                              {"res":"80","SendInteralTime":"000002","StoreInteralTime":"000005", 
                                         "WritePoint":"000046","ReadPoint":"000000","SendInteralFlag":"000000",}
                                                {"res":"-4"}                    (error condition, e.g. no data)

   
    
notes 

- Data is like JSON data, but with some exceptions:
            The extra ending '}' is from 'PM23.5' app and is not mandatory (a bug)
            The extra ending ',' in "res":"80" is a bug.
- The display is updated every second, the data is sent every "sendtime" sec, and stored every "storetime" sec.
- The "particle number" is shown on display but not sent.
- The data shown on display as PM is APM (total). Sent also CPM (Condensable PM).

## Custom device definitions

In a custom device, we can choose the DPs as we want. I used the following criteria:
- This custom device, like many tuya devices, will use atomic data points.
- Any SET will echo the update data, the response messages `{"res":"xx"}` are used as ack.
- Internal memory can be used in many ways. I have chosen to produce daily stats every hour, as well as [TVR Thermostatic Valve](https://github.com/msillano/tuyaDAEMON/blob/main/devices/TRV_Thermostatic_Radiator_Valve/device_TRV_Thermostatic_Radiator_Valve.pdf), so I can use the same interface.
- The complete definition of all 27 DPs is on the [standard documentation](https://github.com/msillano/tuyaDAEMON/blob/main/devices/PM_detector/device_PM_detector.pdf).

## implementation
See [extra/custom PM detector](https://github.com/msillano/tuyaDAEMON/tree/main/extra/custom%20PM%20detector).
![node-red](https://github.com/msillano/tuyaDAEMON/blob/main/pics/PM_detector05.png)

**pick and execute**
 - Format standard input commands from tuyaDAEMON  `device/capability/value` to the required serial command. 
      note: _The input 'fake' commands have 2 extra fields: `msg.to:<deviceId>` and `msg.infodp:<dp>` added by CORE to speed up the process._
 - Setup: initializes the `'tuyastatus'` structure.
 
**RT data processing**
 - Convert serial responses to standard Tuya answer object with multiple DPs.
 - The answer {"res":"10"...} enter the 'skipdata' mode (historical processing) and stop RT
  
**start dump**
 - Initialize required data structures
 - Sends the command {"fun":"04"} (start dump data)

**historical data processing** (only in the 'skipdata' mode)
 - Cumulates data to do averages.
 - The answer {"res":"0"} (end data):
      - produces the output
      - terminates the 'skipdata' mode
      - restarts RT mode
 
**timers**
 - At 00:00: clear data in device memory
 - Every hour: create historical data

**startup** (init)
 - Initializations with defaults: sendtime, storetime, clock, RT on 

_Manual commands for test._

## more resources
- [patching in Fahrenheit](https://frdmtoplay.com/patching-in-fahrenheit/) by bsilvereagle: how to change the firmware to have temperatures in Fahrenheit instead of Celsius on the UI (thanks to [rhermsen](https://github.com/msillano/tuyaDAEMON/discussions/2)).

## 2023: implementation (Android)

In Android, the [node-serialport](https://www.reddit.com/r/termux/comments/12gq6lt/nodered_the_nodeserialport_does_not_work_on_termux/) (COM19 in the flow) does not work. See also [node-serialport on Termux (Linux on Android)](https://github.com/serialport/node-serialport/issues/2620).

After testing some APP (ServerBridgeX, ArduinoMQTT, etc...) I found a workaround to use the serial devices in Android + Termux:
The [USB telnet server](https://github.com/ClusterM/usb-serial-telnet-server) from [apkpure](https://apkpure.com/usb-serial-telnet-server/com.clusterrr.usbserialtelnetserver). Download the APK file and install it.

This application acts as a device driver, plus maintains a bridge between the serial USB port and a Telnet port in the background. Node-red just interacts only with Telnet. 

Actual limits (see [ISSUE#6](https://github.com/ClusterM/usb-serial-telnet-server/issues/6)): 
  - it works with only one USB serial device.
  - it is required user action on the 'START' button.

_note: since we use "USB telnet server" as a proxy, the corresponding node-red flow can be in any TuyaDEAMON server, not necessarily in the same Android server where the HW is._

This simple test flow works very well:

 ![](https://github.com/msillano/tuyaDAEMON/blob/main/pics/node-test-com.png?raw=true)

I updated the device flow (ver. 2.2.2), so it can work on Windows and Android.

note: [2023] about Android, see also [here](https://www.wch-ic.com/downloads/CH341SER_ANDROID_ZIP.html) - not yet tested.