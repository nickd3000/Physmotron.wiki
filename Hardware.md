## Hardware and Special Memory Locations

Certain memory locations are used to control the virtual hardware of the machine

|HEX|DECIMAL|Description|
| --- | ---| --- |
|0x400|1024|Screen Mode [0:text, 1:Graphics]|
|0x401|1025|Background colour for text mode|
|0x402|1026|Scanline location|
|0x403|1027|Text Cursor x (Not implemented)|
|0x404|1028|Text Cursor y (Not implemented)| 
|0x405|1029|Screen memory offset (Tells display where screen pixels are)| 
|0x440|1088|Mouse X position 0-255|
|0x441|1089|Mouse Y position 0-255|
|0x442|1090|Mouse left Button (Not implemented yet)|
|0x443|1091|Mouse right Button (Not implemented yet)|
|0x446|1094|Joy Up (Arrow key)|
|0x447|1095|Joy Down (Arrow key)|
|0x448|1096|Joy Left (Arrow key)|
|0x449|1097|Joy Right (Arrow key)|
|0x44A|1098|Joy Fire 1|
|0x44B|1099|Joy Fire 2|
|0x600|1536|Font Location|
|0xA00|2560|Text Mode character data|
|0x1000|4096|Screen Pixel Location (After reset)|
|0x11000|69632|Program load location|



