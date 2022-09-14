## Objectives
By booting into Archlinux from a USB drive we can gain experience of the command line and be ready to prepare the system for partitioning and installation. Main aims:  
- Boot to a live Archlinux environment
- Connect to the internet via the command line

## Prerequisites
- Make sure you are continuing from previous section:
- Ethernet cable (maybe)

----

## Archlinux installation image
Use the link below to download an Archlinux installation image:  
[https://archlinux.org/download/](https://archlinux.org/download/)

## Prepare installation medium
The page linked below gives instructions on how to create an Archlinux Installer USB drive. Note, when you have any issues remember the phrase ‘check the wiki’!  
[https://wiki.archlinux.org/title/USB_flash_installation_medium](https://wiki.archlinux.org/title/USB_flash_installation_medium)

## Boot to the live environment
Insert the USB, boot your PC and enter the bios. Disable secure boot and, if possible, set UEFI mode only; no hybrid CSM or legacy boot. Make sure that the USB has boot priority then exit bios  

## Set the console keyboard layout
Once Archlinux launches, type a few special symbols such as @ and # to check you have the correct keyboard layout loaded. If not you can change it with the `loadkeys` command. For example to load a UK keyboard layout:  
```
loadkeys uk
```

## Verify the boot mode
Check that UEFI boot mode was successful by entering the command below. If the command shows the directory contents without error, then the system is booted in UEFI mode  
```
ls /sys/firmware/efi/efivars
```
NOTE: The command `ls` will list the contents of the current working directory (the directory you are currently in). If `ls` is followed by a pathname then it will list the contents of the directory located at that location. You can clear the terminal screen with the `clear` command  
```
clear
```

## Connect to the internet via Ethernet
Follow this method if you have an ethernet cable which can reach your router, or see the [Wi-Fi alternative](#Wi-Fi-alternative) method below. Connect an Ethernet cable to your PC and router. Check network card is listed and up  
```
ip link
```
Check the output immediately after the device id, for example `<NO-CARRIER,BROADCAST,MULTICAST,DOWN>`. If the device is down, set it to up with the command below. Swap device for your network card’s ID (you do not need the <> brackets)  
```
ip link set <device> up
```
Check your device has an ip address (look for INET value, e.g 192.168.1.124)  
```
ip addr
```
Finally check you are connected to the internet by pinging a website  
```
ping google.com
```
Exit ping utility with CTRL + C  

## Wi-Fi alternative
Use the iwd command line program to connect to Wi-Fi. Launch with command `iwctl`  
```
iwctl
```
This will put you into iwd command mode, get the name of your Wi-Fi card first (for example wlan0)  
```
device list
```
NOTE: If no card ID is shown then the drivers for you card may not be included with the installation media and you will need to use the [Connect to the internet via Ethernet](#Connect-to-the-internet-via-ethernet) method above. Once you have the card ID the following commands can be used to scan for your Wi-Fi network and then connect to it  
```
station <device> scan
station <device> get-networks
station <device> connect <network ssid>
```
You will be prompted to enter the passphrase for your network. Once you have successfully entered it, exit iwd and check your device has an ip address (look for an INET value, e.g 192.168.1.124)  
```
exit
ip addr
```
Finally check you are connected to the internet by pinging a website  
```
ping google.com
```
Exit ping utility with CTRL + C  

----
< [previous](https://github.com/mahmon/rice-gnu-linux/wiki/00-Introduction) | [next](https://github.com/mahmon/rice-gnu-linux/wiki/02-Partition-and-Format) >
