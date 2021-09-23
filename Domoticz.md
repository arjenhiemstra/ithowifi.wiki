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