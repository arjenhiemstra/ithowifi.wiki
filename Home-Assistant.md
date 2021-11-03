# Integration with Home Assistant using MQTT 

## Objective
The objective is of set up is to control the CVE fan within Home Assistant and show relevant sensors. 
An example of the CVE unit with humidity and other sensors looks like this:  
![Picture of configured Home Assistant entity card](https://i.imgur.com/g7GMRpv.png)

## Pre-requisite
1) The "medium" setting needs to be enabled (see main setup) 
2) MQTT broker must be running and reachable by the add-on
3) MQTT must be activated in Home Assistant. 
3) MQTT must be activated in "MQTT" page on the Web interface
Recommendation is to leave all MQTT defaults as-is and only enter IP-address, username & password. 
Username and password must match the one used for Home Assistant and created via mosquitto_passwd.

Note: MQTT brokers can run without credentials but it's recommended as best practise to secure it. 

### MQTT enabling in Home Assistant
1) Install a broker (e.g. mosquitto) [manually](https://randomnerdtutorials.com/how-to-install-mosquitto-broker-on-raspberry-pi/) or via [Home Assistant Add-ons](https://github.com/home-assistant/addons/blob/master/mosquitto/README.md). 

2) Enable it in Home Assistant by adding the following to configuration.yaml
```YAML
# Example configuration.yaml entry which assumes MQTT_USERNAME and mysecretpassword are the credentials for the MQTT broker and created via mosquitto_passwd

mqtt:
  broker: "IP_ADDRESS_BROKER"
  username: "MQTT_USERNAME"
  password: !secret MQTT_PASSWORD
```

Create or edit secrets.yaml and add:
```YAML
MQTT_PASSWORD: mysecretpassword
```
3) Restart and verify that there is no connection error. 

## Auto-discovery
With MQTT discovery turned on, the add-on should show up under Configuration -> Devices.
Search for "Itho" and you should see 1 device. 
After clicking on it, you should see the fan registered as entity. 
Under "Device info" click on "MQTT Info" to see the received MQTT messages.  


## Examples

If you want to read the ithostatus MQTT messages, consider using these examples. 

### MQTT home assistant setup for CO2 sensor (via Itho remote)
If you have a remote that also shows the CO2 level, this can be visualised in Home Assistant. 
```yaml
 - platform: mqtt
    name: Itho <unit> CO2
    state_topic: "itho/remotesinfo"
    value_template: "{{ value_json.<unit>.co2 }}"
    device_class: "carbon_dioxide"
    unique_id: "itho_<unit>_co2"
```

Replace <unit> with the name given in the Add-on RF Remotes page. 

### MQTT home assistant setup for non-CVE Fan
For non-CVE (HRU etc) the device is always on. The only part via auto discovery for non-CVE is switch modes. 

To show the actual mode, you can create a sensor that reads the last command issued via the add-on. 
This is not reliable as the mode can be changed manually. 

```YAML
  - platform: mqtt
    name: Itho Actual mode
    state_topic: "itho/lastcmd"
    value_template: "{{ value_json.command }}"
    unique_id: itho_hru_actual_mode
```
Once added to Lovelace it shows the mode, e.g. medium or low. 

### MQTT home assistant setup for CVE Fan
**tested on Home Assistant 2021.9.7**
The examples below use placeholders. 
change <unit> and <unit2> to a name (no spaces) these can be the same or different
change <description> to a description you would like (no spaces) 

_Recommendation is to copy paste the **all** YAML code to a editor and replace <unit> with your actual unit name before copy and paste into the correct locations to keep the consistency _

configuration.yaml for CVE units
 
***
```yaml
input_number: 
  itho<unit>_fan:
    name: ITHO <description> Fan
    icon: mdi:fan
    initial: 1
    min: 0
    max: 254
    step: 1

sensor:
  - platform: mqtt
    name: "ITHO status <unit2> Fan"
    state_topic: "itho<unit>/state"
  - platform: mqtt
    name: "ITHO <unit2> Temperature "
    state_topic: "itho<unit>/sensor"
    unit_of_measurement: "°C"
    value_template: "{{ value_json.temp }}"
  - platform: mqtt
    name: "ITHO <unit2> Humidity"
    state_topic: "itho<unit>/sensor"
    unit_of_measurement: "%"
    value_template: "{{ value_json.hum }}"
```

***

```yaml
- alias: "Set fan slider itho<description>"
  trigger:
    platform: mqtt
    topic: 'itho<unit>/state'
  action:
    service: input_number.set_value
    data:
      entity_id: input_number.itho<unit>_fan
      value: "{{ trigger.payload }}"
- alias: "Fan slider itho<description> moved"
  trigger:
    platform: state
    entity_id: input_number.itho<unit>_fan
  condition:
    condition: template
    value_template: "{{ states('sensor.itho_status_<unit2>_fan') | int != states('input_number.itho<unit>_fan') | int }}"
  action:
    service: mqtt.publish
    data:
      topic: 'itho<unit>/cmd'
      retain: true
      payload: "{{ states('input_number.itho<unit>_fan') | int }}"
```

***

The entity card YAML for Loveace, this can be added via the UI already.  

```yaml
type: entities
entities:
  - entity: sensor.itho_status_<unit2>_fan
  - entity: input_number.itho<unit>_fan
  - entity: sensor.itho_<unit2>_temperature
  - entity: sensor.itho_<unit2>_humidity
```
***
When showering (rising humidity) increase fan speed 

```yaml
-----Bathroom humidity and increasing fan speed
- id: "fan up when showering"
  alias: fan UP when showering
  description: Bathroom humidity and increasing fan speed
  trigger:
    - platform: template   
      value_template: "{{ is_state_attr('fan.nrg_itho_2128_fan', 'hum', '50') }}"
      for: "00:10:00" # only triggers if humidity is >50% for 10 minutes or more
  condition: []
  action:
    - service: fan.set_speed
      target:
        entity_id: fan.nrg_itho_2128_fan
      data:
        speed: high
    - wait_template: ''
      timeout: '00:15:00' # trigger low speed after 15 minutes
      continue_on_timeout: true
    - service: fan.set_speed
      target:
        entity_id: fan.nrg_itho_2128_fan
      data:
        speed: low
  mode: single
```
*** 
To create a 3 button interface (scripts.yml) 
```yaml
#-----Mechanical ventilation presets
mv_preset_low:
  alias: MV preset low
  icon: mdi:fan-speed-1
  sequence:
    - service: fan.set_speed
      target:
        entity_id: fan.nrg_itho_2128_fan
      data:
        speed: low

mv_preset_medium:
  alias: MV preset medium
  icon: mdi:fan-speed-2
  sequence:
    - service: fan.set_speed
      target:
        entity_id: fan.nrg_itho_2128_fan
      data:
        speed: medium

mv_preset_high:
  alias: MV preset high
  icon: mdi:fan-speed-3
  sequence:
    - service: fan.set_speed
      target:
        entity_id: fan.nrg_itho_2128_fan
      data:
        speed: high
```
the lovalace part 
```yaml
            - title: Mechanische ventilatie
              type: entities
              entities:
                - entity: input_number.fan_itho_speed
                  name: Fan
                  icon: mdi:fan
                - entity: sensor.fan_itho_state
          
            - type: horizontal-stack
              cards:
                - type: button
                  show_name: false
                  show_state: false
                  icon_height: 75px
                  entity: script.mv_preset_low
                  tap_action:
                    action: call-service
                    service: script.turn_on
                    service_data:
                      entity_id: script.mv_preset_low

                - type: button
                  show_name: false
                  show_state: false
                  icon_height: 75px
                  entity: script.mv_preset_medium
                  tap_action:
                    action: call-service
                    service: script.turn_on
                    service_data:
                      entity_id: script.mv_preset_medium

                - type: button
                  show_name: false
                  show_state: false
                  icon_height: 75px
                  entity: script.mv_preset_high
                  tap_action:
                    action: call-service
                    service: script.turn_on
                    service_data:
                      entity_id: script.mv_preset_high
```
