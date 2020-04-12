## Wemos D1 Mini

7 GPIOs are required to drive the SPI touch display. Including the Vcc, Gnd an Rst pins, a total of 10 connections need to be made to the MCU:

Pin	|Function	|ESP8266 Pin     |Config Name|Display Pin | Touch Pin
--------|---------------|----------------|-----------|------------|----------
TX	|TXD	        |TXD             |
RX	|RXD	        |RXD             |
A0	|Analog input, max 3.3V input|A0 |
D0	|Display Chip Select |GPIO16     | TFT_CS    |CS
D1	|IO, I²C SCL	     |GPIO5  
D2	|IO, I²C SDA	     |GPIO4       |
D3	|Touch Chip Select   |GPIO0      |TOUCH_CS   |           |T_CS
D4	|LED Backlight PWM   |GPIO2      |TFT_BCKL   |LED
D5	|HSPI SCK	     |GPIO14     |TFT_SCLK   |SCK        |T_CLK 
D6	|HSPI MISO	     |GPIO12     |TFT_MISO   |           |T_DO
D7	|HSPI MOSI	     |GPIO13     |TFT_MOSI   |SDI(MOSI)  |T_DIN  
D8	|Register/Data Select|GPIO15     |TFT_DC     |DC/RS
G	|Ground	|GND                     |           |GND
5V	|5V	|-                       |           |VCC
3V3	|3.3V	|3.3V                    |
RST	|Reset	|RST                     |TFT_RST    |RESET
N/C     |Not Connected| N/C              |           |~~SDO(MISO)~~|~~T_IRQ~~

MOSI and SCK are shared between the touch controller and the lcd controller.

Leave the SDO(MISO) and T_IRQ pins unconnected on the LCD.