# Overview

With enoceanmqtt, pairing is not required for unidirectional sensors.   
As those sensors broadcast their data, enoceanmqtt is able to access and decode those data without requiring to be paired to the sensor.   
Pairing is only needed when your device needs to be controlled from Home Assistant, typically actuators, lights, etc.

In addition, when pairing is required, it is automatically handled by enoceanmqtt through the Python EnOcean library.   
Hence, except for some devices not fully supported for now, typically Eltako devices, you don't need to use DolphinView for pairing.

# Procedure

When pairing is needed for your device, use the following procedure:
1. Follow the instructions of your device regarding pairing to put it in pairing mode.    
1. Once your device is in pairing mode, go to [Settings](https://github.com/mak-gitdev/HA_enoceanmqtt/wiki/Pairing-your-device#settings)
1. &rarr; [Devices & Services](https://github.com/mak-gitdev/HA_enoceanmqtt/wiki/Pairing-your-device#devices--services)
1. &rarr; [Under Mosquitto Broker click on xx devices](https://github.com/mak-gitdev/HA_enoceanmqtt/wiki/Pairing-your-device#under-mosquitto-broker-click-on-xx-devices)
1. &rarr; [Select the __`ENOCEANMQTT`__ device](https://github.com/mak-gitdev/HA_enoceanmqtt/wiki/Pairing-your-device#select-the-enoceanmqtt-device)
1. &rarr; [Turn on the __`LEARN`__ switch](https://github.com/mak-gitdev/HA_enoceanmqtt/wiki/Pairing-your-device#learn-button).  
   The pairing response will be submitted automatically.  
1. Turn off the __`LEARN`__ switch once pairing is completed to avoid unwanted pairing with other devices.  

# Screenshots

## Settings
![image](https://github.com/mak-gitdev/HA_enoceanmqtt/assets/73297795/615d08ba-7395-4180-8638-1ede49b58ac7)

## Devices & Services
![image](https://github.com/mak-gitdev/HA_enoceanmqtt/assets/73297795/356d3e77-7759-481e-b28f-8b71f3885859)

## Under <b>Mosquitto Broker</b> click on <b>xx devices
![image](https://github.com/mak-gitdev/HA_enoceanmqtt/assets/73297795/cc523006-5ddd-4267-b47d-5b7fbedc22b3)

## Select the __`ENOCEANMQTT`__ device
![image](https://github.com/mak-gitdev/HA_enoceanmqtt/assets/73297795/aa4b7d7c-bcad-42b3-bb3b-7bad67c88ad4)

## Learn button
![image](https://github.com/mak-gitdev/HA_enoceanmqtt/assets/73297795/d80adbb7-847d-4830-ae33-a3a92aa66594)