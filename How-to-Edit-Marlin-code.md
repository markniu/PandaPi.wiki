**1. download the source code** https://github.com/markniu/PandaPi
![download](https://raw.githubusercontent.com/markniu/doc_test/master/imges/download.jpg)

**2. copy the souce code folder "pandapi"into the root directory of a U disk.**
make sure the U disk's format is fat32.

**3. plug U disk(USB drive) into the raspberryPi board.**
![](https://raw.githubusercontent.com/markniu/doc_test/master/imges/0908.jpg)

**4. open the http://RaspberryPi_IP:8181/ with browser on your computer or phone.**

![Opensource](https://raw.githubusercontent.com/markniu/doc_test/master/imges/compile.jpg)

**5. you can see all the source code of the U disk.**
  

* "**Save this file**":you can edit the source and then click the button to save to the U disk.
* "**Verify**":click this button,the raspberryPi will compile the souce code and return status information that will be displayed on a console dialog.
* "**Run**": if compile success, you can click this button to run(no need to reboot the raspberryPI).

**6. this PandPi source code based on marlin firmware**,except the temperature and fan control code that are running on pandaPI MCU,so you can reference http://marlinfw.org/docs/configuration/configuration.html