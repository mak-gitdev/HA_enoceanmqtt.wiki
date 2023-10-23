# Normal usage
<details><summary>Unfold to see this content</summary><br></br>

HA_enoceanmqtt is just an Home Assistant overlay for [enoceanmqtt](https://github.com/embyt/enocean-mqtt).   
This overlay is in charge of automatically creating and managing your devices using MQTT devices in Home Assistant.  
At startup, all specified devices are created or updated in Home Assistant such that you can directly interact with the device.  
Your devices will be available in Home Assistant under the MQTT integration's devices and entities.  

For enoceanmqtt to handle your device, you have to manually declare it in your configuration file or device configuration file for addon users.  
For that, adapt the example file \([addon example file](https://github.com/mak-gitdev/HA_enoceanmqtt-addon/blob/master/addon-dev/enoceanmqtt.devices.sample), [standalone example file](https://github.com/mak-gitdev/HA_enoceanmqtt/blob/develop/standalone/enoceanmqtt.conf.sample), [docker example file](https://github.com/mak-gitdev/HA_enoceanmqtt/blob/develop/docker/enoceanmqtt.conf.sample)\).
```
[<your_device_name>]
address = <your_device_address>
rorg = <your_device_rorg>
func = <your_device_func>
type = <your_device_type>
```
<b>Your device name shall contain neither spaces nor special characters, with the exception of `_`, `-` and `/`.</b>   
**Tip**: You can use `/` in your device name, e.g. `[lights/livingroom]`, to group your devices by type when exploring MQTT messages. The `/` character will be converted to `_` in the device name reported in Home Assistant (`lights_livingroom`).

Refer to [Finding your device ID](https://github.com/mak-gitdev/HA_enoceanmqtt/wiki/Examples#finding-your-device-id) to know how to find your device address.

</details>

# Pairing your device
<details><summary>Unfold to see this content</summary><br></br>

If pairing is needed, please follow the instructions of your device regarding pairing.  
Enoceanmqtt supports pairing through the Python EnOcean library.  
Once your device is in pairing mode, go to [Settings](https://github.com/mak-gitdev/HA_enoceanmqtt/wiki/Usage#settings) -> [Devices & Services](https://github.com/mak-gitdev/HA_enoceanmqtt/wiki/Usage#devices--services) -> [Under Mosquitto Broker click on xx devices](https://github.com/mak-gitdev/HA_enoceanmqtt/wiki/Usage#under-mosquitto-broker-click-on-xx-devices) ->, [Select the __`ENOCEANMQTT`__ device](https://github.com/mak-gitdev/HA_enoceanmqtt/wiki/Usage#select-the-enoceanmqtt-device) and [turn on the __`LEARN`__ switch](https://github.com/mak-gitdev/HA_enoceanmqtt/wiki/Usage#learn-button).  
The pairing response will be submitted automatically.  
Turn off the __`LEARN`__ switch once pairing is completed.  

### Settings
![image](https://github.com/mak-gitdev/HA_enoceanmqtt/assets/73297795/615d08ba-7395-4180-8638-1ede49b58ac7)

### Devices & Services
![image](https://github.com/mak-gitdev/HA_enoceanmqtt/assets/73297795/356d3e77-7759-481e-b28f-8b71f3885859)

### Under <b>Mosquitto Broker</b> click on <b>xx devices
![image](https://github.com/mak-gitdev/HA_enoceanmqtt/assets/73297795/cc523006-5ddd-4267-b47d-5b7fbedc22b3)

### Select the __`ENOCEANMQTT`__ device
![image](https://github.com/mak-gitdev/HA_enoceanmqtt/assets/73297795/aa4b7d7c-bcad-42b3-bb3b-7bad67c88ad4)

### Learn button
![image](https://github.com/mak-gitdev/HA_enoceanmqtt/assets/73297795/d80adbb7-847d-4830-ae33-a3a92aa66594)
</details>

# Delete your device from Home Assistant
<details><summary>Unfold to see this content</summary><br></br>

If you want to delete your device from Home Assistant:
 - Remove your device from the enoceanmqtt device configuration file. You can at this stage, restart the addon and not follow the next steps. Follow the next steps if you don't want to restart the addon
 - Browse to the devices of MQTT integration
 - Click on your device
 - Click on the delete button in the configuration section  
</details>

# Virtual devices
<details><summary>Unfold to see this content</summary><br></br>

From version 0.1.24, support for virtual devices has been added so that HA can now act as one or more virtual devices, typically a rocker switch such as F6-02-01.  
For example, considering your Base ID is 0xFFDA5580 and you want HA to emulate 2 rocker switches like F6-02-01, you can add in your device file:
```
[myEmulatedRocker1]
address = 0xFFFFFFFF
rorg    = 0xF6
func    = 0x02
type    = 0x01
sender  = 0xFFDA5580
virtual = 1

[myEmulatedRocker2]
address = 0xFFFFFFFF
rorg    = 0xF6
func    = 0x02
type    = 0x01
sender  = 0xFFDA5581
virtual = 1
```
`sender` is the EnOcean address of the virtual rocker switch. It should be in the range [Base_ID...Base_ID+127].
`virtual` is used to indicate that this is a virtual device so that it is mapped to control entities (switch, button, select, etc.) instead of status entities (binary_sensor, sensor, etc.).  
</details>