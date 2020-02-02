## Wemos D1 Mini

Pin	|Function	|ESP8266 Pin          |Display Pin | Touch Pin
--------|---------------|----------------------|------------|----------
TX	|TXD	        |TXD                   |
RX	|RXD	        |RXD                   |
A0	|Analog input, max 3.3V input	|A0    |
D0	|IO	        |GPIO16                |CS |
D1	|IO, I²C SCL	|GPIO5                 |
D2	|IO, I²C SDA	|GPIO4                 |
D3	|IO             |GPIO0                 |       | T_CS
D4	|IO, 10k Pull-up, BUILTIN_LED |GPIO2   |LED
D5	|HSPI SCK	|GPIO14                   |SCK         |T_CLK 
D6	|HSPI MISO	|GPIO12                   |SDO(MISO)   |T_DIN  
D7	|HSPI MOSI	|GPIO13                   |SDI(MOSI)   |T_DO  
D8	|IO, SS	|GPIO15   |DC/RS
G	|Ground	|GND                      |GND
5V	|5V	|-                        |VCC
3V3	|3.3V	|3.3V                     |
RST	|Reset	|RST                      | RESET
N/C     |Not Connected| N/C               |            |T_IRQ