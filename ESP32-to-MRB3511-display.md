## ESP32 to MRB3511 parallel display

15 GPIOs are required to drive the 8-bit parallel display. Another 3 GPIOs are needed for the I²C touch sensor. Including the Vcc, Gnd an Rst pins, a total of 21 connections need to be made to the MCU:

Pin	|Function	|ESP32 P  in     |Config Name|Display Pin | Touch Pin
--------|---------------|----------------|-----------|------------|----------
TX	|TXD	        |TXD             |
RX	|RXD	        |RXD             |
A0	|Analog input, max 3.3V input|A0 |
D0	|Display Chip Select |GPIO16     |TFT_CS     |CS
D1	|IO, I²C SCL	     |GPIO22     |TOUCH_SCL  |           |TOUCH_SCL
D2	|IO, I²C SDA	     |GPIO21     |TOUCH_SDA  |           |TOUCH_SDA
34	|Touch Chip Interrupt|GPIO34     |TOUCH_IRQ  |           |T_IRQ
5	|LED Backlight PWM   |GPIO5      |TFT_BCKL   |LED
33	|Chip select control pin|GPIO33  |TFT_CS     |  |
15	|Data Command control pin|GPIO15 |TFT_DC     |  |
32	|TFT Reset pin       |GPIO32     |TFT_RST     |  |
4	|Write strobe control pin|GPIO04 |TFT_WR     |  |
2	|Read strobe control pin |GPIO02 |TFT_RD     |  |
12	|                    |GPIO12     |TFT_D0     |  |
13	|                    |GPIO13     |TFT_D1     |  |
26	|                    |GPIO26     |TFT_D2     |  |
25	|8-bit parallel data |GPIO25     |TFT_D3     |  |
17	|                    |GPIO17     |TFT_D4     |  |
16	|                    |GPIO16     |TFT_D5     |  |
27	|                    |GPIO27     |TFT_D6     |  |
14	|                    |GPIO14     |TFT_D7     |  |
G	|Ground	|GND                     |           |GND
5V	|5V	|-                       |           |VCC
3V3	|3.3V	|3.3V                    |
RST	|Reset	|RST                     |TFT_RST    |RESET
N/C     |Not Connected| N/C              |           |~~SDO(MISO)~~|~~T_IRQ~~

MOSI and SCK are shared between the touch controller and the lcd controller.

Leave the SDO(MISO) and T_IRQ pins unconnected on the LCD.