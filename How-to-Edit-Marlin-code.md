**1. copy the souce code folder "pandapi"into the root directory of a U disk.**
https://github.com/markniu/PandaPi
make sure the U disk's format is fat32.
**2. plug U disk into the raspberryPi board.**

**3. open the http://RaspberryPi_IP:8181/ with browser on your computer or phone.**

![Opensource](https://raw.githubusercontent.com/markniu/PandaPi/master/doc/image/web.png)

**4. you can see all the source code of the U disk.**
  

* "**save this file**":you can edit the source and then click the button to save to the U disk.
* "**compile**":click this button,the raspberryPi will compile the souce code and return status information that will be displayed on a console dialog.
* "**compile All**":if you changed the *.h file,you need to compile all source,but this will take several minutes.
* "**run**": if compile success, you can click this button to run(no need to reboot the raspberryPI).

**5. this PandPi source code based on marlin firmware**,so you can reference http://marlinfw.org/docs/configuration/configuration.html