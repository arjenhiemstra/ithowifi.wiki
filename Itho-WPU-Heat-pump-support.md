## Status
This is still in beta and descriptions are subject to change

## Requirements
1) A supported Itho heat pump, e.g. WPU 5G 5.5kW. 
Other versions may work but have not been tested yet. 
2) Non-CVE add-on obtained from [NRG Watch](https://www.nrgwatch.nl/product/itho-non-cve-wifi-module/)
3) Latest firmware for add-on
Do not rely yet on the built-in updater as the WPU firmware is still experimental

### Installation
1) Connect the non-CVE add-on via a straight UTP cable (e.g. CAT5E/CAT6) to the service socket on the head-pump
2) Perform further configuration via the web page of the add-on: join existing WiFi network, MQTT. 

## Functionality: 
### Supported
1) View total kWh until now per action
2) View current status for each parameter

### Unsupported
For now:
1) Read settings (min, max, current)
2) Write settings  
Changing settings can be dangerous and could damage the device.  
3) Control of temperature and heating preference   
Use the existing Itho Spider for this or current thermostat. 

## Home assistant integration
Example config for sensors measuring pressure, temperature in boiler, room, CV supply and return, status and kWh. 
It is possible to calculate via Home Assistant the daily kWh usage. 
The Power Used sensor can be used with the Energy dashboard too. 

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
    name: Itho WPU Requested room temp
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

To report on daily usage in kWh, configure the utility meter in configuration.yaml
```YAML
utility_meter:
  energy_wpu:
    source: sensor.itho_wpu_total_power_used
    cycle: daily
    name: Daily WPU power use
```

This is generated daily and it can take a day before the calculation is available. 