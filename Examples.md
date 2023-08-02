# Finding your device ID
<details><summary>Unfold to see this content</summary><br></br>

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
</details>

# Finding your EnOcean transceiver Base ID

<details><summary>Unfold to see this content</summary><br></br>
Your EnOcean Base ID is reported in the MQTT integration on the ENOCEANMQTT device.<br></br>
<br></br>
Go to <b>Settings</b> -> <b>Devices & Services</b> -> Under <b>Mosquitto Broker</b> click on <b>xx devices</b> -> <b>ENOCEANMQTT</b>
<br></br>


![image](https://user-images.githubusercontent.com/73297795/204040628-564485ed-d363-492f-90bf-f1e6be9a54b4.png)

</details>

# Using custom mapping.yaml and/or EEP.xml file(s)
<details><summary>Unfold to see this content</summary><br></br>
As I don't have access to all EnOcean devices, I organized HA_enoceanmqtt so that end-users can do field tests when requesting a new device support or add new device support themselves.  
For that, it requires modifying the mapping.yaml file and maybe also the EEP.xml file used by the EnOcean library.

This procedure is for addon users as standalone and docker users can have direct access to these files.
Here are the steps to follow:
1. First stop the addon.
1. If needed, get inspired by the default [mapping.yaml](https://github.com/mak-gitdev/HA_enoceanmqtt/blob/develop/enoceanmqtt/overlays/homeassistant/mapping.yaml), then copy your `mapping.yaml` file to your home assistant `/config/<directory_you_want>/mapping.yaml`. Note that `/config/` is the directory where you have your Home Assistant `configuration.yaml` file.
1. Then in the addon configuration tab, you have a configuration entry named `mapping_file`. Set this entry to `/config/<directory_you_want>/mapping.yaml`, which is the location where you saved the mapping.yaml file and save your configuration. Leave this entry empty if not needed.
1. Similarly, for the `EEP.xml` file, if needed, get inspired by the [default one](https://github.com/mak-gitdev/HA_enoceanmqtt/blob/develop/enocean/protocol/EEP.xml) and then copy it to your home assistant `/config/<directory_you_want>/EEP.xml`. Note that `/config/` is the directory where you have your Home Assistant `configuration.yaml` file.
1. Again, in the addon configuration tab, you have a configuration entry named `eep_file`. Set this entry to `/config/<directory_you_want>/EEP.xml`, which is the location where you saved the EEP.xml file and save your configuration. Leave this entry empty if not needed.
1. Finally, restart the addon.

After that you should see your modifications applied to the corresponding entities in HA.  

⚠️ **Do not forget to undo steps 3 and 5 once your modifications are no more needed.** ⚠️
</details>

# Using virtual buttons with Eltako FAM14
<details><summary>Unfold to see this content</summary>

**This is from the excellent post by [@tbarbette](https://github.com/tbarbette) in [mak-gitdev/ha_enoceanmqtt#16](https://github.com/mak-gitdev/HA_enoceanmqtt/discussions/16) (https://github.com/mak-gitdev/HA_enoceanmqtt/discussions/16#discussioncomment-6281088).**

-------
I've got the exact same setup.

First launch the enoceanmqtt with the default enoceanmqtt.conf correctly configured but don't bother adding buttons or else. The idea is to recover the baseid of your USB300 in the MQTT integration.

![image](https://github.com/mak-gitdev/HA_enoceanmqtt/assets/248961/8c54334c-b7e1-4baf-b381-6726f6172c1e)

You'll have normally one device, look for that : 

![image](https://github.com/mak-gitdev/HA_enoceanmqtt/assets/248961/dec602c5-4f70-44e5-a44c-3ebfa6f7fef2)

And get the base id there :

![image](https://github.com/mak-gitdev/HA_enoceanmqtt/assets/248961/ad4551f6-cd48-439e-8eb5-43e409450710)


Then, with the base ID you can invent some sender IDs to create virtual switch buttons, exactly like the physical ones you probably have.
Add the following for each light (yes, it will be long). My base id is 0xFFEDA9XX. I used the number of my relays as last digits.

```
[relay/PorchLight]
address = 0xFFFFFFFF
sender = 0xFFEDA921
rorg    = 0xF6
func    = 0x02
type     = 0x01
virtual = 1
```

Then, the button will appear in Home Assistant.

![image](https://github.com/mak-gitdev/HA_enoceanmqtt/assets/248961/6b7ec83c-88b3-4e0f-90e0-79a1b4399836)

![image](https://github.com/mak-gitdev/HA_enoceanmqtt/assets/248961/9ef39654-e3dd-4d30-88d4-ee47f10622ab)

A0, A1, B0, B1 are basically like pressing the 4 buttons of the physical switches.
You can start the learning process on your F4SR14-LED like the physical switches, one by one. Yes it's long and painful.

Basically now it should work, but the buttons are not very convenient... So what you want is to create virtual "template" switch. But first, for those button to reflect the state of your light, you want also to integrate the feedback from the FAM14. After actionning each interruptor (virtual or physical), you'll get a message in "response" to the  switch being pressed in the enoceanmqtt log. 

Why? Even if you manage to record the state when you interact with relays from HA, the physical buttons are still there and you want their feedback too.

Create "state" entities in enoceanmqtt.conf with the address, one by one:

```
[relay_state/Porch]
rorg    = 0xf6
func = 0x02
type = 0x01
address = 0xFFE80D01
```
The funny part is that it's the same device type. The reason is the FAM14 basically echo the datagram with the current state of the relay. So it appears as a switch... But it actually reflects the state of the relay :) 

Okay, you get the "actioner", and the "state", let's build a nice button out of that :

```
switch:
  - platform: template                                                                                                                                                                                                                                        
     switches:
      porch_light:                                                                                                                                                                                                                                                        
        friendly_name: Porch power
        value_template: "{{ is_state('binary_sensor.e2m_relay_state_porch_bo_pressed', 'on') }}"
        turn_on:
          - service: select.select_option
            data:
              option: AO
            target:
              entity_id: select.e2m_relay_porchlight_action
        turn_off:
          - service: select.select_option
            data:
              option: AI
            target:
              entity_id: select.e2m_relay_porchlight_action
```

And tadaaam :

![image](https://github.com/mak-gitdev/HA_enoceanmqtt/assets/248961/cf004ce2-3d23-45d6-aee4-9df3c29d48da)


A bit painfull to create 24 relays, but once done it works like a charm :) 
</details>