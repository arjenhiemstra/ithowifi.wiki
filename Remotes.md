# Types of remotes
The Itho RFT remotes communicate by radio (868MHz) to the Itho unit and to the add-on (if equipped with the CC1101 module and with RF support enabled).

The add-on knows these RF remote types (RF devices page, up to 20 remotes):
* Standard RFT remotes (RFT W, RFT AUTO, RFT AUTO-N, RFT N, RFT DF/QF, RFT PIR) as receive or send remote.
* Bi-directional send remotes (RFT CO2, RFT RV, RFT Spider): the add-on can request the fan status over RF and send fan demand or CO2 values. Used for RF standalone units like the HRU 400 and for the HRU ECO 250/300.
* Itho Spider thermostats (from firmware 3.3.0): room temperature, setpoint and heat demand are read, the setpoint can be set. A wizard on the RF devices page finds the Spider and the heater, relay or AutoTemp zone it is bound to.
* Orcon 15RF remotes and CO2 sensors (from firmware 3.3.0).
* "RF (old protocol)" for older units like the CVE ECO 2 that use the RF protocol from before the current one (from firmware 3.3.0, send only, no status).

See the RF chapter of the [manual](https://www.nrgwatch.nl/en/pages/manual) for the pairing steps per type.  
When paired to the Itho unit, 'remote' information is available in the ithostatus message.  
When paired to the add-on, some 'remote' information is available in the remotesinfo message.  

The add-on itself can be paired to the Itho unit as a 'virtual remote', similar in functionality to a physical RFT remote, but without an actual RF signal. The virtual remote is emulated directly towards the Itho firmware through the internal I2C bus. Joining a virtual remote adheres to the same logic as real remotes. Pairing needs to be done within 2 minutes after power-on of the Itho unit by sending a 'join' command from the add-on to the Itho unit automatically (as set on the System settings webpage) or manual with the 'Join' button on the Debug webpage. Sending a leave will unlearn all remotes from the Itho unit.  

The add-on can also act as a continuous speed controller (only for CVE units and the HRU ECO 200). The add-on then communicates with the Itho unit via the I2C bus, sending speed commands which control the unit between 0 and 254 (minimum speed dependent on itho settings). This control is only possible if the Itho unit is in auto or medium setting. Auto or medium mode can be enforced with the virtual remote enabled by switching on the ‘force medium’ setting on the add-on System settings page.

# Connecting remotes

## Pre-requisites
* Add-on (CVE or non-CVE) with the CC1101 RF module and RF support enabled on the RF settings page.

## Use-cases

**Remotes known to be working**

RFT Remote W (RFT bediening stand 1,2,3,T) (536-0124):  
<img src="https://github.com/arjenhiemstra/ithowifi/blob/master/remotes/remote1.png" width="50%" height="50%"/>


RFT Remote AUTO (RFT bediening stand 1,A,3,T) (536-0150):  
<img src="https://github.com/arjenhiemstra/ithowifi/blob/master/remotes/remote2.png" width="50%" height="50%"/>  
A button press on the button marked with "A" sends the command "medium".  
This remote is also known by the old name 'RFT AUTO CO2', where CO2 is misleading since the remote does not provide CO2 data.  

Itho RFT-RV typenr 04-00046:  
when paired to the Itho unit, speed is visible on the remote, values of the remote are also available within the add-on.  
When paired to the add-on, speed is not visible, the remotesinfo message shows battery status.

Itho RFT-CO2 typenr 04-00045 see [Itho RTF CO2 sensor](https://github.com/arjenhiemstra/ithowifi/wiki/CO2-sensors#itho-rtf-co2--sensor):  
when paired to the Itho unit, speed is visible on remote, values of the remote are also available within the add-on.  
When paired to the add-on, speed is not visible.

**Remotes known to be not working**
-

**Adding a remote**

Remotes are added on the **RF** page: put the add-on in learn/leave mode and press the join (or leave) combination on the remote, or enter the ID by hand (hex bytes with leading zeros, for example `0A,AB,11`). The **RF status** page and the RF log on the Syslog page show the ID and command of every received frame, which helps when a remote is not recognised. If a button of a remote is not handled, open an issue with the RF log lines of that button.