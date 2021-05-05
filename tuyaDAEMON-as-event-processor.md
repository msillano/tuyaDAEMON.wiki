With vesion 2 tuyaDAEMON reaches its maturity and it is now possible try to come up with more formal definitions.

### events
- All devices (tuya-smart or fake) produce proctivaly events, as response to external changes (sensor, switch...) or as result of cammands, from the user or from tuyaDEAMON.
- **tuyaDAEMON** is a _event processor_ as it produces, starting from an event: 
     - real time info on debug pad.
     - storage of last value on 'tuyastatus' node-red structure.
     - historical logging in a DB table. 
     - new commands.
- native events format:
             msg: { 
              payload:{
                    deviceId: <deviceid>|<gatewayId> 
                    deviceName: <deviceName>          // from tuya-smart.device node, not used, optional
                    data: {
                          t: &lt;timestamp&gt;   // timestamp (sec), optional, 
 *          "cid": deviceid;   // only for virtual devices, mandatory
            "dps":{
                [dp]: value    // encoded, more than one dp in some cases
            }}}};
return newMsg;  
