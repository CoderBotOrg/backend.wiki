### Setup

> sudo raspi-config


Navigate to "camera", select "enable" then reboot.

### Uv4l driver setup

Execute:

> wget http://www.linux-projects.org/listing/uv4l_repo/lrkey.asc && sudo apt-key add ./lrkey.asc

Edit the file:

> nano /etc/apt/sources.list

add the following line:

> deb http://www.linux-projects.org/listing/uv4l_repo/raspbian/ wheezy main


Execute:

> sudo apt-get update

> sudo apt-get install uv4l uv4l-raspicam

> sudo apt-get install uv4l-raspicam-extras

edit the file:

> nano /etc/init.d/uv4l_raspicam.sh

modify the line as follows:

> uv4l --driver raspicam --auto-video_nr **--encoding yuv420 --nopreview**


Edit the file:

> nano ~/.bashrc

add the following line:

> export LD_PRELOAD=/usr/lib/uv4l/uv4lext/armv6l/libuv4lext.so

Reference
* [Camera setup](http://www.raspberrypi.org/camera)
* [Driverl setup](http://www.linux-projects.org/modules/sections/index.php?op=viewarticle&artid=14)