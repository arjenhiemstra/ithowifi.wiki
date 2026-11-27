## Reporting issues via GitHub Issues

To report a bug you need a GitHub account. Open a new issue at https://github.com/arjenhiemstra/ithowifi/issues/new/choose and fill in the issue template; it asks for the information below. Please use separate issues for separate problems.

Collect this from the web interface before you write the issue:

* **Debug page**: firmware version, hardware revision and the detected Itho device (also in the `deviceinfo` MQTT message or `api.html?get=deviceinfo`).
* **Syslog page**: copy the relevant log lines (and the RF log for RF problems).
* **After a crash or unexpected reboot**: download the coredump on the Debug page and attach it to the issue.

Then describe:
```
Subject "[hw/sw] short description"
Issue description (short) :
Current firmware version:
Hardware revision (backside of the add-on):
Type/model number Itho (on the sticker outside the box):
IP [static or DHCP]:
MQTT in use [yes/no]:
HTTP API in use [yes/no]:
CC1101 RF module enabled [yes/no]:
Restart through the web interface resolves the issue (temporary) [yes/no]:
Power cycle of the Itho resolves the issue (temporary) [yes/no]:
In case of wifi issues, wifi access point make and model:
```
