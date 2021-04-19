## 💥 Install & Update Script for the USB-Version 💥  
  
🤘  ojaksch created Scripts for Installation and Updating of the tty2oled files and pictures for the **USB-Version** 🤘   
  
## Installation  
1. At first run the command  
  `wget https://raw.githubusercontent.com/venice1200/MiSTer_tty2oled/main/update_tty2oled.sh -O /media/fat/Scripts/update_tty2oled.sh`  
  from the  MiSTer's command line (F9) or from an ssh session to download the Main tty2oled update Script to the MiSTer's Script Folder.  
  
2. After the Script is downloaded, start it from the MiSTer's Script Menu, the MiSTer's command line (F9)  
  or an ssh session using the command `/media/fat/Scripts/update_tty2oled.sh`.  
  
3. Run the Updater from time to time to check for new pictures and maybe Script Updates  
  
4. All needed files and pictures are downloaded to the right places and the correct permissions are set.  
 
## INI File
The new Version (2021-04-15) of the Installer/Updater use the INI file `/media/fat/Scripts/tty2oled.ini`.  
The INI file is downloaded from the new Main Installer Script automatically if you start it for the first time.   
Update your Installer by **re-downloading** the Main updater (see Installation).
The file contains variables and options. Mainly for the different scripts to use the same variables for path handling. 
  
Option `OVERWRITE`: you can decide if new version of pictures "overwrites" existing ones or not.  
If it's set to `no` old pictures will not be overwritten. **<= default setting**  
If it's set to `yes` old pictures will be overwritten.  
  
Option `USBMODE`: set to "yes" to Support the USB Version, set to "no" for SD and Standard Version  
  
## Problems  
If you run into Problems try to re-install from scratch.  
Use the command  
`rm /etc/init.d/S60tty2oled; rm /usr/bin/tty2oled; rm -R /media/fat/tty2oledpics/; rm /media/fat/Scripts/update_tty2oled.sh; rm /media/fat/Scripts/tty2oled.ini;`  
to remove any tty2oled related files and folders.  
  
## Report Problems  
Report Problems in the [Forum's Add-On Thread](https://misterfpga.org/viewtopic.php?f=9&t=1887).  
  
❗ If you want to be safe, make a backup of your previously used files and folders before you run the installer over your setup ❗  
