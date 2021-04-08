| File/Folder | Description |
| :--- | :--- |
| S60tty2oled [1] | Starter Script, must be placed in folder `/etc/init.d/` on **MiSTer** |
| tty2oled [1] | Communication Script, must be placed in folder `/usr/bin/` on **MiSTer** |
| update_tty2oled.sh | The Main Update Script |
| update_tty2oled_script.sh | The Second-Phase Update Script, downloaded by the first one which does the Update Magic |
| MiSTer_SSD1322 | The Arduino Project containing the `.ino` and `.h` file(s) |
| MiSTer_SSD1322_SD | The Arduino Project with SD Support containing the `.ino` and `.h` file(s) |
| MiSTer_SSD1322_USB | The Arduino Project "USB-Version" containing the `.ino` and `.h` file(s) |
| Pictures | Just Pictures :smiley: |
| Pictures/BMP | Logos/Pictures in BMP or another Format |
| Pictures/XBM_SD | XBM Logos/Pictures for the SD Version |  
| PCBs_and_Cases | KiCad & Gerber files for the Adapter PCB's (see subfolders) | 
| translation_picture_core.md | List to see which Picture is used for which Core |
  
**Notes:**  
[1]  
Do not forget to make the two Scripts executable after copying them to the MiSTer.  
Use `chmod +x [scriptname]` for this.