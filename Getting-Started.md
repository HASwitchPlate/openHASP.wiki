## Get the firmware

- Download .bin file
- Compile yourself

## Upload the firmware

## Out Of The Box Experience (OOBE)

At first boot or when no wifi setup is found, the device will create an initial Access Point for configuring the device:
- Connect to the AP by scanning the QR on the display
- Check the log for AP and password
- Browse to http://192.168.4.1
- Enter your wifi SSID and password
- Click Save Settings
- The device will reboot and connect to your wireless LAN

## Enter MQTT Settings
- Browse to the web interface http://<ipaddress>
- Click Configuration > MQTT Settings
- Enter the broker IP or hostname
- Optionally enter the MQTT username and password
- Click Save Settings
- Click Main Menu > Reboot to restart and activate the new settings

The device will now connect to your MQTT broker.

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