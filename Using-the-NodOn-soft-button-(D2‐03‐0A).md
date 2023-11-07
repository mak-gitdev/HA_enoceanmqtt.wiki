![NodOn-TSB-iso-600x600-4](https://github.com/mak-gitdev/HA_enoceanmqtt/assets/73297795/c79d762e-423f-406c-af26-55a4d341be48)

The NodOn soft button is a small pushbutton device that allows to trigger automation using 4 possible actions:
- Simple press
- Double press
- Long press
- Long press release
It also reportt the battery level of the device.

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

Clicking on `+4 entities not shown`, you will discover 4 binary sensors, one per action listed above.
![image](https://github.com/mak-gitdev/HA_enoceanmqtt/assets/73297795/c621299a-0f03-40fc-bb56-904aef802f00)
By default, these buttons are disabled as I strongly discourage their use for automations.
In fact, it is not shown on the device page but you have access to additional device triggers that are better suited for automations.

To use those device triggers, simply start configuring a new automation and from the trigger condition, select the device trigger associated to the action you want to use for your automation.
![image](https://github.com/mak-gitdev/HA_enoceanmqtt/assets/73297795/19fdf707-5de3-408a-b3d6-166ac0995e58)
![image](https://github.com/mak-gitdev/HA_enoceanmqtt/assets/73297795/21c7c319-621f-4b22-99d9-a1ba31e402b9)

