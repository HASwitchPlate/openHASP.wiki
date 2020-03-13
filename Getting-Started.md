## Hardware

You only need an ESP and compatible display:
- MCU: Any ESP32 or ESP8266 with at least 4MB flash should work
- TFT: Any screen supported by the TFT_eSPI library

The recommended setup for *plug-and-play* is a [Lolin TFT 2.4" Touch Shield](https://github.com/fvanroie/hasp-lvgl/wiki/Display-Support#lolin-tft-24) with __one__ of the 5 directly plugable MCUs. Using this screen and ESP, no breadboard or jumper cables are required.

## Get the firmware

- Download .bin file *(not yet available in aplha stage)*
- Compile yourself using Platform IO

## Upload the firmware

- [Using ESPupload.py](https://github.com/fvanroie/hasp-lvgl/wiki/Upload-Firmware)
- [Using PlatformIO](https://github.com/fvanroie/hasp-lvgl/wiki/Upload-Firmware)

## Out Of The Box Experience (OOBE)

At first boot or when no wifi setup is found, the device will create an initial Access Point for configuring the device:
- Use the touchscreen -if available- to enter your SSD and password
- Connect to the temporary Access Point remotely:
  - Scan the QR on the display, if available and complete the setup on your mobile device
  - or Check the serial log for the SSID and password to connect
- Browse to http://192.168.4.1
- Enter your the SSID and password for joining your own wireless network
- Click Save Settings
- The device will automatically reboot and connect to your wireless LAN

_Note_: To skip this step, wifi credentials can be saved into the .bin file when you compile the firmware yourself.

## Enter MQTT Settings
- Browse to the web interface http://plate00.local or http://&lt;ipaddress&gt;
- Click Configuration > MQTT Settings
- Enter the broker IP or hostname
- Optionally enter the MQTT username and password
- Click Save Settings
- Click Main Menu > Reboot to restart and activate the new settings

The device will now connect to your MQTT broker.

_Note_: The MQTT settings can be saved into the .bin file when you compile the firmware yourself.

## Change HASP Settings
- Upload project files:
  - Upload pages.jsonl
  - Upload a custom .zi font
  - Upload FontAwesome font
- Select the HASP theme and choose an accent color
- Set the Custom Font
- Click Save Settings
- Click Main Menu > Reboot to restart and activate the new settings

You should now be presented with the layout defined in pages.jsonl