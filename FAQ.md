### endstop not work?  

1.check diag pin

If you use limit endstop instead of sensorless homing, the DIAG pin is not used,and not allowed to plug in,so you can bend it like the following or cut off the DIAG pin on the driver. 
![tmc2209](https://raw.githubusercontent.com/markniu/doc_test/master/imges/not_sensorless_home.jpg) 

2.Get endstop status by Send gcode M119 through octoprint

```c
Send: M119
Recv: Reporting endstop status
Recv: x_min: open
Recv: y_min: open
Recv: z_min: TRIGGERED
```