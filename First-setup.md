# Setup of the add-on

## Pre-requisites

- Have a stable wifi connection where the CVE / non-CVE device is placed.
- Screwdriver flat (CVE only)
- Cat5e or better ethernet cable (non-CVE only)  
Do **NOT** connect a UTP cable from the WPU unit to your laptop! 
- Phone to take pictures (optional)

# Hardware installation CVE

Time: About 10 minutes

1. Pull the fan's power plug from the wall outlet and wait at least 15 seconds to let the capacitors discharge.
2. Remove the the blue or light gray cover of the itho case.
3. There is either a blue, gray or black box inside which holds the main pcb.
   * In case of a blue or gray box: this can be opened by applying a little bit of force on the side of the box or by using the flat screwdriver.
   * In case of a black box: first execute step 4 before removing the case. Then you can pinch the top and bottom of the box on the left and right side, or release the clips using a flat screwdriver.
4. Disconnect the main power connector going to the main pcb.

Note: static energy discharge can damage electronic components. To prevent static electricity build-up touch a grounded metal surface regularly or use a special wrist band for grounding

5. Place the pcb support (small white plastic piece) on the itho main pcb with the short/rounded side down.
6. Place the add-on on the 2x4 pin header, be careful to align the header properly.
7. Reconnect the main power connector to the main pcb.
8. You can now test the installation by reconnecting the power plug to the wall outlet. The LEDs on the add-on should light up. 
9. If this is the case, disconnect the main power connector again and place the removed covers back, then reconnect the main power connector.
10. Plug the fan's power plug into the wall outlet and continue with the [wifi setup](#wifi-setup).


# Hardware installation Non-CVE

Note: Static energy discharge can damage electronic components. To prevent static electricity build-up touch a grounded metal surface regularly or use a special wrist band for grounding

1. Take the add-on from the antistatic bag
2. Find the COM / service port on your device, it is the port that accepts a RJ45 connector also used for ethernet.
3. Connect a cat-5e or better (short) ethernet cable to the COM / Service port
4. Connect the add-on to this port
5. Lights next to the RJ45 connector on the add-on should light up.  
_Note_: The add-on is powered through the network cable by the Itho unit, so the USB connector is normally not needed; it is there for serial monitoring and low level programming. Exception: some revisions of the HRU ECO 300 cannot supply enough power, which shows as unstable communication with the HRU. In that case connect a USB power supply to the add-on.
6. Continue with the wifi setup.


# Wifi setup

1. If no known wifi network is found, the add-on starts an access point. The access point stays active until the add-on is connected to your network; after that it switches off after the configured time (15 minutes by default, see the WiFi setup page).
2. Access point mode is indicated by the wifi led which blinks once every second.
3. Connect a PC, tablet or phone to the access point. The network name (SSID) starts with nrg-itho- followed by 4 numbers/letters. The password for the network is: **password**
4. After connecting to the access point, use a browser to go to:
  http://nrg-itho-A1B2.local (replacing A1B2 with the 4 digits/letters of the SSID);
  In the event that this does not work (for example on Android), browse to http://192.168.4.1
5. From firmware 3.0 a **Setup Wizard** starts automatically and guides you through the configuration:
   * Wifi: enter the name (SSID) and password of your own wifi network, optionally a custom hostname. Click Connect and note the IP address that is shown.
   * Device: the wizard detects which Itho device is connected (for example CVE-Silent, HRU 350, DemandFlow) and applies the most common default settings. For devices without an I2C connection (for example the HRU 400) it offers RF standalone mode.
   * Optional steps for MQTT and remotes.
6. Reconnect your phone or computer to your own wifi network and open the IP address from the wizard, or http://nrg-itho-A1B2.local. All settings can be changed later in the web interface; the wizard does not need to be run again.

The [manual](https://www.nrgwatch.nl/en/pages/manual) describes every wizard step with screenshots.