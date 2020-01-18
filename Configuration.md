Put these options in a `/config.json` file on the SPIFFS partition:

```json
{
    "gui": {
        "theme": 0,
        "hue": 100,
        "font": "",
        "tickperiod": 50
    },
    "mqtt": {
        "group": "plates",
        "host": "",
        "port": 1883,
        "user": "",
        "pass": ""
    },
    "http": {
        "enable": true,
        "port": 80,
        "user": "admin",
        "pass": ""
    },
    "mdns": {
        "enable": true
    },
    "wifi": {
        "ssid": "yourwifissid",
        "pass": "yourwifipassword"
    },
    "hostname": "plate01"
}
```