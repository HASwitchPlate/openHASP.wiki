## Command Topics

Individual commands:
```
/hasp/<nodename>/command -m '<command1>'
/hasp/<nodename>/command/<command2>
```

JSON Commands
```
/hasp/<nodename>/command/json -m "['command1'],['command2']"
```

### Set Attributes
Set the attribute of an object:
```
/hasp/<nodename>/command -m 'p[0].b[1].val=100'
/hasp/<nodename>/command/p[0].b[2].txt -m "Text"
/hasp/<nodename>/command/json -m "['p[0].b[1].x=120'],[p[0].b[2].txt=\"Something\"]"
```
Omitting the value will return the current value of that attribute

### Change Page
Change the current page:
```
/hasp/<nodename>/command -m 'page 0'
/hasp/<nodename>/command/page -m 0
/hasp/<nodename>/command/json -m "['page 0']"
```
Omitting the page-number will return the current page


### Dim Backlight
Change the backlight level:
```
/hasp/<nodename>/command -m 'dim=100'
/hasp/<nodename>/command/dim -m 0
/hasp/<nodename>/command/json -m "['dim=50']"
```
Omitting the backlight level will return the current percentage

### Reboot
Reboot the device:
```
/hasp/<nodename>/command -m 'reboot'
/hasp/<nodename>/command/reboot
/hasp/<nodename>/command/json -m "['reboot']"
```
*Note: You can also use `restart´ instead of `reboot´

### Calibrate
Start on-screen touch calibration:
```
/hasp/<nodename>/command -m 'calibrate'
/hasp/<nodename>/command/calibrate
/hasp/<nodename>/command/json -m "['calibrate']"
```
