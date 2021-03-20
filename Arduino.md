I am using actually (03/2021) Arduino v1.8.13 with the ESP Package v1.0.5.  
  
My Arduino IDE Settings for my TTGO-T8 v1.7.1 with 16MB Flash  
![TTGO-T8 Settings](https://github.com/venice1200/MiSTer_tty2oled/blob/main/Pictures/Arduino_1.8.13_TTGO-T8_v1.7.1_Settings.jpg)
  
**Libraries:**  
You need to add the [U8g2 Library](https://github.com/olikraus/u8g2) from Oli Kraus to your Arduino System.
  
**SD Card**  
The SD Card can be used in SPI or SD-Bus Mode.  
The TTGO-T8 supports SPI and the 1-Bit SD-Bus Mode.  
One weird thing is that you need to run the `SD_MMC.begin("/sdcard", true)` command twice to get it working.  
The first command reports an error back, the second one is working fine.  
This is reported on some websites.  
The 4-Bit SD-Bus Mode, which is not supported by the TTGO-T8, doesn't have this weird thing.  
