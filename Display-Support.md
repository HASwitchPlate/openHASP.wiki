Hasp-lvgl uses the [TFT_eSPI library by Bodmer](https://github.com/Bodmer/TFT_eSPI) to drive the display. So theoretically any screen supported by TFT_eSPI should work. At this time, focus is on the ubiquitous ILI9341 displays but feel free to experiment with other displays.

Only the low level hardware driver from TFT_eSPI is used to transfer the pixels to the screen. Fonts, objects, buttons etc. are handled by the littlevgl library.

## [SPI Displays][2]
- ILI9341 320x240 4-wire SPI Touch Screen:
    - Lolin TFT 2.4 Touch Shield [aliexpress][3]
    - 2.4" (SKU MSP2402) [aliexpress][4]
    - 2.8" (SKU MSP2807)
    - 3.2" (SKU MSP3218)

## [Parallel Displays][6]
- 8-bit Parallel display (ESP32 only):
    - [3.5" with Capacitive touchscreen][5] (SKU MRB3511)

*<sup>1</sup> ESP32-S2 will add support for LCD (8-bit parallel RGB/8080/6800) interface and also support for 16/24-bit parallel*

[2]: http://www.lcdwiki.com/Main_Page#Arduino_Display
[3]: https://www.aliexpress.com/item/32919729730.html
[4]: https://www.aliexpress.com/item/4000294227273.html
[5]: https://github.com/fvanroie/hasp-lvgl/wiki/ESP32-to-MRB3511-display
[6]: http://www.lcdwiki.com/Main_Page#Parallel-Port_Display

Touch Input
- XPT2046 Resistive Touch driver
- GT911 Capacitive Touch driver

## Lolin TFT 2.4"

This is the development display of choice. It has a 320x240 ILI9341 touchscreen and supports backlight dimming via PWM. The touchcontroller is a XPT2046 Resistive Touch driver. Also it is quite cheap to get.

The screen is **plug-and-play** with these MCU's:
- ESP8266:
    - Wemos D1 Mini
    - Lolin D1 Mini Pro V2.0.0
- ESP32: *(only solder the inner row)*
    - Wemos D1 Mini ESP32
    - TTGO T7 V1.3 MINI32 ESP32 (Rev1)
    - LOLIN D32 Pro V2.0.0 *using an extra TFT cable*

![TFT-LED PWM dimming](https://github.com/fvanroie/hasp-lvgl/blob/master/docs/img/tft-led-pwm.png)

To use PWM dimming, solder the TFT-LED pin to either D1, D2 or D4. **D4 is recommended** for Backlight control, as this leaves D1 and D2 available for I²C. Do *not* use D3 because it is already in use for touch.

If you have another MCU, you can still use this display using jumper cables. Or you can solder a row of headers at the bottom of the display to plug it into a breadboard.

Note that D4 on the ESP8266 D1 mini is GPIO16 on the D1 mini ESP32.