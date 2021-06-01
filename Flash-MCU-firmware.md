
### There are 2 ways to Flashing MCU firmware:
# Method 1. Flashing with RaspberryPi from webpage. 

the v2.8 2021/3 and later version has bootloader,so we can flash it from the RaspberryPi.

### 1) configure the hardware with jumpers and line,the yellow line is used for connectin the reset pin of MCU to PI,so PI can restart the MCU before flashing.
![](https://gitee.com/markyue/pandapi_wiki/raw/master/imges/V28/29113109.jpg)
### 2) click the button(Run Pandapi mode/Run Klipper mode) on the webpage.
![](https://gitee.com/markyue/pandapi_wiki/raw/master/imges/V28/96832_o.jpg)


# Method 2. Flashing with stlink tools.

1). Connect stlinkV2 to board.

![](https://gitee.com/markyue/pandapi_wiki/raw/master/imges/flash1.jpg)


2). Install flash tool [STM32 ST-LINK Utility](https://www.st.com/en/development-tools/stsw-link004.html)

3). Download MCU firmware: [MCU hex](https://github.com/markniu/PandaPi/tree/master/firmware) file.

4). Connect STLinkV2 to PC,Start to flash.

![](https://gitee.com/markyue/pandapi_wiki/raw/master/imges/flash.jpg)