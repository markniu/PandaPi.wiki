### 1，compile RT kernel and replace the old one in the image of octopi;
https://www.instructables.com/64bit-RT-Kernel-Compilation-for-Raspberry-Pi-4B-/

### 2,  install tty0tty driver:
https://github.com/freemed/tty0tty

### 3, download the marlin compile&configure tools 
`cd /home/pi/phtml/ `

`svn co https://github.com/markniu/doc_test.git/trunk/imges/html`

### 4,download marlin source code  
`cd /home/pi/PandaPI/ `

`svn co https://github.com/markniu/PandaPi.git/trunk/Marlin2.x`

### 5,install pi_marlin
`cd /home/pi/PandaPI/Marlin2.x/pandapi/ `

`make clean;make -j4`

`sudo chmod 777  pi_marlin `

`cp pi_marlin /home/pi`

### 6,add the autorun command in the start shell `/etc/rc.local`
`node /home/pi/phtml/html/webserver.js &`

`/home/pi/phtml/html/monitor.sh & `

### 7.configure auto mount USB stick
https://raspberrypi.stackexchange.com/questions/66169/auto-mount-usb-stick-on-plug-in-without-uuid

End, good luck! :)


