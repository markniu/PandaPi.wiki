##                         Board connector view

Here is the [Schematic](https://gitee.com/markyue/pandapi_wiki/raw/master/imges/doc/Schematic_PandaPiV2.8.pdf).

![connector](https://gitee.com/markyue/pandapi_wiki/raw/master/imges/V28/22140943.jpg)

![config](https://gitee.com/markyue/pandapi_wiki/raw/master/imges/V28/75747.jpg)

config drivers tmc2209: 
* plug in the MS0 and MS1 jumppers
* do not plug in the diag pin of the driver

## 2. connect to LCD128*64:
support 2 type of LCD128*64: 
* Creality UniversalLCD128*64
* RepRapDiscount Full Graphic Smart Controller

### 1)connect to Creality UniversalLCD128*64(ender3 CR-10):
exp1---->exp1

exp2---->exp2

### 2)connect to RepRapDiscount Full Graphic Smart Controller
exp1---->exp1

exp2---->exp2

The notch connectors on this LCD panel are reversed. Cut the notches on the cable and insert them upside down.
<img width="500"  src="https://gitee.com/markyue/pandapi_wiki/raw/master/imges/reprap.jpg"/> 

### 2)configure
disabled the "DGUS_LCD_UI_PANDAPI" in the Configuration.h by adding `//` , the default configuration is for serial screen.

`//#define DGUS_LCD_UI_PANDAPI`

## 3. Fans:

name | 24V | 3V-20v |  | gcode control  |
--- | --- | --- | --- | --- 
FAN0 | 	Fan0a | Fan0b | hotend | it will be opened automatically if the temperature of Hotend0 is higher than 60°C.
FAN1 |  Fan1a | Fan1b | model cooler | M106: Set Fan Speed 0~255, E.g "M106 P0 S255"
FAN2 | 	Fan2a | Fan2b | for motor driver | it will be opened automatically if the driver is working.
FAN3 | 	Fan3a | Fan3b | model cooler | M106: Set Fan Speed 0~255,M107: Fan Off. E.g "M106 P1 S255"

   Because the MCU control all the Fans and heaters,and it can not be changed by the marlin code. if you want to re-define them the best way is to re-splice the fan connectors.

## 4. proximity sensor
   sorry for that there is a litte bug hardware for the proximity for the V2.8 2021/2 (ordered before 2021/3/12),and you need to remove one resistor like the following.
   <img width="1300"  src="https://gitee.com/markyue/pandapi_wiki/raw/master/imges/V28/1120.jpg"/> 

