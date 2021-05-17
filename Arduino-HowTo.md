# HowTo Build the Arduino Program  
  
### Conventions:  
Sketch = Arduino Code/Programm  
  
### Windows:  
Create Project Directories, I have chosen "Desktop".  
`C:\Users\testuser\Desktop\tty2oled`  
`C:\Users\testuser\Desktop\tty2oled\sketch`  
`C:\Users\testuser\Desktop\tty2oled\sketch\libraries`  
  
Download the Arduino IDE from https://www.arduino.cc/en/software.  
Actual is **v1.8.15** (05/2021). I chose the ZIP format.  
https://downloads.arduino.cc/arduino-1.8.15-windows.zip  
  
Unzip all including root folder **arduino-1.8.15** to Project base folder  
`C:\Users\testuser\Desktop\tty2oled`  
  
Start "arduino.exe" from  
`C:\Users\testuser\Desktop\tty2oled\arduino-1.8.15`  
  
Aknowledge Firewall Request if appears.  
  
Open Arduino-IDE Menu **"File->Preferences"**  
Your default Sketchbook Folder is currently `C:\Users\testuser\Documents\Arduino`.  
Replace it with `C:\Users\testuser\Desktop\tty2oled\sketch`.  
  
Add https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json  
to "Additional Boards Manager URL's"  
  
Enable "Show verbose output during:" the options "compilation" and "upload"  
Enable "Display Line Numbers"  
  
Click OK  
  
Just to be safe, Restart Arduino once and check the settings.  
  
Adding the ESP32 Board to Arduino  
Open Arduino-IDE Menu "Tools -> Board -> Boards Manager...".  
Type "ESP32" into the search field and after a while you should see the package to install.  
Choose latest Version (1.0.6 in May 2021) and click "Install".  
Wait until it's finished and "Close" the Window.  
The "Package" is installed into "C:\Users\testuser\AppData\Local\Arduino15"  
  
Adding the U8g2 Library to Arduino  
Open Arduino-IDE Menu "Sketch -> Include Library -> Manage Libraries..."  
Type "U8g2" into the search field and after a while you should see the Library to install.  
Choose latest Version (Version 2.28.10 in May 2021) and click "Install".  
Wait until it's finished and "Close" the Window.  
The Library is installed into "C:\Users\testuser\Desktop\tty2oled\sketch\libraries"  
  
Download tty2oled Github content  
https://github.com/venice1200/MiSTer_tty2oled/archive/refs/heads/main.zip  
Open the ZIP  
Open the Root Folder "MiSTer_tty2oled-main"  
Extract the Sketch/Program folder you like to "C:\Users\testuser\Desktop\tty2oled\sketch"  
  
Start or Restart Arduino again  
Open Arduino-IDE Menu "File -> Sketchbook", you should see the extracted Sketches in the Menu.  
Choose the one you like to use, here MiSTer_SSD1322_USB.  
Go to Line 87 and uncomment one "USE_xxx" for your Board, here "USE_TTGOT8", by removing the "//" in front of.  
Make sure  ONLY ONE "USE_xxx" is uncommented.  
The setting is for choosing the correct settings for the SPI Display connection.  
  
Open Arduino-IDE Menu "Tools -> Board -> ESP32-> ESP32 Dev Module" if you use an "TTGO T8"  
Choose another ESP32 from the List if you use a different Device.   
At the bottom of the Arduino Window you should see which device was selected.  
Open Arduino-IDE Menu "Tools" and double check the Device and the Devices "Capabilities".  
My TTGO-T8 has 16MB Flash so I change "Flash Size" from 4MB to 16MB.  
  
As I use currently an Lolin32 ESP32 I switch to "Wemos Lolin 32".  
  
Click on "Verify"  
You should see "Compiling Sketch" with a lot output...  
If you see "Done compiling" you are ready for the Upload.  
If there are errors double check the HowTo.  
  
Now you can connect your ESP.  
Your Windows Device Manager should show an COM Device called "Silicon Labs CP210x USB to UART Bridge" with the COM Port No. in Brackets, here COM15.  
If the ESP is not identified go to https://www.silabs.com/developers/usb-to-uart-bridge-vcp-drivers .  
Under "Downloads" download the CP210x Universal Windows Driver (v10.1.10) ZIP file.  
Direct Link: https://www.silabs.com/documents/public/software/CP210x_Universal_Windows_Driver.zip  
Install the drivers for the Device (not explained here).  
  
Open Arduino-IDE Menu "Tools -> Port" and select the Device's serial Port, here COM15.  
The selected Port should be shown now the bottom of the Arduino Window.  
  
Click on "Upload"  
You should see "Compiling Sketch" with a lot output...  
After "Compiling..." you should the "Uploading..." and hopefully "Done uploading".  
  
If your Display shows "MiSTer FPGA by Sorgelig" with an SD or USB Icon in the right/upper corner   
you can open the Serial Monitor and test your Display.