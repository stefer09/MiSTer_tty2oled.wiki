Welcome to the MiSTer_tty2oled wiki!
  
## tty2oled [![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
Software Add-On for the [MiSTer FPGA](https://github.com/MiSTer-devel) showing Text or Pictures based on the running core on a (OLED) Display.  
The Display is driven by an Arduino which is connected via USB to the MiSTer.  
 
![Case with OLED](https://github.com/venice1200/MiSTer_tty2oled/blob/main/Pictures/Case_with_OLED_small.jpg?raw=true)
  
![tty2oled connection](https://github.com/venice1200/MiSTer_tty2oled/blob/main/Pictures/OLED_Connection.jpg?raw=true)
  
### The Idea
At first I had the idea to add an Display which shows only the MiSTer Logo.  
After a bit of searching I found the possibilty to get information about the actual loaded Core out of the file `/tmp/CORENAME`.  
I tried `tail -F /tmp/CORENAME` which results in error messages so I choose `cat /tmp/CORENAME` in a timed loop.  
Later the timed loop was replaced by an **inotifywait -e modify "/tmp/CORENAME"** which makes the system more reactive.  
  
### Realizing
I tested an USB (-Serial) connection between an Arduino  
and the MiSTer (not MiSTer's [User Port (Serial IO)](https://github.com/MiSTer-devel/Main_MiSTer/wiki/User-Port-(Serial-IO)))  
as this is an standard communication feature on Arduino's and easy to use.  
And USB Ports are available for most of the MiSTer users is some way.  
My ATMega 1284 with an FTDI Serial Adapter was sucessfully detected as `/dev/ttyUSB0` by the MiSTer.  
Later I used an ESP32 with an CP21xx Chip because of storage and speed.  
My actual Display is an 3.12" SSD1322-OLED with 256x64 Pixel connected via SPI to the ESP32 MCU.  
  
**Arduino**  
For the Arduino Code you need to add this Library https://github.com/olikraus/u8g2 to your Arduino System.  
This Library needs the pictures in [XBM](https://en.wikipedia.org/wiki/X_BitMap) Format. I use [Krita](https://krita.org/) for converting.  
Just open your **B/W Picture** file and save it as XBM. See the Arduino Code [`logo.h`](https://github.com/venice1200/MiSTer_tty2oled/blob/main/MiSTer_SSD1322/logo.h) file for details.  
The included XBM Pictures are converted to an max Size of 256x64 Pixel.  
The Arduino Code can be easily adapted to other Displays, Display-Libraries or Arduino's.  
There is a lot of commented code in the files. I will clean it up step by step.  

**MiSTer**  
On the MiSTer you need two scripts.  
The first script `/etc/init.d/S60tty2oled` is an starter script for the second script `/usr/bin/tty2oled`  
which handles the communication to the Arduino via the USB-Serial tty device.  
After copying the two scripts to the MiSTer make them executable using **chmod +x [scriptname]**.
  
### Demo Videos
Video Part 1: https://imgur.com/a/JOnaKPq  
Video Part 2: https://imgur.com/gallery/Ek9oFN1  
  
### Ideas
Use an second serial port to free up the MCU's programmer port.  
~~Use an ESP32 with an SD Micro Slot for the Pictures~~ **DONE**.  
Webserver for Logo Upload  
Auto-Sync of Logos over Network  
  
...work in progress  .
