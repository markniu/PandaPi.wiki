
## Wiring

 Pin | [BLTOUCH](https://www.antclabs.com/) | [PandaPi](https://www.tindie.com/products/17947/)
--- | --- | --- 
3Pin | 	Brown(GND) , Red(5V) , Orange(control signal) | 5V , G(GND) , S(control signal)
2Pin | 	Black(GND) , White(Zmin) |  G(GND) , Zmin

V2.5

![](https://gitee.com/markyue/pandapi_wiki/raw/master/imges/25_bltouch.jpg)

V2.8

![](https://gitee.com/markyue/pandapi_wiki/raw/master/imges/V28/6161450.png)

* **BLTOUCH3.X**:

Logic Voltage Free,no need to change anything.

## Configure software  

1. [Edit ](https://github.com/markniu/PandaPi/wiki/How-to-Edit-Marlin-code) the "configuration.h", find the BLtouch and enable it like the following

before:
```c
// #define BLTOUCH
```
after:
```c
 #define BLTOUCH
```
## Calibrating BLTouch from LCD display controls (Marlin1.x)

![](https://gitee.com/markyue/pandapi_wiki/raw/master/imges/bltouchc.jpg)

mount BLTOUCH download: https://www.thingiverse.com/thing:3584158
