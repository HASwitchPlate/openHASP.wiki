## Index

- [The font looks tiny](#the-font-looks-tiny)
- [How to use Fontawesome icons?](#how-to-use-fontawesome-icons)

## The font looks tiny

The out-of-the box font is Unscii 8pt. The reason is this font takes up very little space in memory and on flash. This default font is just intended to get the device setup, then you can Upload your own .zi font.

## How to use Fontawesome icons?

Upload another .zi file named fontawesome00.zi of the same point size as the normal text .zi font. e.g. If your custom font is arial24.zi, you should also add a fontawesome24.zi file.

## How to remove files from SPIFFS

There is no native file browser provided yet, as this currently is low on the priority list.

However, you can upload the 3KB edit.htm.gz file from the ESP32 FSBrowser repository to SPIFFS
Download it from: https://github.com/espressif/arduino-esp32/blob/master/libraries/WebServer/examples/FSBrowser/data/edit.htm.gz

When the edit.htm.gz file is present on Spiffs you will see an additional File Browser button on the Main Webpage. Using that webpage, you can right-click and delete files.
