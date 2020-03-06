## Wiring 
 [BIGTREETECH TMC2209 driver](https://www.biqu.equipment/collections/stepper-motor-board/tmc2209)

 [TMC2209 datasheet](https://www.trinamic.com/fileadmin/assets/Products/ICs_Documents/TMC2209_Datasheet_V103.pdf) 

1. **Enable Uart control**

![tmc2209](https://raw.githubusercontent.com/markniu/doc_test/master/imges/uart.jpg) 

2. **Set address using jumpers**
![tmc2209](https://raw.githubusercontent.com/markniu/doc_test/master/imges/115747.jpg) 

3. **sensorless pin**

**Close sensorless homing**, if use X/Y endstops, please following this steps to close sensorless homing

![tmc2209](https://raw.githubusercontent.com/markniu/doc_test/master/imges/not_sensorless_home.jpg)

**Open sensorless homing**

![tmc2209](https://raw.githubusercontent.com/markniu/doc_test/master/imges/sensorless.jpg) 


## Configure TMC2209 for Marlin1.9

1. [Edit ](https://github.com/markniu/PandaPi/wiki/How-to-Edit-Marlin-code) the "Configuration.h", open the sensorless homing and X/Y driver type to TMC2209.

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
## Configure TMC2209 for Marlin2.0.x

1. [Edit ](https://github.com/markniu/PandaPi/wiki/How-to-Edit-Marlin-code) the "Configuration.h", open the sensorless homing and X/Y driver type to TMC2209.

before:
```c
#define X_DRIVER_TYPE  A4988 
#define Y_DRIVER_TYPE  A4988 
```
after:
```c
#define X_DRIVER_TYPE  TMC2209  
#define Y_DRIVER_TYPE  TMC2209 
```
2. make sure the baudrate to 115200

```c
#define BAUDRATE 115200
```
3. Open the sensorless homing in Configuration_adv.h

before:
```c
//#define SENSORLESS_HOMING // StallGuard capable drivers only

```
after:
```c
#define SENSORLESS_HOMING // StallGuard capable drivers only

```

##  click"Save this file" and "Verify", and then "Run"

good luck!


