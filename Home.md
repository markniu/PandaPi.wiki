
1. copy the souce code folder "pandapi"into the root directory of a USB disk.and then plug U disk into the raspberryPi board.

2. open the http://RaspberryPi_IP:8080/ with browser on the computer or phone.

![Opensource](https://raw.githubusercontent.com/markniu/PandaPi/master/doc/web.png)

3. there are 3 bottons:"save this file","compile","run".and now you can see all the source code of the U disk.

* "**save this file**":you can edit the source and then click the button to save to the U disk.
* "**compile**":click this button,the raspberryPi will compile the souce code and return status information that will be 

displayed on a console dialog.
* "**compile All**":if you changed the *.h file,you need to compile all source,but this will take several minutes.
* "**run**": if compile success, you can click this button to run(no need to reboot the raspberryPI).