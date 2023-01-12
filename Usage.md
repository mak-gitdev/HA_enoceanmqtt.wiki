# 1- Pairing your device
If pairing is needed, please follow the instruction of your device regarding pairing.  
Enoceanmqtt supports pairing through the Python EnOcean library.  
Once your device is in pairing mode, go to `Devices and Services` in HA, select the __`ENOCEANMQTT`__ device and turn on the __`LEARN`__ switch.  
The pairing response will be submitted automatically.  
Turn off the __`LEARN`__ switch once pairing is completed.  

# 2- Normal usage
Enoceanmqtt works as usual.  
The Home Assistant overlay is only in charge of creating automatically and managing MQTT devices in Home Assistant.  
At startup, all specified devices are created or updated in Home Assistant such that the user can directly interact with the device.  
Your devices will be available in Home Assistant under the MQTT integration's devices and entities.  

# 3- Delete your device from Home Assistant
If you want to delete your device from Home Assistant:
 - Remove your device from the enoceanmqtt device configuration file. You can at this stage, restart the addon and not follow the next steps. Follow the next steps if you don't want to restart the addon
 - Browse to the devices of MQTT integration
 - Click on your device
 - Click on the delete button in the configuration section