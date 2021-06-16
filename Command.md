## The Command Mode  
If a value is send to the Display it's normally the **Corename**.  
To send special Data to the Display we added the "Command Mode".  
The "Command Mode" can be used outside the tty2oled scripts as well.  
  
The "Command Mode" starts by sending "att" to the Display.  
..work in Progress  
  
Assume Display Interface is **/dev/ttyUSB0**. 
  
### CORECHANGE  
`1: echo "att" > /dev/ttyUSB0`   # Is needed  
`2: echo "CORECHANGE" > /dev/ttyUSB0`  # Enable CORECHNAGE Mode  
`3: tail -n +4 "/path/to/picture.xbm" | xxd -r -p > /dev/ttyUSB0`   # Transfer Picture Data  
  
### TEXTOUTXY  
Show text without using the tty2oled scripts  
Format "xxx,yy,s,[Text]"  
xxx = 3 Digits X-Position 000..255  
yy  = 2 Digits Y-Position 00..63  
s   = Text Size (0= 8 Pixel Font (u8g2_font_luBS08_tf), 1=10 , 2=14, 3=18, 4=24)  
  
`1: echo "att" > /dev/ttyUSB0`                # Is needed  
`2: echo "TEXTOUTXY" > /dev/ttyUSB0`          # Enable TEXTOUTXY Mode  
`3: echo "010,10,1,Text Out" > /dev/ttyUSB0`  # Show "Text Out" in Size 1 at Position 10,10.  
❗ The text starts at the bottom left of the pixel grid coordinates.  
  
### CONTRAST  
Set Display Contrast  
`1: echo "att" > /dev/ttyUSB0`               # Is needed  
`2: echo "CONTRAST" > /dev/ttyUSB0`          # Enable CONTRAST Mode  
`3: echo "200" > /dev/ttyUSB0`               # Send Display Contrast Value  
