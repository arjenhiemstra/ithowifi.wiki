# The CO<sub>2</sub> Sensors 

## Itho RTF CO<sub>2</sub>  sensor 
Integrates directly with the Itho unit and controls the unit:  
https://www.ventilatieland.nl/artikel/25035/itho-daalderop-rft-co2-sensor-opbouw-met-bediening-230-volt-04-00045.html

For pairing this external sensor to the Itho unit see the manual https://ithodaalderop.compano.com/Data/Environments/000001/Attachment/Bijlage/A04_Ventilatie/A04_80_Accessoires/A04_80_04_RF%20sensoren/A04_80_04_01_RF%20sensoren/B01_05_MAN/01-01354-011%20%20Handleiding%20RFT%20CO2-sensor%20incl.%20bediening%20230V.pdf

The sensor indicates ventilation speed and CO<sub>2</sub>  warnings with LED's.  
The CO<sub>2</sub>  level in ppm is available as item 'CO2' in the 'ithostatus' message and in the 'remotesinfo' message.  
These messages can be retrieved via the web-api or MQTT.

## Other CO<sub>2</sub>  sensors
For ongoing discussion on using CO<sub>2</sub>  sensors and their measurements, see [Integration of Itho Daalderop CO2 + Relative Humidity sensor? ](https://github.com/arjenhiemstra/ithowifi/issues/3) issue on Github