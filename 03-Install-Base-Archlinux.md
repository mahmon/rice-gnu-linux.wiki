## Objectives
Install a very minimal Archlinux on the first partition whilst continuing to only work in the CLI
- Install base Archlinux on hard drive
- Reboot and login as root to fresh installation of Archlinux

## Prerequisites
- Make sure you are continuing from previous section: 
- Booted into a live Archlinux environment
- Connected to the internet
- Hard disk correctly partitioned and formatted 

---- 

## Mount the file systems
Mount ROOT partition
```
mount /dev/sda3 /mnt
```

Mount BOOT partition
```
mkdir /mnt/boot
mount /dev/sda1 /mnt/boot
```

Mount SWAP partition
```
swapon /dev/sda2
```

## Install essential packages
Install the base package, Linux kernel and firmware for common hardware
```
pacstrap /mnt base base-devel linux linux-firmware
```

Install Network Manager and Vim
```
pacstrap /mnt networkmanager vim
```

## Configure the system
Generate an fstab file (use -U to define by UUID)
```
genfstab -U /mnt >> /mnt/etc/fstab
```

Check the resulting file and edit it in case of errors.
```
cat /mnt/etc/fstab
```

Change root into the new system:
```
arch-chroot /mnt
```

## Localisation
Set the time zone (for example Europe/London in place of Region/City) by creating file link
```
ln -sf /usr/share/zoneinfo/Region/City /etc/localtime
```

Run hardware clock to generate /etc/adjtime:
```
hwclock --systohc
```

Edit /etc/locale.gen and uncomment en_US.UTF-8 UTF-8 and other needed locales
Note that you need the US locale for steam to run.
```
vim /etc/locale.gen
i - insert mode
esc - normal mode
:wq - write and quit
```

Generate the locales by running:
```
locale-gen
```

Create the locale.conf file, and set the LANG variable accordingly:
```
echo LANG=en_GB.UTF-8 > /etc/locale.conf
export LANG=en_GB.UTF-8
```

## Set Keyboard and Console Font
Set the console keyboard layout
```
echo KEYMAP=uk > /etc/vconsole.conf
```

The default terminal font (CP437) can be changed. To list fonts on the systems
```
ls /usr/share/kbd/consolefonts
```

An image of most available fonts can be seen here: [https://alexandre.deverteuil.net/docs/archlinux-consolefonts/](https://alexandre.deverteuil.net/docs/archlinux-consolefonts/)

To change the font for the current session and preview all characters
```
setfont Lat2-Terminus16.psfu.gz
showconsolefont
```

To persist your font choice, edit vconsole.conf
```
vim /etc/vconsole.conf
FONT=Lat2-Terminus16
```

## Initial Network configuration
Create the hostname file
```
echo archlinux > /etc/hostname
```

Add to hosts file
```
vim /etc/hosts
127.0.0.1      localhost
::1            localhost
127.0.1.1      archlinux
```

## Root Password
Set the root password
```
passwd
```

## Install rEFInd
Install the refind boot manager
```
pacman -S refind
```

Run the included script to set up refind as default boot manager
```
refind-install
```

This creates a file `/boot/refind_linux.conf`. As you are running in chroot it will contain the kernel options for the live usb not the root partition, this needs changing.

First check that the `/boot` folder contains files `initramfs-linux.img` and `vmlinuz-linux`. If they are missing reinstall the kernel
```
pacman -S linux
```

Then use lsblk to get the partition id for the root partition, this is where GNU/Linux is installed
```
lsblk -o name,PARTUUID
```

Edit `refind_linux.conf` with correct parameters (replace the Xs with your PARTUUID).
```
vim /boot/refind_linux.conf 
"Boot using default options"	"root=PARTUUID=XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX rw initrd=initramfs-linux.img"
```

The system should now launch refind on the next boot. You may need to make some changes to your BIOS settings to get this to work.

## Reboot
Exit the chroot environment
```
exit
```
Shutdown the machine
```
shutdown now
```
Remove the live USB, then reboot, remember you may need to adjust boot options in your BIOS settings

## Login 
Login as root
```
root
enter password set earlier
```

----
< [previous](https://github.com/mahmon/rice-gnu-linux/wiki/02-Partition-and-Format) | [next](https://github.com/mahmon/rice-gnu-linux/wiki/04-Initial-Archlinux-Setup) >

