This page gives update on the work ([as requested :blush:](https://github.com/mak-gitdev/HA_enoceanmqtt/discussions/14#discussioncomment-4219110))

## To Do List
- Add support for EEP:
  - A5-20-04
  - A5-38-08
  - A5-20-01
  - A5-08-[01-...-03]
  - A5-13-01 (ID 2-...-6)
  - A5-13-[02-...-06]
  - A5-14-0A
  - A5-10-06
  - D2-01-0E
- Add support for virtual devices from HA (HA to act as one or more virtual devices, typically a rocker switch such as F6-02-01)
- Code reorganization to support all Eltako and non-standard EEP devices.
- Add timestamp attribute to received EnOcean messages
- Add measurement control for D2-01 devices with measurement support.

## Done

### 2023/01/10

A docker image is now available so that you can now use HA_enoceanmqtt directly in Home Assistant as an addon, or standalone as an install on a Linux system or as a docker container (typically for those using Home Assistant container).

Depending on your architecture, you can now use:
```
docker pull makgitdev/ha_enoceanmqtt_dev-amd64
```
or
```
docker pull makgitdev/ha_enoceanmqtt_dev-aarch64
```
or
```
docker pull makgitdev/ha_enoceanmqtt_dev-armhf
```

Then:
- Mount the `/config` volume and your enocean device.
- Adapt the [enoceanmqtt.conf.sample](https://github.com/mak-gitdev/HA_enoceanmqtt/blob/14f03549537562a1f1f067f6844ce4b2947ddd31/standalone/enoceanmqtt.conf.sample) file in the `/config` folder to set parameters as well as devices to manage.

The volume mount has to point to -v /local/path/to/configfile:/config.
Or pass a docker volume created using the `docker volume create` command.

Example docker command:
```
sudo docker run --device=/dev/enocean -v my_docker_volume:/config makgitdev/ha_enoceanmqtt_dev-aarch64
```
You can add `--debug` to enable debug messages.

### 2022/12/31
- **Move addon to a new repository. See [HA_enoceanmqtt-addon](https://github.com/mak-gitdev/HA_enoceanmqtt-addon) to see [how to migrate to the new addon repository](https://github.com/mak-gitdev/HA_enoceanmqtt-addon#migration-from-the-old-addon-repository).**
- Release dev version 0.1.23:
  - Rename not rounded entities `xx_temperature` and `xx_humidity` from A5-04-XX devices to `t_raw` and `h_raw`. These new entities are also disable by default.
  - Add support for:
    - A5-02-[01-...-0B]
    - A5-02-[10-...-1B]
    - A5-02-20
    - A5-02-30
    - A5-06-[01-...-02]
    - A5-07-[01-...-03]
    - A5-13-01 (ID 1)
    - D2-03-0A
  - Remove addon from repository
  - Remove °F entities from A5-04-[01-...-04] devices as HA seems to convert automatically °C to °F and vice-versa
  - Fix status entity for A5-04-[01-...-04]  devices.

### 2022/11/25
- Creation of develop branch to test bugfix and new features.

- Creation of a new addon tracking the development branch. You may want to use this one for latest features and bugfixes.
![image](https://user-images.githubusercontent.com/73297795/204041478-879ea44e-4b82-486f-8b53-a554814437e5.png)

- Latest script version may fix issue #10 (waiting for confirmation).

- Add support for A5-04-[01-...-04] devices as requested in #12 and #4 

- EnOcean Base ID now reported in the MQTT integration on ENOCEANMQTT device
![image](https://user-images.githubusercontent.com/73297795/204040628-564485ed-d363-492f-90bf-f1e6be9a54b4.png)