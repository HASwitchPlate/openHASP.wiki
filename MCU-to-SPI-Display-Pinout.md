## Wemos D1 Mini

7 GPIOs are required to drive the SPI touch display:

Pin	|Function	|ESP8266 Pin          |Display Pin | Touch Pin
--------|---------------|----------------------|------------|----------
TX	|TXD	        |TXD                   |
RX	|RXD	        |RXD                   |
A0	|Analog input, max 3.3V input	|A0    |
D0	|Display Chip Select |GPIO16      |CS  |
D1	|IO, I²C SCL	     |GPIO5       |
D2	|IO, I²C SDA	     |GPIO4       |
D3	|Touch Chip Select   |GPIO0       |            |T_CS
D4	|LED Backlight PWM   |GPIO2       |LED
D5	|HSPI SCK	     |GPIO14      |SCK         |T_CLK 
D6	|HSPI MISO	     |GPIO12      |SDO(MISO)   |T_DO
D7	|HSPI MOSI	     |GPIO13      |SDI(MOSI)   |T_DIN  
D8	|Register/Data Select|GPIO15      |DC/RS
G	|Ground	|GND                      |GND
5V	|5V	|-                        |VCC
3V3	|3.3V	|3.3V                     |
RST	|Reset	|RST                      |RESET
N/C     |Not Connected| N/C               |            |T_IRQ