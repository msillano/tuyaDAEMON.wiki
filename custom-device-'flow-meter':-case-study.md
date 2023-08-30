# Custom device 'flow_meter_MQTT'

### project

To improve the [watering_sys](https://github.com/msillano/tuyaDAEMON/wiki/derived-device-'watering_sys':-case-study) I looked for a flow meter to get a real measure of the water used and not just an estimate. To my surprise, I have not found any suitable Tuya device!

I will make it. First I buy a [Water Hall Flow sensor](https://www.aliexpress.com/item/4000278605943.html), very simple:
<TABLE><TR><TD> <img src="https://github.com/msillano/tuyaDAEMON/blob/main/pics/flowmeter1.jpg"  width=200 eight=160 /> </TD><TD>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</TD><TD><UL>
<LI> Water pressure resistance:> 1.2MPa
<LI> Operating voltage range: DC 5 ~ 15V
<LI> Insulation resistance:> 100MΩ
<LI> Accuracy: (1 ~ 30L \ MIN) ± 10%
<LI> Flow pulse characteristics: (6* Q), where Q = L / Min ± 3%
<LI> High pulse output:> DC 4.7V (input voltage DC 5V)
<LI> Output pulse low:<DC 0.5V (input voltage DC 5V)
<LI> Output pulse duty cycle: 50% ± 10%
</UL></TD></TR></TABLE>

For the electronic, we have many options. This will not be a 'native Tuya device' of course, but it must be a device easily integrable in **tuyaDAEMON**.
- A natural option is an **MQTT** device, taking as a model some tuya meters: e.g. the [ACmeter](https://github.com/msillano/tuyaDAEMON/blob/main/devices/ACmeter/device_ACmeter.pdf). This allows the use as a UI of standard MQTT dashboard apps, like [IoT MQTT Panel](https://play.google.com/store/apps/details?id=snr.lab.iotmqttpanel.prod). The DP definition is [here]().
- As a processor, my choice falls on a **Sonoff-basic** + **esp-MQTT**. Here is required: Wifi, only one digital input, and a little code. The _Sonoff_, with Wifi, case, and AC power supply, offers all required HW features at a very cheap cost. And _esp-MQTT_ (max. user code 4000 bytes) is a very good choice for small MQTT and data processing applications.

### implementation

See as reference this good [article](https://miliohm.com/how-to-use-a-water-flow-meter-sensor-make-water-meter-with-arduino-or-esp8266/)

** work in progress **



### the tuyaDAEMON interface

This interface is built as a direct replacement of a `tuya-smart-device` node, as done in [Ozone_PDMtimer](https://github.com/msillano/tuyaDAEMON/wiki/custom-device--MQTT-'Ozone_PDMtimer'-case-study), but with a big advantage: in this case, the MQTT commands are chosen more standard, so the interface is now a 'generic MQTT' node, reusable with many devices.


