# remember only when the unit is in "standard" or "medium" mode your domotics server can control the add-on

To add the nrg-itho-addon to the Domoticz server you need to 
- setup MQTT (find a guide for domoticz) and make sure it works, when in doubt use node-red 


oke mqtt works lets go do the add process 
- add a virtual (mqtt) sensor  via the hardware setup in domoticz you need 2 note the IDX for both 
> - fan speed --> switch --> dimmer  (in mqtt: itho/state) 
> - temperature / humidity  (in mqtt: itho/sensor)  only applicable if you of course have the sensor enabled 
- then goto the add-on webpage 
- and select on the left menu "mqtt" 
- enable domoticz option 
- fill in the idx 

***
FYI You can use node red to transform data from the Itho-add on to domoticz 
Listen to "itho/sensor" (mqtt in) outputs <br>
`{"temp":24.9,"hum":43.0}` <br>
Then transform to <br>
'{"idx":<idx-number>,"svalue":"24,9"}` <br>
What you can send to mqtt (mqtt out)node what connects to domoticz in 

```javascript
output = '{"idx":79,"svalue":"'+ msg.payload.temp +'"}'
msg.payload = output
return msg;
```
*** 
dzvents code 
```
return
{
    on =
    {
        timer = {'every 1 minutes'}
    },
    data =
    {
        previousHumidity = { initial = 100 },
        douchen = { initial = false },
        oldLevel = { initial = 30 },
        target_hum = { initial = 50 }
    },
    execute = function(domoticz)
        local sensor = domoticz.devices(XX)
        local setting = domoticz.devices(YY) 
        if ((sensor.humidity - domoticz.data.previousHumidity) >= 2) or (sensor.humidity >= 75) then
            if not domoticz.data.douchen then
                -- there was a significant rise
                domoticz.data.douchen = true
                domoticz.data.target_hum = domoticz.data.previousHumidity + 1
                domoticz.data.oldLevel = setting.level
                setting.dimTo(100)
                domoticz.log("Douche mode detected, target_hum=" .. domoticz.data.target_hum .. "%, old level: " .. domoticz.data.oldLevel .. "%", domoticz.LOG_INFO);
            end
        elseif domoticz.data.douchen and sensor.humidity <= domoticz.data.target_hum then
            domoticz.log("Douche mode ended, current level " .. setting.level .. " restoring to " .. domoticz.data.oldLevel .. " if less than current", domoticz.LOG_INFO);
            if ( setting.level > domoticz.data.oldLevel ) then
                setting.dimTo(domoticz.data.oldLevel)
            end
            domoticz.data.douchen = false
        end
        -- store current value for next cycle
        domoticz.data.previousHumidity = sensor.humidity
    end
}
```