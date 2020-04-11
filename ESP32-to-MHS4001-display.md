6 GPIOs are required to drive the SPI display. Another GPIO are needed for the I²C touch sensor. Including the Vcc, Gnd an Rst pins, a total of 12 connections need to be made to the MCU:

Pin	|Function	|ESP32 P  in     |Config Name|Display Pin |
--------|---------------|----------------|-----------|------------|
1     |Module Power 3.3V   |3.3V       |
2     |Module Power 5v     |5       |
3     | Not connected      |           |           |NC
4     |LED Backlight PWM *5V*   |           |TFT_BCKL   |BL
5     | Not connected      |           |           |NC
6     |Module Ground	   |GND        |           |GND
7-8   | Not connected      |           |           |NC
9     |Module Ground	   |GND        |           |GND
10    | Not connected      |           |           |NC
12-13 | Not connected      |           |           |NC
14    |Module Ground       |GND        |           |GND
15-16 | Not connected      |           |           |NC
17    |Module Power        |3.3V       |
18    |Data Command control pin|GPIO15 |TFT_DC     |RS
19    |SPPI Master Out Slave In|GPIO33    |TFT_MOSI   
20    |Module Ground	     |GND        |           |GND
21    |Touch Panel Slave Out|GPIO33    |TFT_MISO   
22    |LCD Reset pin       |GPIO32     |TFT_RST  
23    |SPI Clock           |GPIO5      |TFT_SCLK 
24    |Chip select control pin|GPIO33  |TFT_CS   
25    |Module Ground	   |GND        |         
26    |Touch Chip Select   |GPIO34     |TOUCH_IRQ

By default, pin 2 is connected to 5V and the display backlight LED is always on. In order to control the brightness of the backlight, you need to add a PNP transistor between pin 5 and the GPIO.

SPI MISO, MOSI and SCLK are shared between the touch controller and the lcd controller.