This page covers the integration via MQTT to Homey
(more translations to follow)

## Requirements
**1. Working MQTT integration**  
app mqtt broker (or external broker service in the cloud)  
app mqtt client

**2. Virtual device creation**  
A virtual device should be created using the virtual devices app from the Homey store. It has to be configured as on/off. 
This one is referred to as "itho" in the subsequent flows. 

## Connect commands to a virtual device

De eerste 2 zijn om de commando’s te koppelen aan een virtueel device met aan/uit mogelijkheid en deze status ook weer te geven aan de button in homey. dit is eigelijk de basis en maakt andere koppelingen simpeler.

https://homey.app/en-us/flow/LTEyvl/   
Shared Flow | Homey 1   

https://homey.app/en-us/flow/yB9zvl/   
Shared Flow | Homey 1   

### Examples by Pierre Vissers

1. Set ventilation to high based on Aquara humidity sensor.  
https://homey.app/en-us/flow/R_dzvl/

2. Manual on/off button control in Homey app or timer based via homeydash using virtual device.  
https://homey.app/en-us/flow/v8izvl/

3. Eco setting at night with low speed and increase at first shower in the morning.  
https://homey.app/en-us/flow/WauEvl/



