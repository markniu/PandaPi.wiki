## Wiring 
 [BIGTREETECH TMC2209 driver](https://www.biqu.equipment/collections/stepper-motor-board/tmc2209)

 [TMC2209 datasheet](https://www.trinamic.com/fileadmin/assets/Products/ICs_Documents/TMC2209_Datasheet_V103.pdf) 

* **Enable Uart control**

![tmc2209](https://raw.githubusercontent.com/markniu/PandaPi/master/doc/image/uart.jpg) 

* **Close sensorless homing**, if use X/Y endstops, please following this steps to close sensorless homing

![tmc2209](https://raw.githubusercontent.com/markniu/PandaPi/master/doc/image/not_sensorless_home.jpg)

* **Open sensorless homing**

![tmc2209](https://raw.githubusercontent.com/markniu/PandaPi/master/doc/image/sensorless.jpg) 


## Configure TMC2209

1. [Edit ](https://github.com/markniu/PandaPi/wiki/How-to-Edit-Marlin-code) the "configuration.h", open the sensorless homing and X/Y driver type to TMC2209.

before:
```c
#define TMC2209_SENSORLESS_HOMING  0 
#define X_DRIVER_TYPE  A4988 
#define Y_DRIVER_TYPE  A4988 
```
after:
```c
#define TMC2209_SENSORLESS_HOMING  1 
#define X_DRIVER_TYPE  TMC2209  
#define Y_DRIVER_TYPE  TMC2209 
```
2. change baudrate to 9600

before:
```c
#define BAUDRATE 115200
```
after:
```c
#define BAUDRATE 9600
```
3. click"Save this file" and "Verify", and then "Run"

good luck!


