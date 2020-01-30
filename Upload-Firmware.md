
Use [ESPtool.py](https://github.com/espressif/esptool) to upload the firmware and optionally a demo SPIFFS partition to the ESP8266 with 4MB internal flash:

```bash
python esptool.py --port COM# write_flash -fm dout -fs 4MB 0x0000 firmware.bin 0x00100000 spiffs.bin
```

Change `COM#` to the correct COM port, like `COM3`