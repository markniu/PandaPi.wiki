
* ## For Pandapi V2.5
![tmc2208](https://raw.githubusercontent.com/markniu/doc_test/master/imges/tmc2208.jpg) 

* ## Jumpers setting for uart and address of TMC2208
In TMC2208 UART mode, plugin jumpers on MS1/MS2, and keep MS3 no jumper.

* ## Configure TMC2208 for Marlin2.0.x

2. [Edit ](https://github.com/markniu/PandaPi/wiki/How-to-Edit-Marlin-code) the "Configuration.h", enable driver type to TMC2208.

before:
```c
#define X_DRIVER_TYPE  A4988 
#define Y_DRIVER_TYPE  A4988 
#define Z_DRIVER_TYPE  A4988 
#define E0_DRIVER_TYPE A4988 
```
after:
```c
#define X_DRIVER_TYPE  TMC2208  
#define Y_DRIVER_TYPE  TMC2208 
#define Z_DRIVER_TYPE  TMC2208
#define E0_DRIVER_TYPE TMC2208
```
3. make sure the baudrate to 115200

```c
#define BAUDRATE 115200
```
note: there is only one tx line and no address for tmc2208,so we can not set the motors current in different value.that's means the current value of all the motors are setted in the same value as the last motor's value, here the last motor is E0.

##  click"Save this file" and "Verify", and then "Run"




### Have fun!




