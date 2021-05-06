I am using actually (03/2021) Arduino v1.8.13 with the ESP32 Package ~~v1.0.5~~ v1.0.6.  
See here [Installation instructions using Arduino IDE Boards Manager](https://github.com/espressif/arduino-esp32/blob/master/docs/arduino-ide/boards_manager.md) how add ESP32 Support to your Arduino IDE  
  
### My Arduino IDE Settings for the TTGO-T8 v1.7.1 with 16MB Flash  
![TTGO-T8 Settings](https://github.com/venice1200/MiSTer_tty2oled/blob/main/Pictures/Arduino_1.8.13_TTGO-T8_v1.7.1_Settings.jpg)
  
### Libraries  
You need to add the [U8g2 Library](https://github.com/olikraus/u8g2) from Oli Kraus to your Arduino System.
  
### SD Card  
SD Cards can be used in SPI or SD-Bus Mode with the ESP32.  
The TTGO-T8 supports SPI and the 1-Bit SD-Bus Mode.  
One weird thing is that you need to run the `SD_MMC.begin("/sdcard", true)` command twice to get it working.  
The first command reports an error back, the second one is working fine.  
This issue is reported on some websites and be hopefully fixed in newer Releases of the ESP32 Package.  
The 4-Bit SD-Bus Mode, which is not supported by the TTGO-T8, doesn't show this weird issue.  
 
### Arduino IDE Settings for an Wemos Lolin32  
![Wemos Lolin32](https://github.com/venice1200/MiSTer_tty2oled/blob/main/Pictures/Arduino_1.8.13_Lolin32_Settings.jpg)  
  
### Arduino IDE Settings for an DevKitC v4 (Wemos Lolin D32)  
![DevKitC_v4](https://github.com/venice1200/MiSTer_tty2oled/blob/main/Pictures/Arduino_1.8.13_ESP32_DevKitC_v4_Settings.png)  
  
### Arduino IDE Settings for an ESP8266-NodeMCU v3  
![ESP8266-NodeMCU v3](https://github.com/venice1200/MiSTer_tty2oled/blob/main/Pictures/Arduino_1.8.13_ESP8266-NodeMCU_v3_Settings.png)  