
# Context

This page is to explain how to use this device as I saw on forums that people were having issues using it for automations.

# What is it ?

![image](https://github.com/mak-gitdev/HA_enoceanmqtt/assets/73297795/c5118732-07cc-4011-b995-41d6ae9a5828)

The [NodOn soft button](https://nodon.fr/nodon/the-soft-button-enocean-2) is a small single pushbutton device that allows to trigger automation using 4 possible actions:
- Simple press
- Double press
- Long press
- Long press release

It also reports the battery level of the device.
It is based on D2-03-0A EEP so any other device using this EEP will work in the same way.

# How to use it ?
You can simply add it to your device file using:
```
[button_test]
address = <address of the device>
rorg = 0xD2
func = 0x03
type = 0x0A
```

After restart, it will then appear in Home Assistant like this:   

![image](https://github.com/mak-gitdev/HA_enoceanmqtt/assets/73297795/30823ceb-9b61-4dac-bab1-d00a275c66b1)

<br></br>

Clicking on `+4 entities not shown`, you will discover 4 binary sensors, one per action listed above:
   
![image](https://github.com/mak-gitdev/HA_enoceanmqtt/assets/73297795/4eecd5ea-27af-493e-b7bc-7658da5fdf84)

<br></br>

By default, these buttons are disabled as I strongly discourage their use for automations.   
In fact, it is not shown on the device page but you have access to additional device triggers that are better suited for automations.

To use those device triggers, simply start configuring a new automation and from the trigger condition, select the device trigger associated to the action you want to use for your automation.

<br></br>

![image](https://github.com/mak-gitdev/HA_enoceanmqtt/assets/73297795/19fdf707-5de3-408a-b3d6-166ac0995e58)
![image](https://github.com/mak-gitdev/HA_enoceanmqtt/assets/73297795/21c7c319-621f-4b22-99d9-a1ba31e402b9)

That's it  !