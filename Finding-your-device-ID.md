Your device ID should be indicated on your device.

<p float="left">
  <img src="https://user-images.githubusercontent.com/73297795/201653422-f5cb246b-15e1-459e-a05f-9f662098d179.png" alt="image" width="33%"/>
  <img src="https://github.com/mak-gitdev/HA_enoceanmqtt/assets/73297795/04eef956-5a98-4ad4-9bb3-3df977cd3290" alt="image" width="33%"/>
  <img src="https://github.com/mak-gitdev/HA_enoceanmqtt/assets/73297795/5f2c1670-cb77-487d-80a0-e48c50ffd5f9" alt="image" width="33%"/>
</p>

But no panic if you can't find it on your device, you can use HA_enoceanmqtt to find it.

1. Open the log of HA_enoceanmqtt
1. Make some action on your device, for example, press one button if it is a rocker, press the learn button of your device, etc.
1. You will have a new input in the log file looking like (If you use the addon, press the refresh button):
<pre>
2022-11-13 11:49:47,193 INFO: received: <b>01:23:45:67</b>->FF:FF:FF:FF (-77 dBm): 0x01 ['0xf6', '0x30', '0x1', '0x23', '0x45', '0x67', '0x30'] ['0x0', '0xff', '0xff', '0xff', '0xff', '0x4d', '0x0'] OrderedDict()
2022-11-13 11:49:47,195 INFO: unknown sensor: <b>01:23:45:67</b>
</pre>

You can then use this address to add your device in the device file:
<pre>
[my_new_device]
address = <b>0x01234567</b>
rorg = &lt;your_device_rorg&gt;
func = &lt;your_device_func&gt;
type = &lt;your_device_type&gt;
</pre>

Voilà !