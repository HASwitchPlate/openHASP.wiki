14 GPIOs are required to drive the 8-bit parallel display. Another 3 GPIOs are needed for the I²C touch sensor. Including the Vcc, Gnd an Rst pins, a total of 20 connections need to be made to the MCU:

Pin	|Function	|ESP32 P  in     |Config Name|Display Pin | Touch Pin
--------|---------------|----------------|-----------|------------|----------
1	|Chip select control pin|GPIO33  |TFT_CS     |CS |
2	|Data Command control pin|GPIO15 |TFT_DC     |RS |
3	|Write control pin   |GPIO04 |TFT_WR     |WR |
4	|Read control pin    |GPIO02 |TFT_RD     |RD |
5	|LCD Reset pin       |GPIO32     |TFT_RST    |RST|
6	|                    |GPIO12     |TFT_D0     |D0 |
7	|                    |GPIO13     |TFT_D1     |D1 |
8	|                    |GPIO26     |TFT_D2     |D2 |
9	|8-bit parallel data |GPIO25     |TFT_D3     |D3 |
10	|                    |GPIO17     |TFT_D4     |D4 |
11	|                    |GPIO16     |TFT_D5     |D5 |
12	|                    |GPIO27     |TFT_D6     |D6 |
13	|                    |GPIO14     |TFT_D7     |D7 |
14-21   |Not used, don't connect| NC     |           |D8-15 |
22	|Module Ground	     |GND        |           |GND
23	|LED Backlight PWM   |GPIO5      |TFT_BCKL   |BL
24-25	|Module Power        |-          |           |VDD
26-27	|Module Ground	     |GND        |           |GND
28-29   | Not connected      |           |           |NC
30	|IO, I²C SDA	     |GPIO21     |TOUCH_SDA  |           |SDA
31	|Touch Chip Interrupt|GPIO34     |TOUCH_IRQ  |           |INT
32      | Not connected      |           |           |NC
33	|Touch IC Reset      |           |           |           |3.3V
34	|IO, I²C SCL	     |GPIO22     |TOUCH_SCL  |           |SCL

You need to desolder the 0R resistor on the back side of the panel from the 16-bit position. Then resolder the 0R resistor in the 8-bit position.

There are no pins shared between the touch controller and the lcd controller.