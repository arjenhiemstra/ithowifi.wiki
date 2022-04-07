# Homebridge configuration

To integrate with Apple HomeKit use one of the following options:
1. MQTT based speed control
2. HTTP Switch based control limited to on/off

## 1. MQTT based speed control

### Pre-requisites
* Homebridge configured
* MQTT server running (either on Homebridge or elsewhere)
* Homebridge MQTT-Thing plug-in [NPM package](https://www.npmjs.com/package/homebridge-mqttthing)

### Configuration

Example configuration for CVE units and HRU200 only.

```JavaScript
{
    "type": "fan",
    "name": "Itho fan",
    "logMqtt": true,
    "accessory": "mqttthing",
    "topics": {
        "getOn": "itho/state",
        "setRotationSpeed": {
            "topic": "itho/cmd",
            "apply": "return (Math.round(message*2.54))"
        },
        "getRotationSpeed": {
            "topic": "itho/state",
            "apply": "return (Math.round(message/2.54))"
        }
    },
    "onValue": "20",
    "offValue": "0"
},
{
    "type": "humiditySensor",
    "name": "Itho Humidity",
    "accessory": "mqttthing",
    "topics": {
        "getCurrentRelativeHumidity": {
            "topic": "itho/ithostatus",
            "apply": "return JSON.parse(message).hum"
        }
    }
}
```


## 2. HTTP Switch based on/off control

### Pre-requisites
* Homebridge configured
* Homebridge HTTP Switch plug-in [NPM package](https://www.npmjs.com/package/homebridge-http-switch)

### Configuration

Example configuration for CVE units only. Replace 192.168.x.x with the IP-address of the add-on. 
This allows switching between high and medium mode only. 

```JavaScript
{
   "accessory": "HTTP-SWITCH",
   "name": "Meta Itho Ventilatie",
   "switchType": "stateful",
   "pullInterval": "20000",
   "onUrl": "http://192.168.x.xxx/api.html?command=high",
   "offUrl": "http://192.168.x.xxx/api.html?command=medium",
   "statusUrl": "http://192.168.x.xxx/api.html?get=currentspeed",
   "statusPattern": "220"
}
```

## Discussion (Dutch)
See https://gathering.tweakers.net/forum/list_message/66023320#66023320

