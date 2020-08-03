# Edit and compile with Browser
**1. open the http://RaspberryPi_IP:8181/ with browser on your computer or phone.**

![Opensource](https://raw.githubusercontent.com/markniu/doc_test/master/imges/ed24.jpg)

**2. Update source.**
  Update to the newest marlin source code from pandapi github,this update will overwirte the local files,and the old files will be backuped up.

**3. Save changes.**
  If you changed the source code e.g Configuration.h,you need to save it.

![Opensource](https://raw.githubusercontent.com/markniu/doc_test/master/imges/ed24.jpg)

**4. Compile.**
  the raspberryPi will compile the souce code and return status information that will be displayed on a console dialog.

**5. Run.**
  if compile success, you can click this button to run(no need to reboot the raspberryPI).

**6. Update Raspbian.**
  Update this web edit tool or other files in the Raspberry Pi system.



**7. this PandPi source code based on marlin firmware**,except the temperature and fan control code that are running on pandaPI MCU,so you can reference http://marlinfw.org/docs/configuration/configuration.html

# Compile it with command line(SSH)
setup ssh https://www.raspberrypi.org/documentation/remote-access/ssh/windows.md

### 1 compile source code:

`cd /home/pi/PandaPI/Marlin2.x/pandapi`

`ls`

you can see all the marlin source code are here.

"/home/pi/PandaPI/Marlin2.x/pandapi" is the default source code folder, you can copy you source code to any folder you like.

then run "make" to compile

`make clean;make `

by the way,you can download the source code from github,and copy the pandapi folder to the U drive,plug to raspberry Pi and then login into the SSH and cd to the pandapi folder in the U drvie.

### 2 kill pi_marlin:

`sudo killall monitor.sh`

`sudo killall pi_marlin`

password of sudo is raspberry

### 3 copy the pi_marlin to boot up folder

`cp pi_marlin /home/pi`

### 4 run marlin

`sudo ./pi_marlin &`

