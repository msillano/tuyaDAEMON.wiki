# Howto: add a new device to tuyaDAEMON

### _ Step-by-step guide._

1. _Preconditions:_
   - Your new device MUST work in [_smartLife_](https://play.google.com/store/apps/details?id=com.tuya.smartlife) app.
   - You must know the **device ID** and the **device Key** of your new device:
        - See  ['Tuyapi'](https://github.com/codetheweb/tuyapi/blob/master/docs/SETUP.md) for a guide.
        - I suggest the download of  [_tuyapi_](https://github.com/codetheweb/tuyapi) and [_tuyapi-cli_ ](https://github.com/TuyaAPI/cli) and use them in _'wizard' mode_: you will get the complete list of `IDs` and `keys` of all your devices (but not the `cid`, see later).
    - On **node-red**, install last version of _'node-red-contrib-tuya-smart-device'_ module, the simple way is using `'Menage palette'` on main **node-red** menu.

2.  _tuyaDAEMON flow modifications_ 
    - Add (or copy) a new `tuya-smart-device` node.
        - Set new node _properties_:  `device id`, `device key` and `device name` (the name can be any, it is not used by tuyaDEAMON).
    - Edit the properties of the existing _switch node_ `'*real device selector'`: 
        - Add a new rule:  `msg.to == device id` for a new output.
        - Link the new output of the `switch node` to the input node of the new `tuya-smart-device` 
    - Select and duplicate the couple of nodes: `'spy status'` and `'connect'` (`connect` is a subflow, you can also find it in _palette:subflows_):
       - Config the `'spy status'` property _'Report status from'_ choosing on the list only the new `tuya-smart-device` node.
       - Config the `'connect'` property _'deviceId'_ using the new device `'id'`.
       - Connect the output of the `'connect'` node with the input of _'filter and upadate'_ function node.
 
 _note: the nodes having an asterisk on the name (e.g. *real device selector) CAN/MUST be modified by the user to add devices or for fine-tune **tuyaDEAMON**._
-------------------
_This complete the required flow modifications. Continue with_ **Step 2**.
