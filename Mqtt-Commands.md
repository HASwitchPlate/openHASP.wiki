## Command Topics

Individual commands:
```bash
Topic                                    Payload
hasp/<nodename>/command                  <command1>
hasp/<nodename>/command/<command2>
```

JSON Commands
```bash
Topic                                    Payload
hasp/<nodename>/command/json             ['command1','command2']
```
Separate multiple commands by a comma.

### Set Attributes
Set the attribute of an object:
```bash
Topic                                    Payload
hasp/<nodename>/command                  p[0].b[1].val=100
hasp/<nodename>/command/p[0].b[2].txt    Some Text
hasp/<nodename>/command/json             ['p[0].b[1].x=120','p[0].b[2].txt="Something"']
```
Omitting the value will return the current value of that attribute

### Change Page
Change the current page:
```bash
Topic                                    Payload
hasp/<nodename>/command                  page 0
hasp/<nodename>/command/page             0
hasp/<nodename>/command/json             ['page 0']
```
Omitting the page-number will return the current page


### Dim Backlight
Change the backlight level:
```bash
Topic                                    Payload
hasp/<nodename>/command                  dim=100
hasp/<nodename>/command/dim              0
hasp/<nodename>/command/json             ['dim=50']
```
Omitting the backlight level will return the current percentage

> Note: The `dim` command depends on a GPIO pin to be connected to control the the TFT_LED backlight via a transistor. 

### Reboot
Reboot the device:
```bash
Topic                                    Payload
hasp/<nodename>/command                  reboot
hasp/<nodename>/command/reboot
hasp/<nodename>/command/json             ['reboot']
```
*Note: You can also use `restart´ instead of `reboot´

### Calibrate
Start on-screen touch calibration:
```bash
Topic                                    Payload
hasp/<nodename>/command                  calibrate
hasp/<nodename>/command/calibrate
hasp/<nodename>/command/json             ['calibrate']
```

You need to issue a soft reboot command to save the new calibration settings. If you do a hard reset of the device, the calibration settings will be lost.


### Wake Up
Simulates a touch event on the display:
```bash
Topic                                    Payload
hasp/<nodename>/command                  wakeup
hasp/<nodename>/command/wakeup
hasp/<nodename>/command/json             ['wakeup']
```

This simulates a user input event and resets the idle timer. The screen will wake up from idle if it was asleep. The idle timers are reset to 0. Can be useful to keep the screen active using external factors, like motion detection.

### Status Update
Report the status of the MCU:
```bash
Topic                                    Payload
hasp/<nodename>/command                  statusupdate
hasp/<nodename>/command/statusupdate
hasp/<nodename>/command/json             ['statusupdate']
```

The response will be posted to the state topic:
```json
    "statusupdate": {
        "status": "available",
        "espVersion": "0.0.6",
        "espUptime": 124,
        "signalStrength": -72,
        "haspIP": "10.1.0.148",
        "heapFree": 5912,
        "heapFragmentation": 7,
        "espCore": "2_6_3"
    }
```