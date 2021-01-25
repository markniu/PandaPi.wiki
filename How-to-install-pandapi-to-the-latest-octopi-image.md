### 1，compile RT kernel and replace the old one in the image of octopi;
https://www.instructables.com/64bit-RT-Kernel-Compilation-for-Raspberry-Pi-4B-/

### 2,  install tty0tty driver:
https://github.com/freemed/tty0tty

### 3, download the marlin compile tools to folder:
/home/pi/phtml/html

### 4,download marlin source code to folder:
/home/pi/PandaPI/Marlin2.x

### 5,install pi_marlin
`cd /home/pi/PandaPI/Marlin2.x/pandapi/ `

`make`

`sudo chmod 777  pi_marlin `

`cp pi_marlin /home/pi`

### 6,add the autorun command in the start shell `/etc/rc.local`
`node /home/pi/phtml/html/webserver.js &`

`/home/pi/phtml/html/monitor.sh & `

### 7.Auto mount USB stick
https://raspberrypi.stackexchange.com/questions/66169/auto-mount-usb-stick-on-plug-in-without-uuid


