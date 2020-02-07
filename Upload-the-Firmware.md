## Upload .bin file

Use [ESPtool.py](https://github.com/espressif/esptool) to upload the firmware and optionally a demo SPIFFS partition to the ESP8266 with 4MB internal flash:

```bash
python esptool.py --port COM# write_flash -fm dout -fs 4MB 0x0000 firmware.bin 0x00100000 spiffs.bin
```

Change `COM#` to the correct COM port, like `COM3`

## Compile in Platform IO

```
[platformio]
default_envs =
    ; Comment unneeded environments or create extra
    esp32dev
    d1mini-lolintft24
    d1mini32-lolintft24
    esp12e-st7735
```

- Check the build name you want to use in platformio.ini
- Change the COM port for that buildname to the one your device is connected to:
```
upload_port = COM3      ; Change to the correct port
monitor_port = COM3     ; Change to the correct port
```

- Go To the PlatformIO icon
- In Project Tasks choose env:<buildname> > Upload and Monitor