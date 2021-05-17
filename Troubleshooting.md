Content:
* [[ttyUSBx Serial Port|Troubleshooting#ttyusbx-serial-port]]
* [[OLED Solder Points|Troubleshooting#oled-solder-points]]  
* [[4-SPI Mode|Troubleshooting#4spi]]
  
### ttyUSBx Serial Port  

If you run dmesg on the MiSTer's command line (cli, ssh) you should see output similar to the below:
  
`[    1.118601] usb 1-1.1: New USB device found, idVendor=10c4, idProduct=ea60, bcdDevice= 1.00`  
`[    1.118612] usb 1-1.1: New USB device strings: Mfr=1, Product=2, SerialNumber=3`  
`[    1.118619] usb 1-1.1: Product: CP2104 USB to UART Bridge Controller`  
`[    1.118626] usb 1-1.1: Manufacturer: Silicon Labs`  
`[    1.118632] usb 1-1.1: SerialNumber: 0212C4A8`  
`[    1.119909] cp210x 1-1.1:1.0: cp210x converter detected`  
`[    1.122272] usb 1-1.1: cp210x converter now attached to ttyUSB0`  
  
If you have **only one Device** connected to the MiSTer which creates an ttyUSBx Device on the MiSTer  
the last line shows the MiSTer's `ttyUSBx` Interface which is connected to your ESP.  
  
The **CP2104 USB to UART Bridge** is the USB-Serial Chip on the ESP (TTGO-T8 here).  
Other **UART Bridge** possibilities, depending on your Hardware, are **FTDI232** or **CH340**.  
❗**NOTE**❗ The **CH340** is currently (05/2021) not supported by the MISTer.  
  
### OLED Solder Points  
Make sure you solder OLED Pin 1 😉 to GND and Pins 7-13 as well.  
See [[Electrical-Connection|Electrical#connection-scheme-ttgo-t8-and-ssd1322-oled]].  
  
### 4SPI  
Make sure your Display supports the 4-SPI Mode.  
See [[Electrical-4SPI|Electrical#4spi]].  
