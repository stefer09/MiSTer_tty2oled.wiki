### Current  
**An ESPxx is using up to ~200mA of current, the SSD1322 up to ~150mA. This all depends on the quality of used boards, workload, shown pixels and so on.**
**Please keep this in mind when connecting all this stuff to MiSTer's USB port, especially when using passive USB hubs in connection with other devices, like keyboards, mices, joysticks ... A single _originating_ USB port delivers a current of 500mA maximum.**
  
### 4SPI  
Most of the SSD1322 Displays can handle more than one Communication Interface/Protocol like 3SPI, 4SPI, 80xx or 68xx.  
Make sure your Display supports the **4SPI Mode** or can be modified for this.  
Normally you just need to replace one 0 Ohm resitor (see R5/R6 below) or open/close a solder bridge.  
  
### Connection Scheme TTGO-T8 and SSD1322 OLED  
  
![Connection Scheme TTGO-SSD1322](https://github.com/venice1200/MiSTer_tty2oled/blob/main/Pictures/Connection_Scheme_TTGO-SSD1322.jpg?raw=true)
  
| OLED SSD1322 | ESP32 TTGO-T8 | Function |
| :---: | :---: | :---: |
| 1 | GND | GND/VSS|
| 2 | 3.3V | Power/VDD|
| 3 | | NC |
| 4 | 18 | SPI SCLK |
| 5 | 23 | SPI MOSI |
| 6 | | NC |
| 7 | | GND |
| 8 | | GND |
| 9 | | GND |
| 10 | | GND |
| 11 | | GND |
| 12 | | GND |
| 13 | | GND |
| 14 | 25 | OLED DC |
| 15 | 27 | OLED RST |
| 16 | 26 | OLED CS |

See also https://forum.arduino.cc/index.php?topic=500292.msg3414630#msg3414630  
  
### Connection Scheme Lolin32 (Wemos) and SSD1322  
![Connection Scheme Lolin32 Wemos-SSD1322](https://github.com/venice1200/MiSTer_tty2oled/blob/main/Pictures/Connection_Scheme_ESP32-Lolin32-Wemos-SSD1322.jpg)  
  
### Connection Scheme NodeMCU and SSD1322  
![Connection Scheme NodeMCU-SSD1322](https://github.com/venice1200/MiSTer_tty2oled/blob/main/Pictures/Connection_Scheme_NodeMCU-SSD1322.jpg)  
  
### Connection Scheme Devkitc V4 and SSD1322  
![Connection Scheme Devkitc_v4-SSD1322](https://github.com/venice1200/MiSTer_tty2oled/blob/main/Pictures/Connection_Scheme_DevKitC_v4-SSD1322.jpg)  
  
### Connection Scheme Lolin32 (Non Wemos) and SSD1322  
❗ This MCU uses an CH340 USB-Serial Chip which is currently not supported from the MiSTer.  
![Connection Scheme Lolin32 Non Wemos-SSD1322](https://github.com/venice1200/MiSTer_tty2oled/blob/main/Pictures/Connection_Scheme_ESP32-Lolin32-Non-Wemos-SSD1322.jpg)  
  
### Connection Scheme NodeMCU and SSD1322 (NewHaven)  
Thanks to stefer09  
![Connection Scheme NodeMCU-SSD1322NH](https://github.com/venice1200/MiSTer_tty2oled/blob/main/Pictures/Connection_Scheme_NodeMCU-SSD1322_NewHaven_Displays.jpg.png)