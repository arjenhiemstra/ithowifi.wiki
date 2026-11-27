This page covers the web interface which is reachable on http://192.168.4.1 in Access Point mode or http://nrg-itho-$deviceID.local, e.g. http://nrg-itho-df7d.local/ . The device id is unique to each device.

## Key configuration steps
For the initial configuration of the device, see [[First-setup#wifi-setup]]. From firmware 3.0 the Setup Wizard does this for you.

## Web interface sections
Some entries only appear when the matching function is enabled.

* WiFi setup
Specify the wifi network the add-on needs to connect to, static IP or DHCP (preferred), hostname and the access point timeout.

* System settings
Generic system settings: security (web, API and file editor authentication), API options, virtual remote defaults, speed presets, the I2C functions and update settings.

* RF settings
Enable the CC1101 RF module, RF standalone mode, the RF status request and the RF CO2 control options.

* Syslog
System log and RF log, old RF protocol capture.

* Itho settings
Low level settings of the Itho unit. Be careful!

* Itho status
View runtime parameters like fan speed, temperatures and counters.

* RF
Pair and manage RF remotes, Spider thermostats and other RF devices (only with the RF module enabled).

* RF status
Measurement data received over RF (only with the RF module enabled).

* Virtual remotes
Configure the virtual remotes the add-on emulates over I2C (not in RF standalone mode).

* MQTT
Configure the MQTT broker, base topic, Home Assistant discovery and Domoticz settings.

* HA discovery
Choose which entities the Home Assistant MQTT discovery publishes (only with discovery enabled).

* API
Documentation on the API, with the interactive REST API explorer.

* Help
Link to the GitHub page.

* Update
Firmware update: the page lists the releases on GitHub and installs the chosen one. A `.bin` file can also be uploaded manually, for example when the add-on is on a network without internet access. The automatic update check can be switched off in System settings.

* Reset
Restart the device or restore settings.

* Debug
Debug information, coredump download after a crash, I2C and RF test commands.

* I2C
I2C bus debugging (only when enabled on the Debug page).
