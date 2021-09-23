Dutch post https://gathering.tweakers.net/forum/list_message/66023320#66023320

it uses the plugin https://www.npmjs.com/package/homebridge-http-switch

```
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
