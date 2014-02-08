# Creating your own stage image

A stage image is what I call a raspbian image that is clean and set up to test the deployment of the software.

My preference is to have:

* A fixed ip address, that is the same every time
* The default editor is set to vi, so that I can edit crontab easily
* There is a "bootstrap.sh" script in the home directory, so that I can run predefined commands the first time I log in
* My id_dsa.pub key is put into ~/.ssh/authorized_keys
* A set of ssh keys are already put into the .ssh directory, so that I don't have to add a new key to github every time I reinstall a stage system

This is a cookbook recipe on how I do it:

# Prereqs

This is what you need to create your own image:

* A linux system, where you can edit the files
* A plain vanilla image from raspberrypi.org, for example [Raspbian](http://downloads.raspberrypi.org/raspbian_latest)

The image you download from raspberrypi.org is set up to suit most other people's needs, using DHCP to set the ip address, and such. The following instructions will help you set up your own image, so that you can re-install your test system at any time as quickly as possible.

NOTE: When you put this image on your SD card, it will erase all contents of the card. I, for example, have one SD card for my development environment, one card for my test environment, and 3 cards for my staging environment.

# Steps

## Fetch the image

```
wget -O myStageImage.img.gz http://downloads.raspberrypi.org/raspbian_latest
gunzip myStageImage.img.gz
```

## Mount the image

An image file is an image of the whole SD card, which contains the boot loader, a partition table, and two partitions; boot, and root.

* boot partition, mounted on /boot when you run your Raspberry Pi
* root partition, mounted on / when you run your Raspberry Pi

First you will need to know the offset to the root partition, so that you can mount it.

```
maglub@kmg-ubuntu-0001:~/1wire$ sudo fdisk -l ./myStageImage.img 

Disk ./myStageImage.img: 2962 MB, 2962227200 bytes
255 heads, 63 sectors/track, 360 cylinders, total 5785600 sectors
Units = sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes
Disk identifier: 0x000981cb

             Device Boot      Start         End      Blocks   Id  System
./myStageImage.img1            8192      122879       57344    c  W95 FAT32 (LBA)
./myStageImage.img2          122880     5785599     2831360   83  Linux
```

Here we see that the second partition, which is our root partition, starts at 122880. The block size is 512 bytes, so we can calculate the offset as 122880 * 512 = 62914560. You can now mount this partition:

```
maglub@kmg-ubuntu-0001:~/1wire$ sudo mkdir /mnt/myStageImage
maglub@kmg-ubuntu-0001:~/1wire$ sudo mount -o loop,offset=62914560 ./myStageImage.img /mnt/myStageImage
```
