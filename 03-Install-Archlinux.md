_Make sure you are continuing from previous section; booted into a live Archlinux environment, connected to the internet and with your hard disk correctly partitioned and formatted._

## Objectives
Install a very minimal Archlinux on the first partition whilst continuing to only work in the CLI
- Install Archlinux

## Mount the file systems
Mount BOOT partition
```diff
mkdir /mnt/boot
mount /dev/sda1 /mnt/boot
```

## Mount SWAP partition
swapon /dev/sda2
```diff
Mount ROOT partition
mount /dev/sda3 /mnt
```

## Install essential packages
Install the base package, Linux kernel and firmware for common hardware
```diff
pacstrap /mnt base base-devel linux linux-firmware
```

Install Network Manager and Vim
```diff
pacstrap /mnt networkmanager vim
```

----
< [previous](https://github.com/mahmon/rice-gnu-linux/wiki/02-partition-and-format) | [next](https://github.com/mahmon/rice-gnu-linux/wiki/04-tbc) >

