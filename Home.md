Welcome to the ithowifi wiki!

**To buy** visit this page https://www.nrgwatch.nl/ (Dutch) or [https://www.tindie.com](https://www.tindie.com/products/19680/) (English).

This Wiki covers the installation and configuration of the add-on for both the CVE and non-CVE units, integration with home automation software and more. 

The add-on covers various [use-cases](https://github.com/arjenhiemstra/ithowifi/wiki/use-cases) so consider these first before obtaining it. 

If you have a [supported unit](https://github.com/arjenhiemstra/ithowifi/wiki/Working-ITHO-alternative-units) and the right add-on, this allows you to control the Itho devices via the add-on webpage, HTTP API or MQTT. 

Note: the add-on hardware and software is the result of reverse engineering and endless hours of testing and debugging. It is not endorsed or supported by Itho Daalderop. 

## Installation
The add-on hardware and installation steps differs per unit type.  

* [Addon for CVE](https://github.com/arjenhiemstra/ithowifi/wiki/Setup)  
This applies to the Itho Daalderop CVE-S and related units. 

* [Addon for non-CVE](https://github.com/arjenhiemstra/ithowifi/wiki/Non-CVE-units-support)  
This applies to DemandFlow, QualityFlow and HRU-350 and supported WTW units. 

* [Addon for WPU Heat Pump](https://github.com/arjenhiemstra/ithowifi/wiki/Itho-WPU-Heat-pump-support)  
This uses the non-CVE add-on but applies to Itho Daalderop WPU Heat Pump like 5G.
This is today **expiremental** and is limited to reading status values only. 

## Remotes and CO2 sensors
* [Supported remotes](https://github.com/arjenhiemstra/ithowifi/wiki/Remotes)
* [About CO2 sensors](https://github.com/arjenhiemstra/ithowifi/wiki/CO2-sensors)


## Integration
Once the CVE or non-CVE add-on is installed, automation is a logical next step. 
Use either the [Web API](https://github.com/arjenhiemstra/ithowifi/wiki/Web-API) or [MQTT](https://github.com/arjenhiemstra/ithowifi/wiki/MQTT-integration) for the basics. 

Guidance for modern home automation systems Home Assistant, Node-RED, HomeBridge and Domoticz is covered [here](https://github.com/arjenhiemstra/ithowifi/wiki/Integration-with-domotica---home-automation)

## Reporting issues via GitHub Issues. 
In Debug left menu (if you can reach the webserver) you can find relevant info relevant for troubleshooting. 
To report bugs, you must have a GitHub account. 

```
Current firmware version: 2.1
Hardware revision: 2

4319 N: System boot, last reset reason: 1
4392 N: WiFi: connection successful
2021-02-11 14:05:18 N: WiFi info:
2021-02-11 14:05:18 N: Mode:STA
2021-02-11 14:05:18 N: Status:3
2021-02-11 14:05:18 N: IP:10.xx.xx.xx
2021-02-11 14:05:18 N: MQTT: connected, System config: on
2021-02-11 14:05:18 N: Webserver: started
2021-02-11 14:05:18 N: mDNS: started
2021-02-11 14:05:18 N: Hostname: nrg-itho-218c
2021-02-11 14:05:18 N: Setup: done
```
Report issues with the following info (copy and paste to https://github.com/arjenhiemstra/ithowifi/issues) 
, please use multiple if you have a software(SW)/hardware(HW) issue 

```
Subject "[hw/sw] short description"
Issue description (short) :
Current Firmware version:
Current Hardware revision: (backside addon) 
Type number Itho [on sticker outside the box]:
IP [static or DHCP]:
MQTT enabled [yes/no]:
HTTP API enabled [yes/no]:
CC1101 RF module enabled [yes/no]:
Restart via webserver resolved it (temporary) [yes/no]:
Power cycle Itho resolved this issue [yes/no]:
```
