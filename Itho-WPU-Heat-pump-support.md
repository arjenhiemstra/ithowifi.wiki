## Status
This is still in beta and MQTT field names are subject to change. 

## Requirements
1) A supported Itho heat pump, e.g. WPU 5G 5.5kW.  
Other versions / prior generations may work but have not been tested yet. 
It seems 4th generation is giving some problems, t.b.c. 
2) Non-CVE add-on obtained from [NRG Watch](https://www.nrgwatch.nl/product/itho-non-cve-wifi-module/)
3) Latest firmware for add-on [here](https://github.com/arjenhiemstra/ithowifi/issues/49) and look for most recent firmware.  
Do not rely yet on the built-in updater as the WPU firmware is still **experimental** and not officially released

### Installation
1) Connect the non-CVE add-on via a straight UTP cable (e.g. CAT5E/CAT6) to the black service socket on the head-pump.  
Do not connect a UTP cable from the WPU unit to your laptop! 
2) Perform further configuration via the web page of the add-on: join existing WiFi network, MQTT as per non-CVE guide. 

## Functionality: 
### Supported
1) View total kWh until now per status.  
There is no total counter of kWh usage so the kWh counters have to be added up for correct reporting. 
2) View current status for each parameter
3) View device type / version (Under debug)
4) View (selection of) parameters. 
5) Experimental features (see below)

### Unsupported
For now: 
1) Control of temperature and heating preference   
Use the existing Itho Spider for this or current thermostat. 
2) Anything related to fan speed on the add-on web page. 

## Home assistant integration
Example config for sensors measuring pressure, temperature in boiler, room, CV supply and return temp, status, boiler mode (e.g. Eco / Comfort) and kWh total to date. 
It is possible to calculate via Home Assistant the daily kWh usage.   
The WPU Power Used sensor can be used with the Energy dashboard too. Adjust sensors to meet your own requirements. 

The below works with the current 2.3.5 version

```YAML
mqtt:
  broker: core-mosquitto
  sensor:
    - name: "Itho WPU CV Pressure"
      state_topic: "itho/ithostatus"
      value_template: "{{ value_json['CV pressure (Bar)'] }}"
      unique_id: "itho_wpu_bar"
      state_class: "measurement"
      device_class: "pressure"
      unit_of_measurement: "bar"

    - name: "Itho WPU Flow rate (l/h)"
      state_topic: "itho/ithostatus"
      value_template: "{{ value_json['Flow sensor (lt_hr)'] }}"
      unique_id: "itho_wpu_flowrate"
      state_class: "measurement"

    - name: "Itho WPU CV Return"
      state_topic: "itho/ithostatus"
      value_template: "{{ value_json['CV return temp (°C)'] }}"
      unique_id: "itho_wpu_cv_return"
      state_class: "measurement"
      device_class: "temperature"
      unit_of_measurement: "°C"

    - name: "Itho WPU Status"
      state_topic: "itho/ithostatus"
      value_template:  >
          {% set st = value_json.Status| int %}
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

    - name: "Itho WPU Boiler temp"
      state_topic: "itho/ithostatus"
      value_template: "{{ value_json['Boiler temp up (°C)'] }}"
      unique_id: "itho_wpu_boiler_temp"
      state_class: "measurement"
      device_class: "temperature"
      unit_of_measurement: "°C"
  
    - name: "Itho WPU CV Supply"
      state_topic: "itho/ithostatus"
      value_template: "{{ value_json['CV supply temp (°C)'] }}"
      unique_id: "itho_wpu_cv_supply"
      state_class: "measurement"
      device_class: "temperature"
      unit_of_measurement: "°C"

    - name: "Itho WPU Requested temp"
      state_topic: "itho/ithostatus"
      value_template: "{{ value_json['Requested room temp (°Csp)'] }}"
      unique_id: "itho_wpu_cv_req_temp"
      state_class: "measurement"
      device_class: "temperature"
      unit_of_measurement: "°C"

    - name: "Itho WPU Temp from source"
      state_topic: "itho/ithostatus"
      value_template: "{{ value_json['Temp from source (°C)'] }}"
      unique_id: "itho_wpu_temp_from_source"
      state_class: "measurement"
      device_class: "temperature"
      unit_of_measurement: "°C"

    - name: "Itho WPU Temp to source"
      state_topic: "itho/ithostatus"
      value_template: "{{ value_json['Temp to source (°C)'] }}"
      unique_id: "itho_wpu_temp_to_source"
      state_class: "measurement"
      device_class: "temperature"
      unit_of_measurement: "°C"
    
    - name: "Itho WPU Total Power Used"
      state_topic: "itho/ithostatus"
      value_template: >
        {% if is_number(value_json['E-consumption during stand-by (kWh)']) %}
        {{ (value_json['E-consumption during stand-by (kWh)']| float + value_json['E-consumption during DHW (kWh)']| float + value_json['E-consumption during heating (kWh)']| float + value_json['E-consumption during cooling (kWh)']| float) | float }}
        {% else %}
        None
        mqtt{% endif %}
      unique_id: "itho_wpu_total_energy"
      state_class: "total"
      device_class: "energy"
      unit_of_measurement: "kWh"
  
    - name: "Itho WPU Current Room temp"
      state_topic: "itho/ithostatus"
      value_template: "{{ value_json['Room temp (°C)'] }}"
      unique_id: "itho_wpu_roomtemp"
      state_class: "measurement"
      device_class: "temperature"
      unit_of_measurement: "°C"

    - name: "Itho WPU CV pump percent"
      state_topic: "itho/ithostatus"
      value_template: "{{ value_json['Cv pump (%)'] }}"
      unique_id: "itho_wpu_cv_pump"
      state_class: "measurement"
      unit_of_measurement: '%'

    - name: "Itho WPU Source pump percent"
      state_topic: "itho/ithostatus"
      value_template: "{{ value_json['Well pump (%)'] }}"
      unique_id: "itho_wpu_well_pump"
      state_class: "measurement"
      unit_of_measurement: '%'

    - name: "Itho WPU Thermostat mode"
      state_topic: "itho/ithostatus"
      value_template: >
          {% if value_json['ECO selected on thermostat']  == 1 %}Eco{% endif %}
          {% if value_json['Comfort selected on thermostat'] == 1 %}Comfort{% endif %}
          {% if value_json['Boiler boost from thermostat'] == 1 %}Boost{% endif %}
          {% if value_json['Venting from thermostat']  == 1 %}Venting{% endif %}
          {% if value_json['Tariff low from thermostat'] == 1 %}Low{% endif %}
          {% if value_json['Boiler blocked from thermostat'] == 1 %}Off{% endif %}
      unique_id: "itho_wpu_thermostat_mode"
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

# Experimental features:

## Outside temperature

The WPU can recieve outside temperature information from a monitoring service, when no sensor is present. We can set the outside temp in the WPU by spoofing this i2c command (i2c message class `CE30`). The WPU main Spider will transmit this outdoor temperature to paired Autotemp units.

Outside temperature can be set in de Debug menu using the CE30 button and via MQTT.
Example MQTT command (topic: itho/cmd)
```javascript
{
   "outside_temp": 12
}
```
Optionally one can set a temporary temperature that will be valid until the specified unix timestamp. After the timestamp, the temperature will fall back to the specified outside temp.
```javascript
{
   "outside_temp": 4
   "temporary_outside_temp": 10
   "valid_until": 1677936000
}
```
This will set the outside temp to 10 degrees until timestamp `1677936000`. After that timestamp the outside temp will remain at 4 degrees.

Behaviour of the outside temperature / outdoor sensor is controlled by the setting "Outdoor sensor" (usually setting number 8):
* For WPU firmware below version 35, set setting "Outdoor sensor" to `2`.
* For WPU firmware from version 35 and up this setting can be left at the default `0`.
* When this setting is at `1`, the connected outdoor sensor will be read and CE30 commands will be ignored.