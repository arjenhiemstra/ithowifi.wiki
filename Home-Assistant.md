* 
* mqtt home assistant setup 

# be-aware of the "medium" setting needs to be enabled (see main setup) 

to get this: 
![picture of configured home assistant entity card][Imgur](https://i.imgur.com/g7GMRpv.png)

# mqtt home assistant setup 
**tested on HASS 2021.9.7**
change <unit> and <unit2> to a name (no spaces) these can be the same or different
change <description> to a description you would like (no spaces) 

_recommendation is to copy paste the **all** yaml code to a editor and use a replace <unit> with your desired name to before copy and paste into the correct locations to keep the consistancy _


configuration.yaml
 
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

you can put the following in a seperate automation.yml or add the correct (2x spaces/spacinging) for directly into configuration.yml 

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

the entity card yaml for Loveace 

```yaml
type: entities
entities:
  - entity: sensor.itho_status_<unit2>_fan
  - entity: input_number.itho<unit>_fan
  - entity: sensor.itho_<unit2>_temperature
  - entity: sensor.itho_<unit2>_humidity
```
***
when showering (rising humidity) increase fan speed 

```javascript 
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
