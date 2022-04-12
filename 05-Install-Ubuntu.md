## Objectives
Install a beginner friendly distribution to get up and running in GNU/Linux as quickly as possible
- Install Ubuntu on separate partition to Archlinux
- Configure refind for multi-booting into either distribution
- Test both distributions can boot successfully
- Make refind look good

## Prerequisites
- Make sure you have complete all previous sections  
- Ethernet cable

----

## Ubuntu installation image
Use the link below to download an Ubuntu installation image:

[https://ubuntu.com/#download](https://ubuntu.com/#download)

## Prepare an installation medium
The page linked below gives  instructions on how to create a bootable Ubuntu USB drive

[https://ubuntu.com/tutorials/install-ubuntu-desktop#3-create-a-bootable-usb-stick](https://ubuntu.com/tutorials/install-ubuntu-desktop#3-create-a-bootable-usb-stick)

## Boot the live environment
Insert the USB, boot your PC and enter bios. Make sure that the USB has boot priority.
Connect your ethernet cable ready to download updates during installation

## Installation
Select the install ubuntu option rather than try it;
- Choose your keyboard, continue...
- normal installation option, download updates and install third party software, continue...
- choose something else option, continue...

On the next screen you are presented with all the partitions we set up earlier
- double click dev/sda4
- use all the space
- use as Ext4 journaling file system
- set mount point to /
Click ok

In the device for boot loader installation section choose your ESP partition;
- /dev/sda1

Click install now, ignore the warning and continue
- select time location
- fill in all your details
- don't use active directory
Click continue

When finished select restart now, remove the USB and hit enter, you should arrive back at the refind boot menu with some extra options.
- reboot to Arch
- check Arch loads and you can still login
- reboot to Ubuntu
- check Ubuntu loads and you can login 


----
< [previous](https://github.com/mahmon/rice-gnu-linux/wiki/04-Initial-Archlinux-Setup) | [next](https://github.com/mahmon/rice-gnu-linux/wiki/06-tbc) >

