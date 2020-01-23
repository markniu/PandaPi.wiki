
![board diagram](https://raw.githubusercontent.com/markniu/PandaPi/master/doc/image/44915.jpg)
![board diagram](https://raw.githubusercontent.com/markniu/PandaPi/master/doc/image/pandapi_gpio.jpg)
* ## Hardware resources v1.0 
RaspberryPi | Pi 4B/3B/3B+  | .
--- | --- | --- 
Extruders | 	1 | 	 
Controlled Fans | 	3	 |  FAN0:hotend cooler,it will be opened if the temperature is higher than 60°C.FAN1:model cooler, controlled by the gcode file or gcode command, M106: Set Fan Speed "M106 S255", M107: Fan Off.FAN2:board cooler,If the driver is working, it will be opened.
Heaters   | 	2	 |  
Endstops   | 	3	 | 
Temp sens   | 	2	 |  100K NTC (thermal resistance)	
SWD   | 	1	 | STlinkV2
Serial port chip   | 	CH340G	 | 
stepper driver   |  4*(TMC2209/TMC2208/A4988/TMC2130)	 | Modular, replaceable,uart for TMC2209 sensorless endstop
Input   | 	9~35V 20A max	 | power both the board and the Raspberry Pi
heater Output   | 	15Amax	 | 
MCU   | 	stm32	 |  
LCD   | 	Graphic128*64/CrealityLCD128*64/HDMI	 | 
on board FAN   | 	silent 24V self auto controlled	 | 
Spacer screw   | 	Nylon spacer screw	 | 
filament detect pin    | 	  reuse the SWD pin   | 	
Bed leveling    | 	  BLtouch  | 	
Protection    | 	 4 autorecovery fuses and isolation components  | 	 on board for over-current and reverse polarity protection for board,drivers,raspberry pi.


