
## Wiring

 Pin | [BLTOUCH](https://www.antclabs.com/) | [PandaPi](https://www.tindie.com/products/17947/)
--- | --- | --- 
3Pin | 	Brown(GND) , Red(5V) , Orange(control signal) | 5V , G(GND) , S(control signal)
2Pin | 	Black(GND) , White(Zmin) |  G(GND) , Zmin

![](https://raw.githubusercontent.com/markniu/doc_test/master/imges/104048.jpg)
![](https://raw.githubusercontent.com/markniu/doc_test/master/imges/bltouch1.jpg)
### Rearrange the position of BLTOUCH(Brown(GND), Red(5V)) cables for board V1.0.
you can rearrange the position of cables by tweezers or cutter like in the picture.
![](https://raw.githubusercontent.com/markniu/doc_test/master/imges/BLrearrange.jpg)


## note:
Because the GPIO of the Raspberry Pi is 3.3V,so need to set the BLTOUCH in 3.3v logic mode.
* **BLTOUCH2.X**:

![](https://raw.githubusercontent.com/markniu/doc_test/master/imges/BLv2.jpg)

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

![](https://raw.githubusercontent.com/markniu/doc_test/master/imges/bltouchc.jpg)

mount BLTOUCH download: https://www.thingiverse.com/thing:3584158
