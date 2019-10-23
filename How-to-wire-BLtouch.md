
## Wiring

 Pin | BLTOUCH | PandaPi Shield
--- | --- | --- 
3Pin | 	Brown(GND) , Red(5V) , Orange(control signal) | 5V , G(GND) , S(control signal)
2Pin | 	Black(GND) , White(Zmin) |  G(GND) , Zmin

![](https://raw.githubusercontent.com/markniu/PandaPi/master/doc/104048.jpg)
### Rearrange the position of BLTOUCH(Brown(GND), Red(5V)) cables.
you can rearrange the position of cables by tweezers or cutter like in the picture.
![](https://raw.githubusercontent.com/markniu/PandaPi/master/doc/BLrearrange.jpg)


## note:
Because the GPIO of the Raspberry Pi is 3.3V,so need to set the BLTOUCH in 3.3v logic mode.
* BLTOUCH2.X:
cut here for 3.3V logic 

![](https://raw.githubusercontent.com/markniu/PandaPi/master/doc/BLv2.jpg)

* BLTOUCH3.X:

Logic Voltage Free,no need to change anything.