In this tutorial you'll be guided step by step in the building and setup of _CoderBot_, from ground up to the fully working evironment, directly _from source_.

It is composed in four "macro-steps": _Preparation of the Machine_, _Preparation of the Environment_, _Installation of the Core_ and _Configuration_.
The first macro-step is composed in two mutually exclusive options: _Preparation of the Virtual Machine (qemu)_ and _Preparation of the Physical Machine (Raspberry Pi)_.

> **Note:** The _VM option_ is for _testing_ and _development_ purposes **only**.

## Table of Contents
- [Download and preparation for first boot](#download-and-preparation-for-first-boot)
  * [Download and unzip Raspbian](#download-and-unzip-raspbian)
  * [Preparation of the first boot](#preparation-of-the-first-boot)
    + [Enable SSH](#enable-ssh)
    + [Enable and configure Wifi](#enable-and-configure-wifi)
    + [Enable audio and camera](#enable-audio-and-camera)
    + [Umount partitions](#umount-partitions)
- [Preparation of the Machine](#preparation-of-the-machine)
  * [Preparation of the Virtual Machine (qemu)](#preparation-of-the-virtual-machine-qemu)
  * [Preparation of the Physical Machine (Raspberry Pi)](#preparation-of-the-physical-machine-raspberry-pi)
    + [Flash the SD card](#flash-the-sd-card)
- [Preparation of the Environment](#preparation-of-the-environment)
  * [Enstablish a connection](#enstablish-a-connection)
    + [Update Raspbian and the Firmware](#update-raspbian-and-the-firmware)
    + [Check if the camera works](#check-if-the-camera-works)
  * [⚠️ in Debian Stretch's repo the `gpac` package is not present](#%EF%B8%8F-in-debian-stretchs-repo-the-gpac-package-is-not-present)
  * [PIGPIO (GPIO daemon)](#pigpio-gpio-daemon)
  * [Audio](#audio)
  * [Install Scratch for GPIO](#install-scratch-for-gpio)
  * [Install Flask](#install-flask)
- [References:](#references-)


# Download and preparation for first boot

## Download and unzip Raspbian

Move to your _home folder_, _download_ and _unzip_ Raspbian's image:
```
cd ~
wget http://director.downloads.raspberrypi.org/raspbian_lite/images/raspbian_lite-2018-04-19/2018-04-18-raspbian-stretch-lite.zip
unzip 2018-03-13-raspbian-stretch-lite.zip && rm 2018-03-13-raspbian-stretch-lite.zip
```

## Preparation of the first boot
In order to **enable SSH, audio, raspicam permanently** and **automatically connect to your wifi network** from the _first boot_, we'll have to _create an empty file_ named "**ssh**" (without extension), create _two config files_ into the **boot partition** and modify _one config file_ into the **rootfs partition**.

Now we'll have to mount the _boot_ partition. The problem is that the .img files are raw images of a whole disk. That means they start with a _bootloader_ and a _partition table_. We have to find out the **offset of the partition** in bytes and _mount it_ with the offset option of `mount`.
```
fdisk -l 2018-03-13-raspbian-stretch-lite.img
```
This will show us the **sector size** of the disk and the **start sector** of the _boot_ partition (the one with FAT filesystem).
```
Disk 2018-03-13-raspbian-stretch-lite.img: 1,7 GiB, 1858076672 bytes, 3629056 sectors
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes
Disklabel type: dos
Disk identifier: 0xa8fe70f4

Device                                Boot Start     End Sectors  Size Id Type
2018-03-13-raspbian-stretch-lite.img1       8192   93802   85611 41,8M  c W95 FAT32 (LBA)
2018-03-13-raspbian-stretch-lite.img2      98304 3629055 3530752  1,7G 83 Linux
```

We can use these data to calculate the **offset in bytes** with this formula:
> sector size in bytes * start sector offset = offset in bytes

In my case:
> For boot partition:<br>
> 512 bytes of sector size * 8192 start sector = 4194304 bytes of offset

> For rootfs partition:<br>
> 512 bytes of sector size * 98304 start sector = 50331648 bytes of offset

Now that we have the **offset** we can **mount** our partitions in _temporary folders_:
```
mkdir boot && sudo mount -o loop,offset=4194304 2018-03-13-raspbian-stretch-lite.img boot
mkdir rootfs && sudo mount -o loop,offset=50331648 2018-03-13-raspbian-stretch-lite.img rootfs
```

### Enable SSH
We create an empty file named "**boot**" inside the boot partition:
```
sudo touch boot/ssh
```
### Enable and configure Wifi
We create the wifi configuration file that will be copy-pasted in `/var/run/wpa_supplicant`:
```
sudo nano boot/wpa_supplicant.conf
```
Adding the folowing text, specifying the _SSID_ and the _password_ of your wifi network:
```
ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
update_config=1
country=IT

network={
    ssid="networkName"
    psk="networkPassword"
    key_mgmt=WPA-PSK
}
```
To make sure that our Raspberry will automatically connect to our network at boot, we will modify a file in the "**rootfs**" partition:
```
sudo nano rootfs/etc/dhcpcd.conf
```
Adding these lines:
```
auto wlan0
allow-hotplug wlan0
iface wlan0 inet dhcp
    wpa-conf /etc/wpa_supplicant/wpa_supplicant.conf
```

### Enable audio and camera
In order to enable both audio and camera, we'll have to create (or modify) a file named `config.txt` into the **boot** partition:
```
nano boot/config.txt
```
Add or (if already present) modify these parameters:
```
# Enable audio (loads snd_bcm2835)
dtparam=audio=on

# Gives 128MB of memory to the GPU
gpu_mem=128

# Enable camera
start_x=1

# Disable camera LED (optional)
#disable_camera_led=1
```


### Umount partitions
Now we **umount** the _partitions_ and **delete** the _temporary folders_:
```
sudo umount boot
sudo umount rootfs
```
```
rm -d boot
rm -d rootfs
```

Now the Raspbian's `img` file is ready to be _flashed on an **SD** card_ or _booted on a virual machine_ like **qemu**.


# Preparation of the Machine

## Preparation of the Virtual Machine (qemu)

[Click here for the tutorial (incomplete at the moment)](https://github.com/CoderBotOrg/coderbot/wiki/Preparation-of-the-Virtual-Machine-(qemu))

## Preparation of the Physical Machine (Raspberry Pi)

### Flash the SD card
Check which devices are currently connected to your machine:
```
lsblk
```
For example, this is the output of my machine:
```
NAME   MAJ:MIN RM   SIZE RO TYPE MOUNTPOINT
sda      8:0    0 232,9G  0 disk 
├─sda1   8:1    0   150G  0 part /
└─sda2   8:2    0  82,9G  0 part 
```
Insert the SD card into your machine and run the previous command again:
```
lsblk
```
This is the new output on my machine; you can see that a **new device** appeared, this is the **SD card** (in my case is `mmcblk0`):
```
NAME        MAJ:MIN RM   SIZE RO TYPE MOUNTPOINT
sda           8:0    0 232,9G  0 disk 
├─sda1        8:1    0   150G  0 part /
└─sda2        8:2    0  82,9G  0 part 
mmcblk0     179:0    0   7,4G  0 disk 
├─mmcblk0p1 179:1    0  41,5M  0 part 
└─mmcblk0p2 179:2    0   7,4G  0 part
```
Now we can **flash** the `img` file on our **SD card**:
> Be careful to copy-paste this command, be sure to write **your** device. In my case is `mmcblk0`, but your can be **different**!
```
sudo dd bs=4M if=2018-04-18-raspbian-stretch-lite.img of=/dev/mmcblk0 onv=fsync
```
Once finished, unplug the SD card and insert it into the Raspberry Pi.


# Preparation of the Environment

## Enstablish a connection
**Power on** your _Raspberry Pi_, after _one_ or _**two minutes**_ it should be **connected** to your network.<br>
We know that every Raspberry Pi's **MAC** address starts with `b8:27:eb`. knowing this information find its **IP address** in our network is trivial, and we can use `arp` or `arp-scanner` tools:
> Between `arp` and `arp-scanner` the latter one is recommended because it performs an "active scan" (it simply sends ARP packets to the Ethernet broadcast address which is `ff:ff:ff:ff:ff:ff`) and waits hosts response. The `arp`'s tool instead displays the kernel's IPv4 network neighbour cache.
```
arp -a | grep b8:27:eb
```
```
sudo arp-scan --localnet | grep b8:27:eb
```
Found our Raspberry Pi's _IP addres_ we can now enstablish an **ssh** connection with it:
```
ssh pi@ipAddress -p raspberry
```

### Update Raspbian and the Firmware
Update Raspbian (it can take from few seconds to several minutes):
```
sudo apt update && sudo apt upgrade
```

Update the Firmware:
```
sudo apt-get install rpi-update && sudo rpi-update
```
Reboot:
```
sudo reboot
```

### Check if the camera works
With the raspy point the camera to some object and take a picture with the following command:
```
raspistill -v -o test.jpg
```
Check if the file __test.jpg__ has been created typing the folowing command:
```
ls
```

To be 100% sure that the camera works we have to see the picture we've just shot.
We can't do that directly from the terminal, so another option is to download and open it to our main system.
On *nix systems:
```
scp pi@ipAddress:test.jpg ~
```
On Windows:
```
pscp.exe username@remoteHost:test.jpg d:\
```


## ⚠️ in Debian Stretch's repo the `gpac` package is not present
* https://gpac.wp.imt.fr/2015/07/29/gpac-build-mp4box-only-all-platforms/

## PIGPIO (GPIO daemon)
```
sudo apt-get install pigpio python-pigpio python3-pigpio
```


To automate the daemon to start at boot time, run:
```
sudo systemctl enable pigpiod
```

Restart the system:

```
sudo reboot
```

Once the system is restarted we want to check if our changes has been applied, to do so, we look if `pigpiod` is running:
```
sudo service pigpiod status
```


## Audio
Execute:
```
amixer cset numid=3 1
```
Edit file asound.conf
```
sudo nano /etc/asound.conf
```
Add the following lines:
```
pcm.!default {
    type hw
    card 0
}
ctl.!default {
    type hw
    card 0
}
```
Create file /etc/modprobe.d/alsa-base.conf
```
sudo nano /etc/modprobe.d/alsa-base.conf
```
With the following content:
```
options snd_usb_audio index=0
options snd_bcm2835 index=1
options snd slots=snd_usb_audio,snd_bcm2835
```

The `python-pyaudio` and `espeak` packages are present only in **_sources_** repository which by default it's **_disabled_**. To **enable** it we'll have to do the following three steps:
```
sudo nano /etc/apt/sources.list
```
Decomment this line and save:
```
deb-src http://raspbian.raspberrypi.org/raspbian/ stretch main contrib non-free rpi
```
Re-synchronize the package index files:
```
sudo apt-get update
```

Install `pyaudio` and `espeak` (text-to-speech):
```
sudo apt-get install python-pyaudio espeak
```

Restart the system:
```
sudo reboot
```
And enter this command to **test** if **_audio_** and the **_text-to-speech_** works:
```
espeak -ven+f3 -k5 -s150 "I've just picked up a fault in the AE35 unit"
```

## Install Scratch for GPIO
Download and execute the script:
```
sudo wget https://raw.githubusercontent.com/cymplecy/scratch_gpio/master/install_scratchgpio4.sh -O isgh.sh && sudo bash isgh.sh
```

## Install Flask
Install `picamera`, `PIL`, `opencv`:
```
sudo apt-get install python-picamera python-pil python-opencv
```
Install pip:
```
sudo apt-get install python-pip
```
Install Flask:
```
sudo pip install Flask
```



# References:
### Enable Audio and Camera
* https://raspberrypi.stackexchange.com/questions/14229/how-can-i-enable-the-camera-without-using-raspi-config
* https://www.raspberrypi.org/forums/viewtopic.php?t=65696&p=495332
* https://github.com/asb/raspi-config/blob/master/raspi-config
### Check if Camera works
* https://www.raspberrypi.org/documentation/configuration/camera.md
* https://stackoverflow.com/questions/30553428/copying-files-from-server-to-local-computer-using-ssh
### PIGPIO
* http://gpiozero.readthedocs.io/en/stable/remote_gpio.html
* http://abyz.me.uk/rpi/pigpio/download.html
### Audio
* https://unix.stackexchange.com/questions/20504/the-difference-between-deb-versus-deb-src-in-sources-list