## please check your wifi reception before buying 
basicly: stand next to the Itho unit, verify that only wifi connection is active on your device .. stream a video from a websource .. if you get lagging / buffering (interupted not constant playing videos) results its best to consult your IT guru/shop how to improve reception at that location. 
_the addon does not demand a high bandwith, but it does need a stable connection _

# Index

* ITHO-DAALDEROP UNITS (ISSUE)
* HW install
* configure ADD-ON 
* Usage 

# Intended use 
Everybody, however it helps when you have some IT diy experiance, it should not be so hard if you read de guide before you do the steps themself. 
I intend it to be a Plug and Play experiance

# ITHO-DAALDEROP UNITS (ISSUE)
So before you must be aware that this unit is a work-around that you are going to install, this is by-design from the factory. 
after completing this installation properly 
- you only add functionality (control via wifi) 
- removing / restoring to "factory" is described [here](https://github.com/arjenhiemstra/ithowifi/wiki/back-to-itho-factory-status)

## the issue itself
There is no direct way (out of the box) that enables additional control(lers), in order to use the add-on one needs to send a specific command, following by the intended command. However we found a workaround I send this command (configurable) via the add-on in order to keep this setting enabled. 
If the unit for whatever reason becomes unresponsive just turn it of wait (capicitors need to be depleted about a min) and plug it back in, please note that this is not needed on a regular interval. 
Yes we could simulate a remote, bypassing the control part however you want feedback from the unit, don't you ? 


# Tools needed
* Working wifi at the ITHO unit 
* The deliverd item(s) 
* Screwdriver(s) medium and small 
* Work surface/table to work on 
* phone to take pictures (just in case) 
By the way it might be wise to rinse & clean the unit since you are there anyway. obviously puting it in the sink/dishwasher migth void your warrenty 

If its just dust a clean and dry paint brush will be sufficient, degreaser used with caution and paper towels to wipe off maybe a flexible plastic spatula to get in all the nooks and cranies 
To be sure its dry and "anti bacterial" talcum powder (baby department stuff) can be used rest of duct cleaning your on your own.
_again cleaning is up to you, its not recommended or needed for this guide _

Make sure your able to turn the unit on/off via a switch, however pulling the plug is acceptable  
***

#Hardware installation. 
Time: about 10 minutes,depending if you have read the document or read it an doing it at the same time. 

## We start with 
* power plug is disconnected
* you have access to the "control board" **but not **yet touched it. 
* you are not using to much force, less is better. 
* Dit is “per” unit (bij MQTT settings eventueel naam wijzigen)

_**when ever touching "small" electronics or printing boards **_
Just touch a metal surface or use a grounded wire .. at regular intervals, zero-ing the chance you might damage the unit(s) 

## Steps to install 

1. Pull the plug from the wall outlet and wait a minute to let the capcitors discarghe 
2. Open up the casing from the ITHO PCB (its lit blue) 
3. Disconnect the wire going into the ITHO unit (its for the fan), please note its secured with a tab and breaks easily. you can use a small flat tool to  open the tab. Leave the power wire connected. 
4. look for a "rectangular" hole between the tabs (mentioned in step 5), take a mental note or picture 
5. With a bigger tool you now lossen the tab(s) from the ITHO PCB housing to disconnect it and transport it to a your work area. 

Just touch a metal surface or use a grounded wire .. at regular intervals, zero-ing the chance you might damage the unit(s) 

6. Extract the Itho PCB by pushing the tab that holds it in place from te bottom. 
7. place the PCB on the table. 
8. If you have a temp/humidity sensor on the bottom take a picture with your cell phone then take it of, if not there might be a header already. 
9. Extract the NRG.Watch items from the bag(s). 
10. put the white plastic clip off to the side, this is anti-vibration connection. 

only if you have ordered the temperature / humidity sensor otherwise skip these steps 

11. connect the header at the bottom, you can skip this. or connect the sensor to the Add-on pcb
12. in order to connect the pins are labeled and the connection is **1:1** 
Here are pictures (to be added) what cable to connect to what. (gnd to gnd) 
13. if for **step 4** no hole is available you can enlarge the hole for to put it as shown on the picture 
(pictures needed) 

14. Push the add on into the header 
15. place the pcb back into its container, do not secure it ! (this is just a test.) 
16. you should be able to see the nrg-itho-<xxx> appearing in the wifi connection list, also take note of the wifi LED it should be blinking 
17. power down and wait a minute. 

Just touch a metal surface or use a grounded wire .. at regular intervals, zero-ing the chance you might damage the unit(s) 

18. Now take note of the holes of the ITHO PCB and the add-on PCB if they line up thats where the plastic clip from **step 10** needs to be inserted, be carefull not to put to much force on it, a towel placed below it might make it easier to push it in 
19. You are ready to reseat every thing and put everything back in reverse order. 
20. before closing make sure, no wires are snaged and everything is connected back up. 
It makes it easier for the following steps to keep the powerplug in reach and the cover from the unit off, just in case. However you should close everything up 

## From the pc/laptop/phone
NRG-WACHT ADD-ON CONFIGUREREN
**needed: **
* Laptop, tablet or phone with wifi (only) 
* Router/wifi access point name (SSID) and its password, in some cases the provider has put an sticker on the router that lists this information, however when you are reading this manual .. you probably already have customized it for security reasons. 

### default "out of the box" 
the unit 
Standaard uit-de doos staat de add-on in “wifi” modus, 
Waardoor elke 15 minuten reboot de add-on unit in deze status. 
Stap	Actie	foto
1	Unit is dicht, stekker in het stop contact 	
2	Zoek met je apparaat naar een wifi verbinding genaamd: NRG-ITHO-<xxxx> (x kan cijfer of letter zijn)
Wachtwoord (kleine letters) = password
Maak verbinding hiermee 	
3	Open een browser en ga naar http://192.168.4.1 of naar http://nrg-ITHO-<xxx> van stap 2 

4	Op de webpagina kan je via linker menu “restarten”, maar dit kan ook bereikt worden via stap 8 “RF-module” (NRG-pcb versie 2) als deze aanwezig is, zie start pagina van de handleiding. 	
5	Via linker menu “wifi settings” kan je de gegevens van je thuisnetwerk instellen.  (SSID + wachtwoord) bij twijfel laat deze op DHCP (on) staan	
6	Indien je een MQTT server hebt kan je deze nu ook configureren 	
7 a	Via menu “ITHO settings” kan je de temp/humidty sensor activeren (indien je die hebt) 	
7 b	Via menu “ITHO settings” activeer de RF-support, hierna komt vanzelf te vraag voor herstart. (deze optie disabeld zichzelf automatisch wanneer je geen cc1101 module erop hebt of connectie mislukt)  	


De interface moet na herstart, binnen enkele minuten weer online zijn. 
Mochtje een firmware update en/of via je router een ander IP adres willen toewijzen, doe dan eerst de firmware update voordat je de router aanpassing doet. 
Mocht hij niet meer reageren is de ITHO stekker eruit (even wachten zodat de capacitor leeglopen) en er weer instoppen de enige optie. 
NRG-WATCH ADD-ON DAGELIJKS GEBRUIK
Omdat zoals eerder vermeld, is per design vanuit ITHO unit alleen in “standaard” of “medium” stand via de add-on zich laat bedienen zal je een paar extra stappen moeten doen. Als je dit merkt kan je via de remote de stand wijzigen totdat je unit wel reageert. 
Om dit “constant” te houden is er een workaround 
•	Via de ITHO-settings menu activeer “send join on every power on” of “send before every command .”   
•	Reboot of trek de stekker eruit van de ITHO unit, wacht een minuut en stop de stekker er terug in 
•	Druk alle 4 de knoppen tegelijk in op de remote zodat deze een “leave” stuurt, binnen 2 minuten 
•	Wacht 3 minuten (minimaal) voordat je de remote via de web interface toevoegt, binnen deze tijd zoekt de ITHO unit zelf naar remotes. 
•	Activeer nu in “RF Remotes” menu van de NRG add-on de knop “learn/leave mode”  en op de remote 2 knopen die diagonaal tegenover elkaar liggen (bv links onder & rechts boven) 
Zie https://github.com/arjenhiemstra/ithowifi/tree/master/remotes voor een uitgebreidere uitleg. 
