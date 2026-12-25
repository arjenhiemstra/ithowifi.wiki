This page covers the Itho Daalderop and Orcon units supported by non-CVE and CVE add-ons. 

###  CVE Models confirmed to work:
-   CVE ECO 2 (this unit is also sold by the brand 'Heatrae Sadia' in the uk)
-   CVE ECO RFT (SE/SP, HE/HP)
-   CVE-S ECO (SE/SP, HE/HP)
-   CVE-S OPTIMA package with built-in CO2 sensor. CO2 sensor usable but an extra long pinheader needs to be soldered on the add-on)
-   HRU ECO 150E / 150P
-   HRU ECO 200E / 200P (also sold as 'Elektrodesign EHR 140 Akor BP' and 'Heatrae Sadia Advance Plus')

Older CVE (before 2010?) Itho models do not have the needed interface (2x4 pinheader) but a single strip of pins. The CVE add-on does not fit on these. From firmware 3.3.0 they can be controlled over RF, if the Itho itself has an RF module for the RFT remote, with the non-CVE add-on with CC1101 module in RF standalone mode and a remote of type "RF (old protocol)" (send only, no status). See [Devices without the 2x4 pin header](https://github.com/arjenhiemstra/ithowifi/wiki#devices-without-the-2x4-pin-header).

###  NON-CVE Models confirmed to work:
-   HRU ECO 350 LR / LP / HR / HP
-   HRU ECO LE / HE / LP / HP BAL
-   HRU 3 (3) and HRU 3 (2)
-   HRU ECO 250R / 250P, HRU ECO 300R / 300P and HRU ECO 300 DUO Zone (adapter board, PCI-e splitter cable and CC1101 needed)
-   HRU 300V, HRU 375V and HRU 400 R (RF standalone, CC1101 needed)
-   DemandFlow
-   QualityFlow
-   HeatPump WPU
-   AutoTemp

###  Orcon models (from firmware 3.3.0):
-   Orcon Compact-10
-   Orcon MVS-15xxx (xxx names the fitted humidity or CO2 option)
-   Orcon HRC

Non-CVE add-on with CC1101 RF module in RF standalone mode, powered via USB. The add-on acts as an Orcon 15RF remote and can emulate an Orcon CO2 sensor.

###  Models confirmed not to work:
-   HRU 3 (1)
-   HRU 2
-   HRU 1

###  HRU models by article number
Check the article number on the nameplate/sticker of your Itho. x is any digit. A letter after the number (A, S) does not count.

| Model | Article number | Add-on |
|---|---|---|
| HRU ECO 150E / 150P | 03-0001x | CVE add-on |
| HRU ECO 200E / 200P | 03-0040x | CVE add-on |
| HRU ECO 250R / 250P | 03-0021x | non-CVE set (with adapter and RF module) |
| HRU ECO 300R / 300P | 03-0030x, 03-00500, 03-00501 | non-CVE set (with adapter and RF module) |
| HRU ECO 300 DUO Zone | 03-00502 | non-CVE set (with adapter and RF module) |
| HRU ECO 350 LR / LP / HR / HP | 03-00389, 03-0039x | non-CVE add-on |
| HRU 300V | 03-00851 | non-CVE add-on + RF module |
| HRU 375V | 03-00853 | non-CVE add-on + RF module |
| HRU 400 R | 03-00584 | non-CVE add-on + RF module |
| HRU ECO LE / HE / LP / HP BAL | 545-426x, 545-427x | non-CVE add-on |
| HRU 3 (3) | 545-421x to 545-425x | non-CVE add-on |
| HRU 3 (2) | 545-41xx, 542-0005 | non-CVE add-on |
| HRU 3 (1) | 545-40xx | Not supported |
| HRU 2 | 540-7003 to 540-7009, 540-7010, 540-702x | Not supported |
| HRU 1 | 540-7001, 540-7002 | Not supported |

## location pin header(s) on different brands / models
Most important, look for the 2x4 pin interface on your main ITHO PCB (encircled in red on the image below). If this interface is present it is likely the module will work.

![](https://github.com/arjenhiemstra/ithowifi/blob/master/images/wiki/pinout_itho.png)