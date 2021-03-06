
## Serial LCD Work with OctoPrint
This is the first [Serial UART LCD touch screen](https://github.com/markniu/Panda_LCD800480D) that can work with OctoPrint,without HDMI or install desktop.

you can control the octo printing from the lcd, or control the lcd printing from octopi web page.

## Configure application key
this application key is needed for controlling the octo printing for lcd.

Generate and copy the application keys in octopi web page setting.

<img  width="550"  src="https://gitee.com/markyue/pandapi_wiki/raw/master/imges/V28/60305.jpg"/>

Configure application keys by create/editing octopi_key.txt on the root of the flashed card when using it like a thumb drive.

add the following line to the octopi_key.txt and save.

`X-Api-Key:ECFAC7A99021419AB1845CA3F47538A6`




