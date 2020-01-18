# Upload Firmware

Use this commando to upload the firmware and SPIFFS partition to the ESP8266 with 4MB internal flash:

```bash
python esptool.py --port <COMport#> write_flash -fm dout -fs 4MB 0x0000 firmware.bin 0x00100000 spiffs.bin
```

Change `<COMport#>` to the correct COM port, like `COM3`