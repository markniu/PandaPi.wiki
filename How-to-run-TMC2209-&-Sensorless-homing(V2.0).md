## Wiring 
 [BIGTREETECH TMC2209 driver](https://github.com/bigtreetech/TMC2209-V1.1/blob/master/manual/TMC2209-V1.1-manual.pdf)

 [TMC2209 datasheet](https://www.trinamic.com/fileadmin/assets/Products/ICs_Documents/TMC2209_Datasheet_V103.pdf) 


![tmc2209](https://raw.githubusercontent.com/markniu/doc_test/master/imges/410105910.jpg) 

## 1. **Connect Uart Tx pin**

![tmc2209](https://raw.githubusercontent.com/markniu/doc_test/master/imges/uart.jpg) 


## 2. **sensorless pin**

**disconnect sensorless homing pin**, if use X/Y endstops, please following this steps to disconnect sensorless homing pin

![tmc2209](https://raw.githubusercontent.com/markniu/doc_test/master/imges/not_sensorless_home.jpg)

**connect sensorless homing pin**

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

you can also set the current or sensitive value of the sensorless homing on the screen.
![tmc2209](https://raw.githubusercontent.com/markniu/doc_test/master/imges/100226.jpg) 

### Have fun!

[sensorless homing video](www.youtube.com/embed/cYs7UHoJdQk)


