In this tutorial you'll be guided step by step in the building and setup of _CoderBot_, from ground up to the fully working evironment, directly _from source_.

It is composed in four "macro-steps": _Preparation of the Machine_, _Preparation of the Environment_, _Installation of the Core_ and _Configuration_.
The first macro-step is composed in two mutually exclusive options: _Preparation of the Virtual Machine (qemu)_ and _Preparation of the Physical Machine (Raspberry Pi)_.

> **Note:** The _VM option_ is for _testing_ and _development_ purposes **only**.

# Preparation of the Machine

## Preparation of the Virtual Machine (qemu)

**Requirements:**
* qemu-system-arm (>= 2.11)

**Recommended distros:**
* Ubuntu 18.04 or higher

On Debian and Debian-based distros:
```
sudo apt install qemu-system-arm
```

Create the directories that will host our virtual machine's files:
```
mkdir ~/rasp-qemu && mkdir ~/rasp-qemu/qemu-rpi-kernel
```

Move into qemu-rpi-kernel folder and download the patched kernel and its _.dtb_:
```
cd ~/rasp-qemu/qemu-rpi-kernel
```
```
wget https://github.com/dhruvvyas90/qemu-rpi-kernel/raw/master/kernel-qemu-4.9.59-stretch
```
```
wget https://github.com/dhruvvyas90/qemu-rpi-kernel/raw/master/versatile-pb.dtb
```

Move to the parent folder, download and unzip Raspbian's image:
```
cd ..
```
```
wget https://downloads.raspberrypi.org/raspbian_lite/images/raspbian_lite-2018-03-14/2018-03-13-raspbian-stretch-lite.zip
```
```
unzip 2018-03-13-raspbian-stretch-lite.zip && rm 2018-03-13-raspbian-stretch-lite.zip
```

Create an executable file and give execution permission:
```
echo "qemu-system-arm -kernel ./qemu-rpi-kernel/kernel-qemu-4.9.59-stretch \
                   -append 'root=/dev/sda2 panic=1 rootfstype=ext4 rw' \
                   -hda 2018-03-13-raspbian-stretch-lite.img \
                   -cpu arm1176 \
                   -m 256 \
                   -machine versatilepb \
                   -no-reboot \
                   -serial stdio \
                   -dtb ./qemu-rpi-kernel/versatile-pb.dtb \
                   -net nic -net user,hostfwd=tcp::2222-:22" > coderbot.sh && chmod +x coderbot.sh
```

Execute the .sh file, _et voilà_!
```
./coderbot.sh
```

### Enable SSH
Now we'll have to mount the _boot_ partition. The problem is that the .img are raw images of a whole disk. That means they start with a _bootloader_ and a _partition table_. We have to find out the offset of the partition and mount it with the offset option of mount.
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

We can use these data to calculate the offset. In my case:
> 512 bytes of sector size * 8192 start secotor = 4194304 bytes of offset

Now that we have the offset we can mount our partition in a temporary folder:
```
mkdir tmp && sudo mount -o loop,offset=4194304 2018-03-13-raspbian-stretch-lite.img tmp
```

We create an empty file named "**boot**" inside the boot partition:
```
sudo touch tmp/ssh
```

Now we umount the partition:
```
sudo umount tmp
```

### Enable SSH Key-Based Authentication
Create the keys in _keys_ folder:
```
mkdir keys && ssh-keygen -t rsa -b 2048 -q -f keys/rpi_key -P ""
```
Pass the public key to the Raspberry trough SSH:
```
ssh-copy-id pi@localhost -i keys/rpi_key.pub -p 2222
```
Now we should be able to login:
```
ssh pi@localhost -p 2222 -i ~/rasp-qemu/keys/rpi_key
```

## Preparation of the Physical Machine (Raspberry Pi)

Stuff...

# Preparation of the Environment

Stuff...