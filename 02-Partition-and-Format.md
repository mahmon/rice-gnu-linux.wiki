## Objectives
Partition the hard drive to run multiple operating systems and format the partitions. By formatting and partitioning from the command line we can gain more experience working in the CLI (command line interface)  
- Partition disk using fdisk CLI utility
- Format partitions to relevant file systems
- Label the partitions
- Lay the foundation for a multi-boot system

## Prerequisites
- Make sure you are continuing from previous section:
- Booted into a live Archlinux environment
- Connected to the internet

----

## Update the system clock
Ensure the system clock is accurate:  
```
timedatectl set-ntp true
```
Check service status  
```
timedatectl status
```

## Fresh partition table
Identify primary disk label for installation (e.g /dev/sda)  
```
fdisk -l
```
Partition disk in fdisk, enter command mode  
```
fdisk /dev/sda
```
Create new GPT disklabel  
```
g
```
Write changes to disk, exit command mode with clean and empty partition table  
```
w
```
Check results  
```
fdisk -l
```

## Create partitions
The following process is based on my set up which consists of a 120GB SSD for the operating systems and a large separate HDD for all user data storage  

If you have a bigger SSD you can increase the suggested size for the GNU/Linux partitions (I would not recommend a multi-boot if your SSD is smaller) and if you are only working with a single SSD or HDD, not two separate drives, then add one more partition at the end that you will use for user data  

It is important that there is a separate partition for UserData so that we can swap between distros and still access all our files  

Create required partition table in fdisk, enter command mode  
```
fdisk /dev/sda
```
**Boot partition**  
Create new partition  
```
n
```
Partition number  
```
1
```
First sector set to default  
```
Return
```
Last sector set to +1000 MiB. Remove any existing signature  
```
+1G
```
Partition type  
```
t
```
Partition number  
```
1
```
EFI System  
```
1
```
**Swap partition**  
Create new partition  
```
n
```
Partition number  
```
2
```
First sector set to default  
```
Return
```
Last sector set to +8G. Remove any existing signature  
```
+8G
```
Partition type  
```
t
```
Partition number  
```
2
```
Linux swap  
```
19
```
**ROOT partition 1**  
Create new partition  
```
n
```
Partition number  
```
3
```
First sector set to default  
```
Return
```
Last sector set to +48G. Remove any existing signature  
```
+48G
```
Partition type  
```
t
```
Partition number  
```
3
```
Linux filesystem  
```
20
```

_Make another ROOT partition that is +68G for Ubuntu and then make one more ROOT partition that uses all the remaining space (press return for last sector to select all remaining space)_  

_This gives one 48G partition for Archlinux one 68G for Ubuntu and the remainder will be used as a shared games partition. This assumes that you have an SSD of at least 250G, if not then the shared games partition will be included in the UserData partition below_  

Now Write changes to disk and exit command mode with new partition table  
```
w
```
Check new partition table  
```
fdisk -l /dev/sda -o device,size,type
```
Check new partition table matches the table below  
|Device | Size | Type |
|:---   |  ---:|:--- |
|dev/sda1 | 1G | EFI System |
|dev/sda2 | 8G | Linux swap |
|dev/sda3 | 48G | Linux filesystem |
|dev/sda4 | 68G | Linux filesystem |
|dev/sda5 | All remaining space | Linux filesystem |

## Format the partitions
Format EFI partition as FAT 32, naming it ESP (short for EFI System Partition)  
```
mkfs.fat -F 32 -n ESP /dev/sda1
```
Format swap partition as swap, naming it SWAP  
```
mkswap -L SWAP /dev/sda2
```
Format the other partitions as Ext4, naming them accordingly  
```
mkfs.ext4 -L Archlinux /dev/sda3
mkfs.ext4 -L Ubuntu /dev/sda4
mkfs.ext4 -L Games /dev/sda5
```

## Label the partitions
Use gdisk to set values for ‘partlabel’ on all partitions to match the naming scheme above  
```
gdisk /dev/sda
```
change label  
```
c
```
enter partition number followed by label value
write changes  
```
w
```
Check output with lsblk and fdisk  
```
lsblk -o name,label,partlabel,uuid,partuuid
fdisk -l /dev/sda -o device,name,size,type
```

_If you need to update these later you may need to use e2label, fatlabel or gdisk_  

## UserData
Repeat the above process for your separate HDD creating one partition that uses all the space and labelling it UserData  

----
< [previous](https://github.com/mahmon/rice-gnu-linux/wiki/01-Live-Boot-And-Internet) | [next](https://github.com/mahmon/rice-gnu-linux/wiki/03-Install-Base-Archlinux) >
