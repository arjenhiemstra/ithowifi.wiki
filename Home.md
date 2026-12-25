Welcome to the ithowifi wiki!

**To buy** visit this page https://www.nrgwatch.nl/ (Dutch) or [https://www.tindie.com](https://www.tindie.com/products/nrgwatch/itho-cve-rft-wifi-add-on/) (English).

**The manual** is the complete and most up to date reference for installation, setup and all functions: [English](https://www.nrgwatch.nl/en/pages/manual) and [Dutch](https://www.nrgwatch.nl/pages/manual).

**This Wiki** covers the installation and configuration of the add-on for both the CVE and non-CVE units, WPU heatpump and autotemp floor heating integration with home automation software and more. It is created by users for users for which I'm very grateful!

There is also an **AI generated Wiki** with a crazy amount of information:
[https://deepwiki.com/arjenhiemstra/ithowifi](https://deepwiki.com/arjenhiemstra/ithowifi)

Note: the add-on hardware and software is the result of reverse engineering and endless hours of testing and debugging. It is not endorsed or supported by Itho Daalderop. 

The add-on covers various [use-cases](https://github.com/arjenhiemstra/ithowifi/wiki/use-cases) so consider these first before obtaining it. 

### With or without CC1101 module?
When ordering add-on, you need to decide on CC1101 or not. 
The add-on works fine without CC1101 but if you want to link existing remotes and monitor their status, you can use the CC1101 transceiver to pair the existing remotes and read its commands and - if applicable - CO2 values (Itho RFT-CO2) and Humidity/Temperature values (Itho RFT-RV). 
For HRU ECO 250 and HRU ECO 300 devices the CC1101 module is needed to control the speed of the fan. This is due to the limited support for the I2C protocol on these devices.

## Supported devices
The following Itho and Orcon devices are supported or have been tested by the community. Use this table to select the right add-on. 

| Device   |Type         |     Add-on      |  Comments |
|----------|:------------|:---------------|:----------|
|CVE ECO 2|Fan|[CVE](https://www.nrgwatch.nl/products/itho-cve-rft-wifi-add-on)|This unit is also sold by the <br /> brand 'Heatrae Sadia' in the UK|
|CVE ECO RFT (SE/SP, HE/HP)|Fan|[CVE](https://www.nrgwatch.nl/products/itho-cve-rft-wifi-add-on)||
|CVE-S ECO (SE/SP, HE/HP)|Fan|[CVE](https://www.nrgwatch.nl/products/itho-cve-rft-wifi-add-on)||
|CVE-S OPTIMA inside<br />(with built-in CO2 sensor)|Fan|[CVE](https://www.nrgwatch.nl/products/itho-cve-rft-wifi-add-on)|CO2 sensor only usable when extra long <br /> headers are used on the add-on|
|CVE-S OPTIMA package <br />(with external CO2 sensor)|Fan|[CVE](https://www.nrgwatch.nl/products/itho-cve-rft-wifi-add-on)|To readout the CO2 sensor the CC1101 <br />module is needed|
|HRU ECO 150E / 150P|Heat Exchanger|[CVE](https://www.nrgwatch.nl/products/itho-cve-rft-wifi-add-on)|03-0001x|
|HRU ECO 200E / 200P|Heat Exchanger|[CVE](https://www.nrgwatch.nl/products/itho-cve-rft-wifi-add-on)|03-0040x. Also sold as 'Elektrodesign EHR 140 Akor BP' <br /> and 'Heatrae Sadia Advance Plus'|
|DemandFlow|Fan| [non-CVE](https://www.nrgwatch.nl/products/itho-non-cve-wifi-module) |Control and read-out over I2C, no RF module needed  |
|QualityFlow|Fan|  [non-CVE](https://www.nrgwatch.nl/products/itho-non-cve-wifi-module) |Same product as DemandFlow: QualityFlow is the combination with an HRU, DemandFlow with a CVE. Control and read-out over I2C, no RF module needed|
|HRU ECO 250R / 250P|Heat Exchanger|[HRU ECO 250/300 set](https://www.nrgwatch.nl/products/itho-non-cve-set-voor-hru-250-hru-300)|03-0021x|
|HRU ECO 300R / 300P|Heat Exchanger|[HRU ECO 250/300 set](https://www.nrgwatch.nl/products/itho-non-cve-set-voor-hru-250-hru-300)|03-0030x, 03-00500, 03-00501|
|HRU ECO 300 DUO Zone|Heat Exchanger|[HRU ECO 250/300 set](https://www.nrgwatch.nl/products/itho-non-cve-set-voor-hru-250-hru-300)|03-00502|
|HRU 300V / 375V / 400 R|Heat Exchanger|[non-CVE](https://www.nrgwatch.nl/products/itho-non-cve-wifi-module) with CC1101|03-00851, 03-00853, 03-00584. RF standalone|
|HRU ECO 350 LR / LP / HR / HP|Heat Exchanger|[non-CVE](https://www.nrgwatch.nl/products/itho-non-cve-wifi-module)|03-00389, 03-0039x|
|HRU ECO LE / HE / LP / HP BAL|Heat Exchanger|[non-CVE](https://www.nrgwatch.nl/products/itho-non-cve-wifi-module)|545-426x, 545-427x|
|HRU 3 (3)|Heat Exchanger|[non-CVE](https://www.nrgwatch.nl/products/itho-non-cve-wifi-module)|545-421x to 545-425x|
|HRU 3 (2)|Heat Exchanger|[non-CVE](https://www.nrgwatch.nl/products/itho-non-cve-wifi-module)|545-41xx, 542-0005|
|WPU 4G |Heat pump| [non-CVE](https://www.nrgwatch.nl/products/itho-non-cve-wifi-module)|Works over I2C, no RF module needed. RF module optional: from firmware 3.3.0 it reads and sets Itho Spider RF thermostats. Wired thermostats (MFT, RT) are not reachable over RF|
|WPU 5G |Heat pump| [non-CVE](https://www.nrgwatch.nl/products/itho-non-cve-wifi-module)|Works over I2C, no RF module needed. RF module optional: from firmware 3.3.0 it reads and sets Itho Spider RF thermostats|
|AutoTemp |Floor heating distributor| [non-CVE](https://www.nrgwatch.nl/products/itho-non-cve-wifi-module)|Works over I2C, no RF module needed. RF module optional: from firmware 3.3.0 it reads and sets Itho Spider RF thermostats, also for Spiders bound to an AutoTemp zone|
|WPU 6G |Heat pump| none |Not supported: the 6G uses a different service interface|
|Orcon Compact-10|Fan|[non-CVE](https://www.nrgwatch.nl/products/itho-non-cve-wifi-module) with CC1101|RF standalone, USB powered. From firmware 3.3.0|
|Orcon MVS-15xxx|Fan|[non-CVE](https://www.nrgwatch.nl/products/itho-non-cve-wifi-module) with CC1101|RF standalone, USB powered. From firmware 3.3.0. xxx names the fitted humidity or CO2 option|
|Orcon HRC|Heat Exchanger|[non-CVE](https://www.nrgwatch.nl/products/itho-non-cve-wifi-module) with CC1101|RF standalone, USB powered. From firmware 3.3.0|

For HRU models, a CC1101 RF module can emulate an RFT CO2 remote, which controls the HRU stepless in 0.5% increments.

**Orcon:** the Orcon units have no connection for the add-on and are controlled over RF only (RF standalone mode, from firmware 3.3.0). The add-on behaves like an Orcon 15RF remote (away, low, medium, high, auto, timers) and can emulate an Orcon CO2 sensor to set the ventilation demand steplessly.

## Devices without the 2x4 pin header
The main print below is from a CVE ECO 2E article number 545-5020 version 110-0010-002 and doesn't have the 2x4 pins connector, so the CVE add-on does not fit.

From firmware 3.3.0 these older units can be controlled over RF instead, provided the Itho itself has an RF module (the small separate board for the RFT remote): use the **non-CVE add-on with the CC1101 RF module** in RF standalone mode, powered through its USB connector, with a remote of type "RF (old protocol)" on the RF page. This sends low, medium, high, the timers, join and leave, just like the original remote. These units send nothing back, so the add-on shows no status for them.

Main board with 9 pins in a row. The small board mounted on it is the Itho RF module: it must be present, otherwise the add-on cannot control this unit at all. Units without this RF module are not supported.<br>
<img src="https://user-images.githubusercontent.com/59142034/154858780-b83e54ac-863a-4370-8a33-5181f959c3c0.jpg" alt="Main board with 9 pins in a row and RF module" width="350" height="500">
<img src="https://user-images.githubusercontent.com/59142034/154858785-08e90b36-b8ce-4c72-8bf4-f939704f546b.jpg" alt="Main board, second view" width="350" height="500"><br>
The backside of the RF module.<br>
<img src="https://user-images.githubusercontent.com/59142034/154858786-3b5fde61-0b63-4479-bf10-be6bb084c763.jpg" alt="Main Print 3" width="350" height="500">

## Installation
The add-on hardware and installation steps differs per unit type.  

* [Addon for CVE](https://github.com/arjenhiemstra/ithowifi/wiki/First-setup)  
This applies to the Itho Daalderop CVE-S and related units. 

* [Addon for non-CVE](https://github.com/arjenhiemstra/ithowifi/wiki/Non-CVE-units-support)  
This applies to DemandFlow, QualityFlow, HRU ECO 350, HRU 3, HRU ECO BAL, the HRU ECO 250/300 (with the adapter set) and the RF standalone units HRU 300V, 375V and 400. 

* [Addon for WPU Heat Pump](https://github.com/arjenhiemstra/ithowifi/wiki/Itho-WPU-Heat-pump-support)  
This uses the non-CVE add-on but applies to Itho Daalderop WPU Heat Pump like 5G.

## Remotes and CO2 sensors
* [Supported remotes](https://github.com/arjenhiemstra/ithowifi/wiki/Remotes)
* [About CO2 sensors](https://github.com/arjenhiemstra/ithowifi/wiki/CO2-sensors)


## Integration
The module can be controlled via [MQTT](https://github.com/arjenhiemstra/ithowifi/wiki/MQTT-integration) or the [Web API](https://github.com/arjenhiemstra/ithowifi/wiki/Web-API) (REST API v2 and the classic api.html). 

Ready made integrations:
- [Home Assistant integration](https://github.com/arjenhiemstra/ithowifi-ha-integration) (REST API, automatic discovery, Spider thermostats as climate entities)
- [Home Assistant integration by jasperslits](https://github.com/jasperslits/haithowifi) (MQTT API, feature rich)
- [Homey app](https://homey.app/en-nl/app/nl.monkeysoft.nrgwatch/Itho-Daalderop/) (REST API)
- [Domoticz plugin](https://github.com/arjenhiemstra/ithowifi-domoticz-integration) (REST API, same device set as the Home Assistant integration)

Documentation for other home automation solutions, mostly via MQTT: 

- [Home Assistant](https://github.com/arjenhiemstra/ithowifi/wiki/Home-Assistant)
- [Node-RED](https://github.com/arjenhiemstra/ithowifi/wiki/Node-Red-integration)
- [Domoticz](https://github.com/arjenhiemstra/ithowifi/wiki/Domoticz) 
- [Homekit via HomeBridge](https://github.com/arjenhiemstra/ithowifi/wiki/HomeBridge)
- [Homey](https://github.com/arjenhiemstra/ithowifi/wiki/Homey-integration)
- [OpenHAB](https://github.com/arjenhiemstra/ithowifi/wiki/OpenHAB)

### Issues?
See here how to [report issues](https://github.com/arjenhiemstra/ithowifi/wiki/Reporting-issues) via GitHub.

On Gathering of Tweakers (Dutch only) forum, there is active thread with users of the add-on. 
See here: https://gathering.tweakers.net/forum/list_messages/1976492/0