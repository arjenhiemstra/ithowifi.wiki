This page covers the Itho Daalderop units supported by non-CVE and CVE add-ons. 

###  CVE Models confirmed to work:
-   CVE ECO 2 (this unit is also sold by the brand 'Heatrae Sadia' in the uk)
-   CVE ECO RFT (SE/SP, HE/HP)
-   CVE-S ECO (SE/SP, HE/HP)
-   CVE-S OPTIMA package with built-in CO2 sensor. CO2 sensor usable but an extra long pinheader needs to be soldered on the add-on)
-   HRU ECO 150E / 150P
-   HRU ECO 200E / 200P (also sold as 'Elektrodesign EHR 140 Akor BP' and 'Heatrae Sadia Advance Plus')

Older CVE (before 2010?) Itho models do not have the needed interface (2x4 pinheader) but a single strip if pins. These models are not compatible.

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

###  Models confirmed not to work:
-   HRU 3 (1)
-   HRU 2
-   HRU 1

###  HRU models by article number
Check the article number on the nameplate/sticker of your Itho.

| Model | Article number | Add-on |
|---|---|---|
| HRU ECO 150E / 150P | 03-00013, 03-00014 | CVE add-on |
| HRU ECO 200E / 200P | 03-00407, 03-00408 | CVE add-on |
| HRU ECO 250R / 250P | 03-00214, 03-00210 | non-CVE set (with adapter and RF module) |
| HRU ECO 300R / 300P | 03-00301, 03-00302, 03-00500, 03-00501 | non-CVE set (with adapter and RF module) |
| HRU ECO 300 DUO Zone | 03-00502 | non-CVE set (with adapter and RF module) |
| HRU ECO 350 LR / LP / HR / HP | 03-00389, 03-00390, 03-00391, 03-00392 | non-CVE add-on |
| HRU 300V | 03-00851 | non-CVE add-on + RF module |
| HRU 375V | 03-00853 | non-CVE add-on + RF module |
| HRU 400 R | 03-00584 | non-CVE add-on + RF module |
| HRU ECO LE / HE / LP / HP BAL | 545-4260, 545-4265, 545-4270, 545-4275 | non-CVE add-on |
| HRU 3 (3) | 545-4210, 545-4211, 545-4220, 545-4221, 545-4225, 545-4226, 545-4227, 545-4228, 545-4235, 545-4235S, 545-4236, 545-4236S, 545-4237, 545-4237S, 545-4238, 545-4238S, 545-4246, 545-4248, 545-4256, 545-4258 | non-CVE add-on |
| HRU 3 (2) | 545-4110, 545-4110A, 545-4120, 545-4120A, 545-4125, 545-4127, 545-4130, 545-4135, 545-4135S, 545-4137, 545-4137S, 542-0005 | non-CVE add-on |
| HRU 3 (1) | 545-4000, 545-4005, 545-4010, 545-4020, 545-4030, 545-4040, 545-4050, 545-4055, 545-4060, 545-4065, 545-4070, 545-4075, 545-4080, 545-4085 | Not supported |
| HRU 2 | 540-7003, 540-7004, 540-7005, 540-7006, 540-7007, 540-7009, 540-7010, 540-7020, 540-7021, 540-7022, 540-7023, 540-7024, 540-7025, 540-7026, 540-7027, 540-7028 | Not supported |
| HRU 1 | 540-7001, 540-7002 | Not supported |

## location pin header(s) on different brands / models
Most important, look for the 2x4 pin interface on your main ITHO PCB (encircled in red on the image below). If this interface is present it is likely the module will work.

![](https://github.com/arjenhiemstra/ithowifi/blob/master/images/wiki/pinout_itho.png)