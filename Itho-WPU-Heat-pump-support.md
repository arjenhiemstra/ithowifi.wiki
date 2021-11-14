## Status
This is still in beta and descriptions are subject to change

## Requirements
1) A supported Itho heat pump, e.g. WPU 5G
2) Non-CVE add-on
3) Latest firmware for add-on

## Functionality: 
### Supported
1) View total kWh until now per action
2) View current status for each parameter

### Unsupported
For now:
1) Read settings
2) Write settings

## Home assistant integration
Example config for sensors measuring pressure, temperature, status and kWh. 

```YAML

  - platform: mqtt
    name: Itho WPU CV Pressure
    state_topic: "itho/ithostatus"
    value_template: "{{ value_json['CV pressure'] }}"
    unique_id: "itho_wpu_bar"
    state_class: "measurement"
    device_class: "pressure"
    unit_of_measurement: "bar"

  - platform: mqtt
    name: Itho WPU Flow rate (l/h)
    state_topic: "itho/ithostatus"
    value_template: "{{ value_json['flow sensor'] }}"
    unique_id: "itho_wpu_flowrate"
    state_class: "measurement"

  - platform: mqtt
    name: Itho WPU CV Return
    state_topic: "itho/ithostatus"
    value_template: "{{ value_json['CV return temp'] }}"
    unique_id: "itho_wpu_cv_return"
    state_class: "measurement"
    device_class: "temperature"
    unit_of_measurement: "°C"

  - platform: mqtt
    name: Itho WPU Status
    state_topic: "itho/ithostatus"
    value_template:  >
          {% set st = value_json.status| int %}
          {% if st == 0 %}
          init
          {% elif st == 1 %}
          off
          {% elif st == 2 %}
          cv
          {% elif st == 3 %}
          boiler
          {% elif st == 4 %}
          cooling
          {% elif st == 5 %}
          venting  
          {% endif %}
    unique_id: "itho_wpu_status"

  - platform: mqtt
    name: Itho WPU Boiler temp
    state_topic: "itho/ithostatus"
    value_template: "{{ value_json['boiler temp below'] }}"
    unique_id: "itho_wpu_boiler_temp"
    state_class: "measurement"
    device_class: "temperature"
    unit_of_measurement: "°C"
  
  - platform: mqtt
    name: Itho WPU CV Supply
    state_topic: "itho/ithostatus"
    value_template: "{{ value_json['CV supply temp'] }}"
    unique_id: "itho_wpu_cv_supply"
    state_class: "measurement"
    device_class: "temperature"
    unit_of_measurement: "°C"

  - platform: mqtt
    name: Itho WPU Requested temp
    state_topic: "itho/ithostatus"
    value_template: "{{ value_json['gevr room temp'] }}"
    unique_id: "itho_wpu_cv_req_temp"
    state_class: "measurement"
    device_class: "temperature"
    unit_of_measurement: "°C"

  - platform: mqtt
    name: Itho WPU Temp from source
    state_topic: "itho/ithostatus"
    value_template: "{{ value_json['temp from source'] }}"
    unique_id: "itho_wpu_temp_from_source"
    state_class: "measurement"
    device_class: "temperature"
    unit_of_measurement: "°C"

  - platform: mqtt
    name: Itho WPU Temp to source
    state_topic: "itho/ithostatus"
    value_template: "{{ value_json['temp to source'] }}"
    unique_id: "itho_wpu_temp_to_source"
    state_class: "measurement"
    device_class: "temperature"
    unit_of_measurement: "°C"
    
  - platform: mqtt
    name: Itho WPU Total Power Used
    state_topic: "itho/ithostatus"
    value_template: >
      {{ value_json['E-consumption during standby']| float + value_json['E-consumption during DHW']| float + value_json['E-consumption during heating']| float + value_json['E-consumption during cooling']| float }}
    unique_id: "itho_wpu_total_energy"
    state_class: "total"
    device_class: "energy"
    unit_of_measurement: "kWh"
  
  - platform: mqtt
    name: Itho WPU Current Room temp
    state_topic: "itho/ithostatus"
    value_template: "{{ value_json['room temp'] }}"
    unique_id: "itho_wpu_roomtemp"
    state_class: "measurement"
    device_class: "temperature"
    unit_of_measurement: "°C"
```
