

<img width="450"  src="https://gitee.com/markyue/pandapi_wiki/raw/master/imges/pinmap.jpg"/>

### pins_PANDA_PI.h
```c
//
// Steppers
//
#define X_STEP_PIN         7 
#define X_DIR_PIN          2 
#define X_ENABLE_PIN       0 

#define Y_STEP_PIN         12 
#define Y_DIR_PIN          5 
#define Y_ENABLE_PIN       0 

#define Z_STEP_PIN         14 
#define Z_DIR_PIN          13 
#define Z_ENABLE_PIN       0 


#define E0_STEP_PIN        10 
#define E0_DIR_PIN         6 
#define E0_ENABLE_PIN      0 

#define E1_STEP_PIN        26
#define E1_DIR_PIN         25
#define E1_ENABLE_PIN      0

#define E2_STEP_PIN        31
#define E2_DIR_PIN         21
#define E2_ENABLE_PIN      0
```

Pins for LCD12864 REPRAP_DISCOUNT_FULL_GRAPHIC_SMART_CONTROLLER

```c

	#define LCD_PINS_RS      28 
	#define LCD_PINS_ENABLE  29 
	#define LCD_PINS_D4      27  
	#define BEEPER_PIN		24 
	#define BTN_ENC 		30 
	#define BTN_EN1 		22 
	#define BTN_EN2 		23 


```

For example, if you want to switch extruder motor E0 and E2 on the board.
just switch the driver pins of E0 and E2 in pins_PANDA_PI.h

before:
```c
#define E0_STEP_PIN        10 
#define E0_DIR_PIN         6 
#define E0_ENABLE_PIN      0 

#define E2_STEP_PIN        31
#define E2_DIR_PIN         21
#define E2_ENABLE_PIN      0
```
after:
```c
#define E0_STEP_PIN        31 
#define E0_DIR_PIN         21 
#define E0_ENABLE_PIN      0 

#define E2_STEP_PIN        10
#define E2_DIR_PIN         6
#define E2_ENABLE_PIN      0
```

will i still be able to control the lights and psu from the pi ?

you can find all the GPIO pins of raspberryPi on pandapi board. if your printer have only one extruder, the GPIO for E1 and E2 drivers are free,so you can connect them out from the driver connector and used as you want. 

<img width="800"  src="https://gitee.com/markyue/pandapi_wiki/raw/master/imges/unusedpins.jpg"/>


