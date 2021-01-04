
### PandaPI V2.0
![](https://raw.githubusercontent.com/markniu/doc_test/master/imges/runout15151.jpg)


![](https://raw.githubusercontent.com/markniu/doc_test/master/imges/runout2.jpg)

### PandaPI V2.5
![](https://raw.githubusercontent.com/markniu/doc_test/master/imges/runout.jpg)

### Run out sensor Pin:
Channel 0, Pin C (DEBUG_SCL PA14 in schematic)

Channel 1, Pin D (DEBUG_SDA PA13 in schematic)

Gnd, Pin G

make sure the "FILAMENT_RUNOUT_SENSOR" and "NOZZLE_PARK_FEATURE" are enabled in configuration.h
```c
#define FILAMENT_RUNOUT_SENSOR
```
```c
#define NOZZLE_PARK_FEATURE
```

make sure the "ADVANCED_PAUSE_FEATURE" is enabled in configuration_adv.h
```c
#define ADVANCED_PAUSE_FEATURE
```

If you want to debug and find more, you can search "FILAMENT_RUNOUT_SENSOR" in the temperature.cpp and "poll_runout_pins" in the runout.h.
