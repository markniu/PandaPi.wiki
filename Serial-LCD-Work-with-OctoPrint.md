
## Serial LCD Work with OctoPrint
This [Serial UART LCD touch screen](https://github.com/markniu/Panda_LCD800480D) can work with OctoPrint,without HDMI or install desktop.

### you can control the octo printing from the lcd, or control the lcd printing from octopi web page.

## Configure application key
this application key is needed for controlling the octo printing for lcd.

1. Generate and copy the application keys in octopi web page setting.

<img  width="800"  src="https://gitee.com/markyue/pandapi_wiki/raw/master/imges/V28/60305.jpg"/>

2. Configure application keys by create/editing octopi_key.txt on the root of the flashed card when using it like a thumb drive.

add the following line to the octopi_key.txt and save.

`X-Api-Key:ECFAC7A99021419AB1845CA3F47538A6`

## Old version LCD
if you LCD is old,you can [Download](https://drive.google.com/drive/folders/1toJU_dtaq2irLVg9aK6b8gs5-JVmY1cc?usp=sharing) and [update](https://github.com/markniu/Panda_LCD800480D#uploade-ui-files-to-screen) it



