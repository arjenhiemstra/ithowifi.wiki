# MQTT usage

MQTT is a standardised protocol for message exchange between systems using a publisher / subscriber model with a central broker. 
Most systems for home automation support MQTT and this makes it a great way to get sensor data and perform fan control.  

## MQTT control parameters

### Integration specifics
The examples given below apply to the standard MQTT usage. If you are using Domoticz, continue [here](https://github.com/arjenhiemstra/ithowifi/wiki/Domoticz).  

### CVE-unit
To control the unit via MQTT, the following key & values can be used in the JSON payload of the itho/cmd topic.  

| Key   |      Value      |  Description |
|----------|:-------------:|:------|
| username | max 20 chars long | Username as configured under "System settings" add-on menu|
| password | max 20 chars long | Password as configured under "System settings" add-on menu |
| speed |  0-255 | Speed range|
| timer |    0-65535   |   only effective with "command" or "speed" key/param present, could overrule timer value of timer1, timer2, timer3. Highest speed setting on the queue will be active for the duration of the timer.|
| vremote (or vremotecmd) | away, low, medium, high, timer1, timer2, timer3, join, leave, auto, autonight, cook30, cook60 | Sends a virtual remote command, see the [Web API](https://github.com/arjenhiemstra/ithowifi/wiki/Web-API). Select the remote with vremoteindex or vremotename |
| rfremotecmd | same commands | Sends the command with an RF remote (CC1101 module), select with rfremoteindex |
| rfsetpoint | 5-30 | Setpoint of an Itho Spider thermostat, select with rfremoteindex |
| clearqueue | true |   Clear all timers on the queue, scheduled to run after all other commands have been processed. Speed will fallback to last value before items got enqueued |
| command | low, medium, high, timer1, timer2, timer3, clearqueue | Resulting speed/timer settings are configurable. Value without timer sets the base/fallback speed of the fan. Timers will be queued on highest speed setting first for the duration of the timer. |

### non-CVE-unit
To control the unit via MQTT, the following key & values can be used in the JSON payload. 

| Key   |      Value      |  Description |
|----------|:-------------:|:------|
| vremote (or vremotecmd) | away, low, medium, high, timer1, timer2, timer3, join, leave, auto, autonight, cook30, cook60 | Sends a virtual remote command, select the remote with vremoteindex or vremotename |
| rfremotecmd | same commands | Sends the command with an RF remote (CC1101 module), select with rfremoteindex |
| clearqueue | true |   Clear all timers on the queue, scheduled to run after all other commands have been processed. Speed will fallback to last value before items got enqueued |
| outside_temp | temperature in degrees | WPU only. Sets outside temperature when no sensor is present. Refer to the WPU page for more information.

## MQTT topics and messages

### itho/cmd (Change device settings)
This topic is used to send commands to the add-on. A common use case is to have this integrated with home automation software like Home Assistant or Domoticz. The relevant commands vary between the non-CVE and CVE unit, see the above table for relevant options. 

Example to set speed to high: 
```Javascript
{
   "vremote":"high"
}
```

Example to set speed to high using an rf remote: 
```Javascript
{
   "rfremotecmd":"high"
}
```

Example to set speed for the CVE units to 150 for 15 minutes:
```Javascript
{
   "speed":150,
   "timer":15
}
```

Set the WPU outside temp to 4.75 degrees:
```Javascript
{
   "outside_temp": 4.75
}
```

## Reading data from the add-on

### itho/remotesinfo (Read remotes info)
Each remote shows up with the name as a key field and the value is a dictionary of attributes with e.g. CO2 and lastcmd. 

Example:
```Javascript
{
   "livingroom":{
     "lastcmd":0,"co2":671
   },
   "bedroom":{
      "lastcmd":0,"co2":482
   }
}
```



### itho/lastcmd (Read last command)
This shows the last issued command and its source. 

```Javascript
{
"source":"web interface",
"command":"speed:120",
"timestamp":1634333790
}

```

### itho/ithostatus (Read Itho status)

This topic returns a dictionary object with a key and value pair for each entry shown on the Itho status page. The keys depend on the Itho device; with "Normalize keys" on (System settings) they are lowercase without spaces.

Example (HRU ECO 350, shortened):
```Javascript
{
    "Requested fanspeed (%)": 0.5,
    "Balance (%)": 0,
    "Supply fan (RPM)": 2205,
    "Supply fan actual (RPM)": 2219,
    "Exhaust fan (RPM)": 1472,
    "Exhaust fan actual (RPM)": 1474,
    "Supply temp (°C)": 17.39,
    "Exhaust temp (°C)": 14.05,
    "Status": 0,
    "Room temp (°C)": 17.39,
    "Outdoor temp (°C)": 14.05,
    "Bypass position": 0,
    "Global fault code": 0,
    "Actual Mode": 2,
    "Highest received CO2 value (Ppm)": 704,
    "Highest received RH value (%RH)": 239,
    "Air Quality (%)": 100
}
```

### itho/deviceinfo
Detected Itho device type, firmware versions and add-on information.

### itho/state and itho/lwt
`state` carries the current PWM2I2C speed (0-255, CVE and HRU ECO 200 only); `lwt` is `online` or `offline`.

### Home Assistant discovery
With "Home Assistant MQTT Discovery" on, the add-on publishes a device based discovery message for all supported devices (CVE, non-CVE, WPU, AutoTemp), the remotes and the firmware update entity. Select the entities on the HA discovery page.