# Setup of the add-on

## Pre-requisites

- Have a stable Wi-Fi connection where the CVE / non-CVE device is placed.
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
10. Plug the fan's power plug into the wall outlet and continue with the [wifi-setup](#wifi-setup).


# Hardware installation Non-CVE

Note: Static energy discharge can damage electronic components. To prevent static electricity build-up touch a grounded metal surface regularly or use a special wrist band for grounding

1. Take the add-on from the antistatic bag
2. Find the COM / service port on your device, it is the port that accepts a RJ45 connector also used for ethernet.
3. Connect a cat-5e or better (short) ethernet cable to the COM / Service port
4. Connect the add-on to this port
5. Lights next to the RJ45 connector on the add-on should light up.  
_Note_: The add-on is powered through the network cable by the Itho unit, so the USB connector is normally not needed; it is there for serial monitoring and low level programming. Exception: some revisions of the HRU ECO 300 cannot supply enough power, which shows as unstable communication with the HRU. In that case connect a USB power supply to the add-on.
6. Continue with the wifi setup.


# WiFi setup

1. If no known wifi network is found, the add-on will start an access point. After 15 minutes in this mode the add-on will restart en try to find a network again.
2. Wifi access point mode is indicated by the wifi led which blinks once every second when in this mode.
3. The built-in web server can be reached, by connecting to the add-on access point. This can be done via PC, tablet or mobile. The network name (SSID) starts with nrg-itho- followed by 4 numbers/letters. The password for the network is: **password**
4. After connecting to the access point, use a browser to go to: 
  http://nrg-itho-A1B2.local (replacing A1B2 with the 4 digits/letters of the SSID);
  In the event that this does not work, browse to http://192.168.4.1
5. On the web page you can further configure the add-on. Enter the network details of your own Wi-Fi network and then save these settings.
6. Next, on the MQTT page, you can set and save the details of the MQTT environment if you wish (this does not require a reboot, yet)
7. For modules delivered with the CC1101 RF module, it is also possible to activate RF support (if an RF module is present) under menu 'system settings' (or 'itho settings for firmware version < 2.3').
8. Restart the add-on under menu 'reset'. After about 20 seconds the add-on will be connected to your own WiFi network and accessible again though http://nrg-itho-A1B2.local.