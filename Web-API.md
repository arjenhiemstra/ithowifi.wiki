# HTTP Web API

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
| speed |  0-254 | Speed range|
| timer |    0-65535 | Only effective with "command" or "speed" key/param present, could overrule timer value of timer1, timer2, timer3. Highest speed setting on the queue will be active for the duration of the timer.|
| vremote | low, medium, high, timer1, timer2, timer3, join, leave | Send a command using the virtual remote.  |
| command | low, medium, high, timer1, timer2, timer3 | Resulting speed/timer settings are configurable. Value without timer sets the base/fallback speed of the fan. Timers will be queued on highest speed setting first for the duration of the timer. |
|get|currentspeed|Returns current speed in 0..254 range|
|get|ithostatus|Returns Itho status attributes|
|get| remotesinfo|Returns remotes info|

## Examples
Replace 192.168.4.1 with your actual IP

1) Set mode to medium (CVE and non-CVE).  
http://192.168.4.1/api.html?command=medium  

2) Set speed to 150 for 15 minutes (CVE only)  
http://192.168.4.1/api.html?speed=150&timer=15

3) Set virtual remote to timer2 (CVE and non-CVE).  
http://192.168.4.1/api.html?vremote=timer2

4) Set virtual remote to timer1 and provide username itho and password 'mysecret'.  
http://192.168.4.1/api.html?vremote=timer1&username=itho&password=mysecret

5) Get current speed (CVE only)    
http://192.168.4.1/api.html?get=currentspeed

