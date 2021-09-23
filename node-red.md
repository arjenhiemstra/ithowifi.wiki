# remember sending commands can only be done on "standard" or "medium" setting
Import the node-red flow  

If mqtt on the unit is setup correctly you can listen with the flowing flow to the messages 
You need to have configured/setup node red to listen to your mqtt server 

ps you can also user "itho/#" # is the wildcard for mqtt traffic 

You get 2 nodes with flow down below that each listen to "state" and "sensor" 


```javascript 
[
    {
        "id": "26a4fac610847e53",
        "type": "tab",
        "label": "ITHO Daalderop HVAC",
        "disabled": false,
        "info": "created for the nrg-addon"
    },
    {
        "id": "41bbb41dd8645b46",
        "type": "mqtt in",
        "z": "26a4fac610847e53",
        "name": "sensor-output",
        "topic": "Itho/sensor",
        "qos": "2",
        "datatype": "auto",
        "broker": "ff2de987.5f8a68",
        "nl": false,
        "rap": true,
        "rh": 0,
        "x": 410,
        "y": 120,
        "wires": [
            [
                "81c664d72f0c4396"
            ]
        ]
    },
    {
        "id": "81c664d72f0c4396",
        "type": "debug",
        "z": "26a4fac610847e53",
        "name": "debug-sensor-output",
        "active": false,
        "tosidebar": true,
        "console": false,
        "tostatus": false,
        "complete": "false",
        "statusVal": "",
        "statusType": "auto",
        "x": 620,
        "y": 120,
        "wires": []
    },
    {
        "id": "e755a4408c62afc9",
        "type": "mqtt in",
        "z": "26a4fac610847e53",
        "name": "state-output",
        "topic": "Itho/state",
        "qos": "2",
        "datatype": "auto",
        "broker": "ff2de987.5f8a68",
        "nl": false,
        "rap": true,
        "rh": 0,
        "x": 390,
        "y": 180,
        "wires": [
            [
                "4f36ddf10333eba7"
            ]
        ]
    },
    {
        "id": "4f36ddf10333eba7",
        "type": "debug",
        "z": "26a4fac610847e53",
        "name": "debug-state-output",
        "active": false,
        "tosidebar": true,
        "console": false,
        "tostatus": false,
        "complete": "false",
        "statusVal": "",
        "statusType": "auto",
        "x": 610,
        "y": 180,
        "wires": []
    },
    {
        "id": "ff2de987.5f8a68",
        "type": "mqtt-broker",
        "name": "",
        "broker": "localhost",
        "port": "1883",
        "clientid": "",
        "usetls": false,
        "protocolVersion": "4",
        "keepalive": "60",
        "cleansession": true,
        "birthTopic": "",
        "birthQos": "0",
        "birthPayload": "",
        "birthMsg": {},
        "closeTopic": "",
        "closeQos": "0",
        "closePayload": "",
        "closeMsg": {},
        "willTopic": "",
        "willQos": "0",
        "willPayload": "",
        "willMsg": {},
        "sessionExpiry": ""
    }
]
```
a function (node) contents to set values for node-red 

```javascript
var temp = msg.payload.temperature.value;
var humi = msg.payload.humidity.value;
var batt = msg.status.battery;
var idx = msg.payload.idx;

msg.payload = {}

// Humidity Status
if (humi < 31) {
    humistat = "2";
} else if (humi > 69) {
    humistat = "3";
} else if (humi > 34 && humi < 66 && temp > 21 && temp < 27) {
    humistat = "1";
} else {
    humistat = "0";
}

msg.payload.idx = idx;
msg.payload.nvalue = 0;
msg.payload.svalue = temp.toString()+";"+humi.toString()+";"+humistat;
if (typeof batt !== 'undefined' && batt !== null){
msg.payload.Battery = Math.round(batt/9*100);
}

return msg;
```
result 
`{"idx":10,"nvalue":0,"svalue":"13.1;74;3","Battery":100}`