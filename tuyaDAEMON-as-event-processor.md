With vesion 2 tuyaDAEMON reaches its maturity and it is now possible try to come up with more formal definitions.

### events
- All devices (tuya-smart or fake) produce proactively `events`, as response to external changes (sensor, switch...) or as result of cammands, from the user or from tuyaDEAMON.
- **tuyaDAEMON** is a _event processor_ as it produces, starting from an `event`: 
     - real time info on debug pad.
     - storage of last value on 'tuyastatus' node-red structure.
     - historical logging in a DB table. 
     - new commands.
- core internal event format, used only to define some filter nodes, or to access event data in a ['share'](https://github.com/msillano/tuyaDAEMON/wiki/tuyaDAEMOM-global.alldevices#share-actions):
````
            msg: {
                 from: <deviceID>|<deviceCid>
                 infodp: <dp>
                 info: {
                       device: <usr-dev-name>|<deviceCid>|<deviceId>    // user defined name in alldevice structure
                       property: <usr-dp-name>|<dp>                     // user defined name in alldevice structure
                       value: <decoded-value>
                       }
                 }
````
- _native `event` format (defined by ['tuya-smart-device'](https://github.com/vinodsr/node-red-contrib-tuya-smart-device) node, used by any device, see core.logging node)_:
````
             msg: { 
                 payload:{
                    deviceId: <deviceId>|<gatewayId>  // <gatewayId> only for virtual devices 
                    deviceName: <deviceName>          // from 'tuya-smart-device' node, optional, not used 
                    data: {
                          t: <timestamp>              // timestamp (sec), optional 
                          cid: <deviceCid>            // only for virtual devices
                          dps:{
                             <dp>: <value>            // <value> can be encoded, one or more <dp> 
                             ... more ...
                              }
                }}}
````

### commands
- commands sets or gets device status values, can trigger operations in devices (e.g. [WiFi_IP_camera.'start SD format'](https://github.com/msillano/tuyaDAEMON/blob/main/devices/WiFi_IP_Camera/device_WiFi_IP_Camera.pdf), or invoque a function, etc. (see core.std_cmd node)

            command := <remote>|(<remote>)<device>(<property>(<value>))

_standard tuyaDAEMON commands_ format, very tolerant (see `core.std_cmd` for details)
````
           msg: { 
                 payload:{
                        remote:   undef|<remote-name>            //  remote tuyaDEAMON ID, optional: see global.remotemap. 
                        device:   undef|<usr-dev-name>|<deviceCid>|<deviceId>      // mandatory if remote missed
                        property: undef|<usr-dp-name>|<pseudoDP>|<dp>  
                        value:    undef|<any> 
                        }
                  }                      
````
Rich internal `normalized` format, e.g. sent to 'fake' devices (see `core.fake_cmds node`), to reduce the processing
````
            msg: { 
                 to:      <deviceCid>|<deviceId>                   // used as key
                 toDev:   <gatewayId>|<deviceId>                   // to select the drive node, not for 'fake' devices.
                 infodp:  <pseudoDP>|<dp>                          // used as key
                 payload:{
                       device   = <usr-dev-name>|msg.to            // used with tuyastats
                       property = undef|<usr-dp-name>|msg.infodp   // used with tuyastats
                       value    = undef|<any>                       
                       }
                 }
````
- _native devices format, defined by ['tuya-smart-device'](https://github.com/vinodsr/node-red-contrib-tuya-smart-device):
````
 simple SET command (see `core.low_level_IN` for all options):
 
             msg: { 
                 payload:{
                     devId: <deviceCid>        // only for virtual devices 
                     dps : <pseudoDP>|<dp>     
                     set: <value>     
                     }
                 }  
````


