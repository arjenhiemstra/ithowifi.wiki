## Use cases for this add-on

## Manufacturer support
Itho Daalderop is the manufacturer of the CVE and HRU/QualityFlow/DemandFlow devices and does not provide native support to control the devices via an app, web page and restricts control via its remotes. This means it was impossible to integrate it with existing home automation solution or control parameters unless you are an authorised service technician. 

## Custom development
On a Dutch forum (https://gathering.tweakers.net/) there where several people that where building there custom integration, trying to make it work with the ITHO unit(s) Arjen Hiemstra developed this add-on based on that information, and expanded it. 
The add-on is not endorsed by Itho and not supported by service technicians or covered under Itho warrantee. 

## Use cases 

### Humidity driven ventilation
Humidity ideally sits between 40% and 60% for best indoor climate and natural ventilation is not always possible for all-rooms. 
A use case for home automation is monitoring humidity (e.g. via built-in sensors or external ones like a Zigbee Xiaomi Aqara temperature humidity sensor) and based on a threshold like 80% humidity adjust speed accordingly by sending a timer value or manual speed. 

### CO2 driven ventilation
The CO2 level in rooms fluctuates based on natural air flow, number of people in a room and is an indicator of air quality. 
The level is measured in ppm (parts per million) and is a supported feature of the [Itho CO2 sensor and control unit](https://www.ithodaalderop.nl/nl-NL/professional/product/04-00045) which can be used to control the HRU-350 WTW unit. 
The HRU-350 uses a threshold of 1500ppm to consider it bad air quality and turns on ventilation if the measured and reported CO2 level is about to exceed the threshold. 
The add-on allows one to adjust the thresholds via the web page (read the warnings!) or control via MQTT/API the speed / mode if you want to follow a different pattern. 


Since everything is getting connected, why not HVAC/Mechanical ventilation ? 

_these use cases are poorly written, so expansion on this subject might be needed_

On a Dutch forum (https://gathering.tweakers.net/) there where several people that where building there custom integration, trying to make it work with the ITHO unit(s) I developed this add-on based on that information, and expanded it. 

<img src="https://github.com/arjenhiemstra/ithowifi/blob/32736ba3be0c97d366d028de95b254912c05895a/images/hw_rev_1.png" alt="hw revision 1" width="250" height="250"><br>
hw revision 1<br>
<img src="https://github.com/arjenhiemstra/ithowifi/blob/32736ba3be0c97d366d028de95b254912c05895a/images/hw_rev_2.png" alt="hw revision 2" width="250" height="250"><br>
hw revision 2<br>
<img src="https://github.com/arjenhiemstra/ithowifi/blob/32736ba3be0c97d366d028de95b254912c05895a/images/itho%20pcb%20w%20add-on.png" alt="hw revision 2" width="250" height="250"><br>
on the Itho PCB<br>

* When houses get beter insulation the demand for ventilation rises due to restricted airflow 
> * Restricted airflow = poorly insulated houses have more "cracks" so ventilation is less of an issue. 
* Due to insulation the natural ventilation in houses (vents) need to provide more airflow (when it gets cold people shut these vents, if possible) so a HVAC system is needed. to create a negative pressure in house sucking in more air from outside. 

By the way .. yes you might lose heat, but high humidity is worse for your health due to enabling beter conditions for mold growth. 
a person sweats about half a gallon (2 Liters) of moister in the air .. and we lose skin produce Co2 

Since a house is not always occupied, or at least we are not always at home with the whole family you get a fluctuation in these values. 
So by making your system smart you can actively reduce bad conditions, while also reducing heat loss and power consumption 

We have nothing against the company or they product(s), our main goal is integration with smart-home systems 