Normally you do not need a USB cable to (re)install firmware:

* Working add-on: use the **Update** page in the web interface. It lists the releases on GitHub and installs the chosen one, or accepts a manually uploaded `.bin` file.
* Add-on that no longer boots: start the failsafe/emergency firmware (see "Resetting the module" in the [manual](https://www.nrgwatch.nl/en/pages/manual)). It opens an access point with a page at http://192.168.4.1/update where a `.bin` file can be uploaded.

Only when both fail, e.g. after a bad flash, the following steps reinstall the official firmware over USB.

The application and bootloader are not packed into a single binary, and thus need to be downloaded separately.

An USB-UART cable is needed, and a strong 3v3 power supply. Some USB cables do not supply enough, or not 3v3. Only DTR is mapped to the pinheader, not RTS, so an automatic reset is not possible.

1. Download the [bootloaders](https://github.com/arjenhiemstra/ithowifi/blob/master/compiled_firmware_files/firmware_upload.zip) but ignore/remove `firmware.bin`, it is replaced with the file from the next step
1. Download a pre-compiled [firmware image](https://github.com/arjenhiemstra/ithowifi/tree/master/compiled_firmware_files/unified_hw2_noncve)
1. Connect the USB-UART cable to the pin-header
1. Optionally connect DTR pin if possible, otherwise pushing of the reset and boot buttons are needed in the next step
1. Assuming we are using `ttyUSB0`
```
esptool.py --chip esp32 --port /dev/ttyUSB0 --baud 921600 --before default_reset --after hard_reset write_flash --flash_mode dio --flash_freq keep --flash_size detect --compress \
0x1000 bootloader.bin \
0x8000 partitions.bin \
0xe000 boot_app0.bin \
0x10000 nrgitho-v<version>.bin
```
1. Optionally disconnect the DTR pin
1. Press reset