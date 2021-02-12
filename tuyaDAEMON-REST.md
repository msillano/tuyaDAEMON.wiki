# tuyaDAEMON REST #
To make **tuyaDEAMON** more useful an optional **REST** interface has been added, so it is even easier to develop WEB-enabled projects (see as an example the PHP application [tuyaDAEMO toolkit](https://github.com/msillano/tuyaDAEMON/wiki/tuyaDAEMON-toolkit)). The **tuyaDAEMOM REST** is implemented using two *interfaces*, for different purposes:


 ### 1) **/tuyaDEAMON:** this is the ***production interface***:
  
-  Syntax: `http://<your-node-red-url>/tuyaDAEMON[?device=<name>[&property=<name|dp>[&value=<a-value>]]]`
-  Fast asynchronous processing, immediate response.
-  Return JSON: data or status.
-  GET, SCHEMA: solved by global `tuyastatus`, always returns data, so any device accepts GET and SCHEMA requests (*note: these requests are NOT saved in the log*).
-  SET: sent to _tuyaDEAMON CORE_, immediately returns 'status:sent message' (*note: these requests CAN be saved to the DB log*).
-  REDTRG: to activate a red trigger, send a SET to `_system`, property: `_trigger`, value: the trigger number.

_Examples:_

 - _SET:_ `http://localhost:1984/tuyaDAEMON?device=tuya_bridge&property=switch&value=OFF`
     - answer: `{"status":"sended"}`
 - _GET:_ `http://localhost:1984/tuyaDAEMON?device=tuya_bridge&property=switch`
     - answer:`"device":"tuya_bridge","property":"switch","value":"OFF"}`
 - _SCHEMA:_ `http://localhost:1984/tuyaDAEMON?device=tuya_bridge` 
     - answer: `{"_connected":true,"_t":1611594148,"reserved (trigger)":0,"switch":"OFF"}`
 - _REDTRG2010:_  `http://localhost:1984/tuyaDAEMON?device=HAL@home&property=_trigger&value=2010`
    - answer: `{"status":"sended"}`


 ### 2) **/tuyaDEAMONdebug:** this is the ***development interface***:

 - Syntax: `http://<your-node-red-url>/tuyaDAEMONdebug[?device=<name|id>[&property=<name|dp|MULTIPLE>[&value=<a-value>|<couples-dp:set>]]]`
 - Slow synchronous process, it waits always for device response or timeout (actual default 8s).
 - All commands are sent to devices (beware of capability limits in  `alldevices` for device or dp) using _tuyaDEAMON CORE_.
 - Return JSON: data or status.
 - The 'MULTIPLE' `value` is low-level: it is not processed (if it is a JSON string it is parsed) but it is sent 'as is' to the `tuya-smart-device` node.
 - All requests CAN be saved to the DB log

_Examples:_

 - _SET:_ `http://localhost:1984/tuyaDEAMONdebug?device=tuya_bridge&property=switch&value=OFF`
     - answer: `{"device":"tuya_bridge","property":"switch","value":"OFF"}` (i.e. this dp accepts SET )
 - _GET:_ `http://localhost:1984/tuyaDEAMONdebug?device=tuya_bridge&property=switch`
     - answer:`{"device":"tuya_bridge","property":"switch","value":"OFF"}` (i.e. the dp accepts also GET: it is 'RW' )
 - _SCHEMA:_ `http://localhost:1984/tuyaDEAMONdebug?device=tuya_bridge`
     - answer: `{"status":"request aborted for timeout"}` (i.e. this device does not accept SCHEMA request - if ok values from global `tuyastatus`)
 - _MULTIPLE:_ `http://localhost:1984/tuyaDEAMONdebug?device=tuya_bridge&property=MULTIPLE&value={"<dp1>":"<set1>","<dp2>":"<set2>"}`
     - answer: `{"status":"request aborted for timeout"}` (i.e. this device does not accept MULTIPLE request - if ok returns the first property+value)
 - _REDTRG2010:_  `http://localhost:1984/tuyaDEAMONdebug?device=HAL@home&property=_trigger&value=2010`
     - answer: `{"device":"HAL@home","property":"_trigger","value":2010}`

 ### 3) note

a) All REST interfaces, called without parameters, return a **JSON list** with the names of all devices (real, virtual, mirror, fake).
_Example:_

   - _call:_   `http://localhost:1984/tuyaDAEMON`
       - answer: ` ["Zigbee Gateway","Smart IR 1","HAL@home","tuya_bridge",
   "USB siren","Sensore porta"]`

b) The base URL (for me: 'http://localhost:1984') is the **_node-red_** server URL.
