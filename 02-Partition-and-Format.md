Make sure you are continuing from previous section; booted into a live Archlinux environment and connected to the internet. 

## Objectives
Partition the hard drive to run multiple operating systems and install the first one. By partitioning and installing Archlinux from the command line we can gain a minimal bloat free working operating system and again gain more experience working in the CLI (command line interface)
- Partition disk using fdisk CLI utility
- Lay the foundation for a multi-boot system
- Install minimal Archlinux

## Update the system clock
Ensure the system clock is accurate:
```
timedatectl set-ntp true
```
Check service status
```
timedatectl status
```

## Fresh partition
Identify primary disk label for installation (e.g /dev/sda)
```
fdisk -l
```
Partition disk in fdisk, enter command mode
```
fdisk /dev/sda
```
Create new GPT partition label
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

## Create Paritions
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
+1000M
```
Partition type
```
t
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
Last sector set to use remaining space. Remove any existing signature
```
+30G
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

_Repeat the ROOT section to create a second +30G partition and 3 further +1000M partitions, making sure to set each one as linux filesystem._

_Make one more ROOT partition that uses all the remaining space (press return for last sector setting to select all remaining space)._

_This gives two 30G partitions for the dual boot set up, one to be used for installing Archlinux, the other to be used for installing Ubuntu._

_The three small +1000M partitions can each be enlarged later to add other operating systems if required._

_The large final partition will be shared amongst all the distros for user content, so we only need one Documents folder for example._

Now Write changes to disk and exit command mode with new partition table
```
w
```
Check new partition table
```
fdisk -l /dev/sda -o device,size,type
```

Check new partition table matches the table below
Device	Size				Type
dev/sda1 	1000M 			EFI System
dev/sda2 	8G				Linux swap
dev/sda3 	30G				Linux filesystem
dev/sda4 	30G				Linux filesystem
dev/sda5 	1000M			Linux filesystem
dev/sda6 	1000M			Linux filesystem
dev/sda7 	1000M			Linux filesystem
dev/sda8 	All remaining space		Linux filesystem
Format the partitions
Format EFI partition as FAT 32
mkfs.fat -F 32 -n ESP /dev/sda1

Format swap partition as swap
mkswap -L SWAP /dev/sda2

Format all other partitions as Ext4
mkfs.ext4 -L Archlinux /dev/sda3
mkfs.ext4 -L Ubuntu /dev/sda4
mkfs.ext4 -L Spare1 /dev/sda5
mkfs.ext4 -L Spare2 /dev/sda6
mkfs.ext4 -L Spare3 /dev/sda7
mkfs.ext4 -L UserData /dev/sda8
Label the partitions
Use gdisk to set values for ‘partlabel’ on all partitions
gdisk /dev/<disk without partition>
c - to change label, enter partition number followed by label value
w - to write changes

----
< [previous](https://github.com/mahmon/rice-gnu-linux/wiki/01-Live-Boot-And-Internet) | [next](https://github.com/mahmon/rice-gnu-linux/wiki/0X) >

