For example, if you want plug the E0 motor line to the E2 connector on the board.

just switch the pins of E0 and E2 driver in pins_PANDA_PI.h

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


