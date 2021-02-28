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

![TFT-LED PWM dimming](https://github.com/fvanroie/hasp-lvgl/blob/master/docs/img/tft-led-pwm.png)

Note that D4 on the ESP8266 D1 mini is GPIO16 on the D1 mini ESP32.