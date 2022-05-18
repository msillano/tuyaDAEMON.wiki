# 433 MHz Weather station #

For some time I have wanted to include meteorological probes in the [tuyaDAEMON](https://github.com/msillano/tuyaDAEMON) project: in particular the rain gauge data can be integrated with the irrigation system, and the anemometer is useful for wind turbine testing (next project).

The problem is the probes. There are (yet) no weather probes in the Tuya system. The best solution I have found is not to select separate, very expensive probes, but to use a medium quality standalone wireless (433 MHz) weather station: the "Auriol IAN-114435"([https://www.manua.ls/auriol/ian-114435/manual](https://www.manua.ls/auriol/ian-114435/manual)) offered by Lidl for € 50. ([https://fandilidl.it/volantino/2019.01.21.caldo.inverno/17080,Stazione-meteorologica](https://fandilidl.it/volantino/2019.01.21.caldo.inverno/17080,Stazione-meteorologica)). Good quality/price factor.

 ![](https://github.com/msillano/tuyaDAEMON/blob/main/pics/auriol.jpg?raw=true)

The weather station consists of the main interface (H13716a), of a probe (H13716b) which transmits on two channels: one for temperature and humidity, the other for wind and direction, and we also have the rain gauge (H13716c). Googling for comments, it is considered an excellent entry level product, some criticism has been leveled at the position of the temperature probe: alternative DIY solutions can be found.

With this choice, the problem is generalized: *finding a valid connection with tuyaDEAMON for devices using the ISM bands: 433.92 MHz, 868 MHz, 315 MHz, 345 MHz and 915 MHz.* Examples of such devices include weather stations, sensors alarm, utility monitor, tire pressure monitor and more.

## 1. exploring ##

I am not an RF expert, so my first step is to investigate the problem, before starting with RX circuits and Arduino microprocessor to decode the signals and transmit them via WIFI (example: [https://www.instructables.com/Decoding-and-sending-433MHz-RF-codes-with-Arduino-/](https://www.instructables.com/Decoding-and-sending-433MHz-RF-codes-with-Arduino-/)).

Here my experience:

As HW, I used the `RTL-SDR`, a very cheap USB dongle, around $ 30 with antenna, that can be used as a computer-based radio scanner to receive live radio signals on Pc, Raspberry, Android. [more...](https://www.rtl-sdr.com)

 ![](https://github.com/msillano/tuyaDAEMON/blob/main/pics/rtl-sdr01.jpg?raw=true)

As software there is the brink of choice,  [see list](https://www.rtl-sdr.com/big-list-rtl-sdr-supported-software/).  I chose `SDRsharp (SDR#)` due to the presence of a specialized 433 plugin.
 
1. I downloaded "`SRD# with Community Plugins`" from [https://airspy.com/download/](https://airspy.com/download/) for its easy installation.  
2. After installing `SRD#` (see instructions  at [https://www.rtl-sdr.com/rtl-sdr-quick-start-guide](https://www.rtl-sdr.com/rtl-sdr-quick-start-guide)) I also installed [NET 5.0 SDK](https://dotnet.microsoft.com/download/dotnet/thank-you/sdk-5.0.401-windows-x86-installer).
2. Then I followed these instructions [https://www.rtl-sdr.com/rtl433-plugin-for-sdr-now-available/](https://www.rtl-sdr.com/rtl433-plugin-for-sdr-now-available/) to install in `SRD#` the `RTL_433 plugin` from [https://github.com/marco402/Rtl_433_dll-for-plugin-SdrSharp](https://github.com/marco402/Rtl_433_dll-for-plugin-SdrSharp).
3. Finally I installed the driver as indicated in  [https//www.rtl-sdr.com/getting-the-rtl-sdr-to-work-on-windows-10/](https//www.rtl-sdr.com/getting-the-rtl-sdr-to-work-on-windows-10/). The `Zadig.exe` file is present in the `bin`  dir of `SRD#`.

For the analysis of signals you can refer to: [https://www.sigidwiki.com/wiki/SignalIdentificationGuide](https://www.sigidwiki.com/wiki/SignalIdentificationGuide).

This is a signal:

<img  src="https://github.com/msillano/tuyaDAEMON/blob/main/pics/Immagine%202022-05-12%20134034.png?raw=true" width=800>

To my surprise the plugin has decoded all the weather devices providing this output in clear text.

<img  src="https://github.com/msillano/tuyaDAEMON/blob/main/pics/Immagine%202022-05-12%20134214.png?raw=true" width=800>

All three channels of the weather station use the same protocol #16, called 'Alecto V1': see [here](http://www.tfd.hu/tfdhu/files/wsprotocol/auriol_protocol_v20.pdf) for protocol details.

## 2. node-red test ##

The good result obtained made me change plans: instead of building a DIY gateway, I decided to permanently use the RLT\_SDR as receiver and RTL_433 as converter.
I need now the `rtl_433.exe` standalone from [https://github.com/merbanan/rtl_433](https://github.com/merbanan/rtl_433)
The following operations were necessary:

1. I downloaded the `rtl_433-win-msvc-x64-21.12.zip` file from [https://github.com/merbanan/rtl_433/releases](https://github.com/merbanan/rtl_433/releases)
2. I created a directory (`d:\usrbin`) and permanent added it to the windows PATH (pop-up `system properties` then `environment variables`) and unzipped here `rtl_433-win-msvc-x64- 21.12.zip`.
3. Using the RTL_SDR, we can't use the default `rtl_433.exe`. So I renamed the file "`D:\userbin\rtl_433.exe`" to "`D:\userbin\rtl_433_base.exe`" and I make a copy of the file "`D:\userbin\rtl_433-rtlsdr.exe`" as "`D:\userbin\rtl_433.exe`".
4. *note: you can test all `exe` in  `d:\usrbin` simply using a `command line` terminal (`cmd.exe`): the dir is in the PATH, so it works from anywhere.*

<img  src="https://github.com/msillano/tuyaDAEMON/blob/main/pics/Immagine%202022-05-15%20091703.png?raw=true" width=800>


Time now to use **node-red**.

1. I installed the [node-red-contrib-rtl_433](https://github.com/dayne/node-red-contrib-rtl_433) then I build a minimal test flow:

<img  src="https://github.com/msillano/tuyaDAEMON/blob/main/pics/Immagine%202022-05-13%20185833.png?raw=true" width=800>

Just with the default settings, it worked the first time: as you can see in the debug pad, it returns all data in an object. Perfect!.

_**So this is a fast and easy solution for all 433 MHz (and 868 MHz, 315 MHz, 345 MHz and 915 MHz) RF devices. There are currently over 200 protocols available: it is likely (as in my case) that you will find the one required.**_

At this point it is possible to continue either by creating your own standalone weather application (example: [https://www.rtl-sdr.com/tag/weather-station/](https://www.rtl-sdr.com/tag/weather-station/), or by integrating the data in 'tuyaDAEMON', creating a 'fake weather station device'.
Note: the original interface (Auriol H13716a) continues to function as before.

## 3. weather station device ##

At this point I have to make some choices:
1) The new flow will be a general purpose **433 gateway**, which manages (for now) two devices: `_Auriol_IAN_114435` for the meteo data and `_extra_temperature` for other temperature probes.


<img  src="https://github.com/msillano/tuyaDAEMON/blob/main/pics/Immagine%202022-05-18%20125527.png?raw=true" width=800>


2) General characteristics
    - Random ID configuration for all handled devices (when changing the battery).
    - Uses the `RT/AVG filter` subflow to group device data (optional, e.g. every 5 min).
    - Send any extra data captured as a warning message.


3) the device "_Auriol_IAN_114435" follows the rules:
     - Unit of measurement in SI.
     - Wind direction calibration feature (when changing the battery)
     - In output we get all the values ​​received by the probes, plus the following values, calculated from the '`data process`' node:
         - Daily rainfall (__rain_day_mm_)
         - Daily gust (__wind_daymax_m_s_ the max wind speed, 2 min avg)
         - Heat index (__heat_index_ see [https://www.wpc.ncep.noaa.gov/html/heatindex_equation.shtml](https://www.wpc.ncep.noaa.gov/html/heatindex_equation.shtml))
         - Dew point  (__dew_point_ see [https://en.wikipedia.org/wiki/Dew_point](https://en.wikipedia.org/wiki/Dew_point))
         - Wind chill (__wind_chill_ see [https://en.wikipedia.org/wiki/Wind_chill](https://en.wikipedia.org/wiki/Wind_chill))

4) the device "_extra_temperature" simply groups 2 spare temperature probes, from old time+temperature clocks.

![](https://github.com/msillano/tuyaDAEMON/blob/main/pics/exampleauriol.png?raw=true)



## 4. customization: how to add more 433 devices ##

## 5. notes about _RT/AVG filter_ subflow ##
      This subflow is a generic node that can be used with data messages from any tuyaDAEMON device.

