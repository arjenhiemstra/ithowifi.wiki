# HTTP Web API

There are two HTTP APIs:

* **REST API v2** at `http://[hostname or IP]/api/v2/` with proper HTTP methods and JSON bodies, for example `GET /api/v2/speed`, `POST /api/v2/command` with body `{"command":"low"}` or `{"speed":150,"timer":15}`, `POST /api/v2/rfremote/setpoint`. The add-on serves an interactive explorer (Swagger UI) on its API page and the OpenAPI specification at `/api/openapi.json`. The [Home Assistant integration](https://github.com/arjenhiemstra/ithowifi-ha-integration) and the Homey app use this API.
* The classic **api.html** interface described below. All keys below are also accepted as JSON keys on the MQTT command topic.

A simple HTTP API is available at the following URL: http://[hostname or IP]/api.html
It is not a REST based API, so reading values and settings parameters should be a GET (Browser default) with parameters being passed in the request URI.  

The request should be formatted as follows:   
http://[hostname or IP]/api.html?[param]=[value]

Unless specified otherwise:
A successful command will return 'OK', an unsuccessful command will return 'NOK'.  
String params/values are supplied without quote marks.  
Values outside specified values/ranges will be ignored or 0 in case of an overflow. 

## Available API parameters

| Key   |      Value      |  Description |
|----------|:-------------|:------|
| vremotecmd | away, low, medium, high, timer1, timer2, timer3, join, leave, auto, autonight, cook30, cook60 | These commands emulate a normal physical remote, available commands depend on type of remote configured to emulate. For these commands to work, the virtual remote needs to be activated and joined with the itho unit first. If the "vremoteindex" or "vremotename" key is not present, the first virtual remote will be used. |
| vremoteindex | 0-19 | The vremoteindex key/value enables the selection of a specific virtual remote if more than 1 virtual remote is configured. The index can be found on the "Virtual remotes" page. If both "vremoteindex" and "vremotename" are provided, "vremotename" will be used. |
| vremotename | name | The vremotename key/value selects a specific virtual remote based on the name configured. The name can be configured through the "Virtual remotes" page. If more than one remote exists with the same name, the name match with the lowest index number will be used. |
| username | string | max 20 chars long |
| password | string | max 20 chars long |
| clearqueue | true | Clear all timers on the queue, scheduled to run after all other commands have been processed. Speed will fallback to last value before items got enqueued |
|get|ithostatus|Returns JSON with all available sensor data, status data and system information. Available keys depend on itho device and firmware version|
|get| remotesinfo|Returns JSON with all configured remotes where key=remote name, value is JSON with all received capabilities of the remote. Depending on make and model this can be the last command, temperature, humidity, battery and/or co2 levels.|
| getsetting| 0-255 | Returns a JSON object containing the result of the API call. If successful it contains a data object with the current, minimum and maximum value of the given setting, using its index. If the setting index is invalid, the data object contains a key failreason. |
| speed |  0-255 | Speed without a timer will reset the queue (different behaviour configurable) and set a new base/fallback speed. For MQTT; sending only the value instead of a JSON key/value pair also works for single commands. Only works on itho devices that support the PWM2I2C protocol|
| timer |    0-65535 | Only effective with "command" or "speed" key/param present, could overrule timer value of timer1, timer2, timer3. Highest speed setting on the queue will be active for the duration of the timer. Only works on itho devices that support the PWM2I2C protocol|
| command | low, medium, high, timer1, timer2, timer3, clearqueue | Resulting speed/timer settings are configurable. Value without timer sets the base/fallback speed of the fan. Timers will be queued on highest speed setting first for the duration of the timer. |
|get|currentspeed|Returns current speed in 0..255 range as set by the PWM2I2C protocol|
|get|lastcmd|Returns JSON with the last received command and its source|
|get|queue|Returns JSON with the current command queue (ithoSpeed, ithoOldSpeed, fallBackSpeed)|
|get|deviceinfo|Returns JSON with the detected Itho device type and versions|
| percentage | 0-100 | Fan speed as percentage. Maps to RF ventilation demand for RF CO2 devices or to PWM2I2C speed for CVE/HRU ECO 200 |
| fandemand | 0-200 | Ventilation demand. Maps to RF demand for RF CO2 devices or to PWM2I2C speed for CVE/HRU ECO 200 |
| outside_temp | temperature | WPU only: sends an outside temperature to the WPU. Optional keys temporary_outside_temp and valid_until (epoch). See the [WPU page](https://github.com/arjenhiemstra/ithowifi/wiki/Itho-WPU-Heat-pump-support) |
|**Commands only for devices with CC1101 module**|
| rfremotecmd | away, low, medium, high, timer1, timer2, timer3, join, leave, auto, autonight, cook30, cook60 | These commands emulate a normal physical remote using the CC1101 module and a RF signal, available commands depend on type of remote configured to emulate. For these commands to work, the rf remote needs to be joined with the itho unit first. This can be done with a physical remote or with the RF remote buttons on the RF devices page. If the "rfremoteindex" key is not present, the first RF remote will be used. |
| rfremoteindex | 0-19|The rfremoteindex key/value enables the selection of a specific RF remote if more than 1 RF remote is configured. The index can be found on the "RF devices" page.|
| rfco2 | ppm | Sends a CO2 value over RF. The RF remote at rfremoteindex (default 0) must be of type "RFT CO2". Emulates a CO2 sensor towards the Itho unit |
| rfdemand | 0-200 | Sends a ventilation demand over RF (0 = minimum, 200 = 100%). The RF remote must be of type "RFT CO2" or "RFT RV" |
| rfzone | 0-255 | Zone number for rfdemand (default 0), only for multi-zone setups |
| rfsetpoint | 5-30 | Sets the heating setpoint (°C, 0.5 steps) of an Itho Spider thermostat found with the Spider wizard on the "RF devices" page; select it with rfremoteindex. A Spider only listens now and then, so it can take a few minutes |
|get|rfstatus|Returns JSON with the measurement data received over RF (fan status messages). Optional name or id parameter selects one source, e.g. get=rfstatus&name=Bathroom|
|**API Commands below this line can change the settings of your Itho Daalderop unit, and this may affect its behaviour (i.e. turn it to a non working state). Only use this part of the API if you know what you're doing and are certain it won't damage your unit.**|
| setsetting |0-255||
| value | any number | |
| || Comments: Sets the current value of a setting using its index. The value must be specified in the "value" parameter. The new value must be within the minimum and maximum of the setting. <br> Returns a JSON object containing the result of the API call. If successful it contains a data object with the current, previous, minimum and maximum value of the given setting, using its index. If the setting index or value is invalid, the data object contains a key failreason. <br> Example: http://192.168.4.1/api.html?setsetting=4&value=10|

## Examples
Replace 192.168.4.1 with your actual IP

1) Set mode to medium (CVE only).  
http://192.168.4.1/api.html?command=medium  

2) Set speed to 150 for 15 minutes (CVE only)  
http://192.168.4.1/api.html?speed=150&timer=15

3) Send timer2 command with virtual remote on index 3 (CVE and non-CVE).  
http://192.168.4.1/api.html?vremotecmd=timer2&vremoteindex=3

4) Send timer2 command with virtual remote on index 0 and provide username itho and password 'mysecret'.  
http://192.168.4.1/api.html?vremotecmd=timer1&username=itho&password=mysecret

5) Get current speed (CVE only)    
http://192.168.4.1/api.html?get=currentspeed

