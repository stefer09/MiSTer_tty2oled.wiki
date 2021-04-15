## 💥 Install & Update Script for the USB-Version 💥  
  
🤘  ojaksch created Scripts for Installation and Updating of the tty2oled files and pictures for the **USB-Version** on the MiSTer 🤘   
  
* At first run the command  
  `wget https://raw.githubusercontent.com/venice1200/MiSTer_tty2oled/main/update_tty2oled.sh -O /media/fat/Scripts/update_tty2oled.sh`  
  from the  MiSTer's command line (F9) or from an ssh session, which downloads the Main tty2oled update-script to the MiSTer's Script Folder.  
  
* After the Script is downloaded, start it from the MiSTer's Script Menu, the MiSTer's command line (F9)  
  or an ssh session typing in `/media/fat/Scripts/update_tty2oled.sh`.  
  
* Run the Updater from time to time to check for new pictures and maybe Script Updates  
  
All needed files and pictures are downloaded and the correct permissions are set.  
  
❗ Just to be safe, make a backup of your previously used files and folders before you run the installer over your setup❗  

The new version (2021-04-15) of the Installer/Updater using an INI file with some variables and options.  
Mainly used for the different scripts to use the same variables for path handling.  
Update your Installer by **re-load** the Main updater.
  
One User option is `OVERWRITE` which you can use to decide if new picture versions "overwrites" existing ones or not.  
If it's set to `no` old pictures will not be overwritten.  
If it's set to `yes` old pictures will be overwritten.  
  
## Problems  
If you run into Problems try to re-install from scratch.  
Use the command  
`rm /etc/init.d/S60tty2oled; rm /usr/bin/tty2oled; rm -R /media/fat/tty2oledpics/; rm /media/fat/Scripts/update_tty2oled.sh; rm /media/fat/Scripts/tty2oled.ini;`  
to remove any tty2oled related files and folders.  
  
## Report Problems  
Report Problems in the [Forum's Add-On Thread](https://misterfpga.org/viewtopic.php?f=9&t=1887).