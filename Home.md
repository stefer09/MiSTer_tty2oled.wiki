<img width="200rem" align="right" src="images/mister_logo.svg">  

![tty2oled logo](https://github.com/venice1200/MiSTer_tty2oled/blob/main/Pictures/tty2oled_logo_120x46_blue_black.png?raw=true) is an Software Add-On for the [MiSTer FPGA](https://misterfpga.org)  
showing Text or Pictures on a (OLED) Display based on the running core.  
The Display is driven by an Arduino which is connected via USB to the MiSTer.  
  
![Video](https://github.com/venice1200/MiSTer_tty2oled/blob/main/Pictures/tty2oled_video.gif?raw=true)  
  
---
  
### 💡 The Idea 💡  
At first I had the idea to add an Display which shows only the MiSTer Logo.  
After a bit of searching I found the possibilty to get information about the actual loaded Core out of the file `/tmp/CORENAME`.  
I tried `tail -F /tmp/CORENAME` which results in error messages so I choose `cat /tmp/CORENAME` in a timed loop.  
Later the timed loop was replaced by an `inotifywait -e modify "/tmp/CORENAME"` which makes the system more reactive.  

### What is needed
* An ESP32 Controller.  If you want to use the SD Card I recommend the TTGO T8 v1.7.1
* An SSD1322 Display
* Some wires, universal PCB's, Breadboard or an build PCB
* USB Connection cable
  
### Possible Enhancements
Use an second serial port to free up the MCU's programmer port.  
~~Use an ESP32 with an SD Micro Slot for the Pictures~~ **Done**.  
~~Webserver for Logo Upload~~  **No longer needed because of the new USB-Version**  
~~Auto-Sync of Logos over Network  (Update Script?!)~~ **Done**  
  
🚧 Work in progress 🚧
