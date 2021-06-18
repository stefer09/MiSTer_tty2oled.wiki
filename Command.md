## The Command Mode  
If a value is send from the MiSTer to the Display it is normally the **Corename**.  
To send special Data to the Display we added the "Command Mode".  
The "Command Mode" Commands can be used from outside the tty2oled script as well.  
❗ The Serial Interface on the Host must be correctly configured before you can use the "Command-Mode". ❗  
  
The "Command Mode" starts by sending **"att"** to the Display, followed by the **"Command"** and the **"Command-Parameter"**.   
  
Assume Display Interface is **/dev/ttyUSB0**. 
  
### Command "CONTRAST"  
Set Display Contrast  
`1: echo "att" > /dev/ttyUSB0`               # Is needed  
`2: echo "CONTRAST" > /dev/ttyUSB0`          # Enable **CONTRAST** Mode  
`3: echo "200" > /dev/ttyUSB0`               # Send Display Contrast Value  
  
### Command "CORECHANGE"  
Send Picture Data to the Display  
`1: echo "att" > /dev/ttyUSB0`   # Is needed  
`2: echo "CORECHANGE" > /dev/ttyUSB0`  # Enable **CORECHANGE** Mode  
`3: tail -n +4 "/path/to/picture.xbm" | xxd -r -p > /dev/ttyUSB0`   # Transfer Picture Data  
  
### Command "TEXTOUTXY"  
Show text (without using the tty2oled scripts) at Position X,Y  
`1: echo "att" > /dev/ttyUSB0`                # Is needed  
`2: echo "TEXTOUTXY" > /dev/ttyUSB0`          # Enable **TEXTOUTXY** Mode  
`3: echo "010,10,1,Text Out" > /dev/ttyUSB0`  # Show "Text Out" with Font Type  1 at Position X=10,Y=10.  
  
*Format "xxx,yy,f,[Text]"*  
| Parameter | Function |  
|:---:|:---|  
| xxx | 3 Digits X-Position 000..255 |  
| yy | 2 Digits Y-Position 00..63 |  
| f | 1 Digit Font Type,  see Font list |
| [Text] | Text to write on the Display |  
  
❗ The text starts at the bottom left of the pixel grid coordinates.  
  
**Font list**  
| Font Type No | Font Type | Font Size Width x Height, Size for Character A |
|:---:|:---|:---|  
| 0 | u8g2_font_luBS08_tf | 20x12, 8 Pixel A, Transparent |
| 1 | u8g2_font_luBS10_tf | 26x15, 10 Pixel A, Transparent |
| 2 | u8g2_font_luBS14_tf | 35x22, 14 Pixel A, Transparent |
| 3 | u8g2_font_luBS18_tf | 44x28, 18 Pixel A, Transparent |
| 4 | u8g2_font_luBS24_tf | 61x40, 24 Pixel A, Transparent |
| 5 | u8g2_font_profont12_mf | 6x12, 8 Pixel A, Non-Transparent |
| 6 | u8g2_font_profont17_mf | 9x17, 11 Pixel A, Non-Transparent |
| 7 | u8g2_font_profont22_mf | 12x22, 14 Pixel A, Non-Transparent |
| 8 | u8g2_font_profont29_mf | 16x29, 19 Pixel A, Non-Transparent |
| 9 | u8g2_font_open_iconic_all_2x_t | 16x16 Icons, Transparent |
  