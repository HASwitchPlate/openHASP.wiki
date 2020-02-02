## Hardware

MCU: Any ESP32 or ESP8266 should work.<br>TFT: Any screen supported by the TFT_eSPI library

The recommended setup for *plug-and-play* support is a [Lolin TFT 2.4" Touch Shield](https://github.com/fvanroie/hasp-lvgl/wiki/Display-Support#lolin-tft-24) with __one__ of these MCUs:
  - ESP8266: Wemos D1 Mini or Lolin D1 Mini Pro V2.0.0
  - ESP32: Wemos D1 Mini ESP32, TTGO T7 V1.3 MINI32 ESP32 (Rev1) or LOLIN D32 Pro V2.0.0 with the extra **TFT cable**

## Get the firmware

- Download .bin file (not yet available in aplha stage)
- Compile yourself using Platform IO

## Upload the firmware

## Out Of The Box Experience (OOBE)

At first boot or when no wifi setup is found, the device will create an initial Access Point for configuring the device:
- Connect to the temporary Access Point:
  - Scan the QR on the display, if available
  - Check the serial log for the SSID and password
- Browse to http://192.168.4.1
- Enter your the SSID and password for joining your own wireless network
- Click Save Settings
- The device will automatically reboot and connect to your wireless LAN

_Note_: The wifi credentials can be saved into the .bin file when you compile the firmware yourself.

## Enter MQTT Settings
- Browse to the web interface http://<ipaddress>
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