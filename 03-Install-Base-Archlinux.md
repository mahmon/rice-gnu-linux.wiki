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
Mount BOOT partition. Note that this differs from the Archlinux wiki by adding the `efi` subdirectory, this will help with the dual boot process with Ubuntu later
```
mkdir /mnt/boot
mkdir /mnt/boot/efi
mount /dev/sda1 /mnt/boot/efi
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
Install Network Manager, Vim and other essentials  
```
pacstrap /mnt networkmanager vim man-db git wget gdisk
```

## Configure the system
Generate an fstab file (use -U to define by UUID)  
```
genfstab -U /mnt >> /mnt/etc/fstab
```
Check the resulting file and edit it in case of errors  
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
Edit `/etc/locale.gen` and uncomment `en_US.UTF-8 UTF-8` and other needed locales. Note that you need the US locale for steam to run  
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
Create the `locale.conf` file, and set the LANG variable accordingly  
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
An image of most available fonts can be seen here:   [https://alexandre.deverteuil.net/docs/archlinux-consolefonts/](https://alexandre.deverteuil.net/docs/archlinux-consolefonts/).  
To change the font for the current session and preview all characters  
```
setfont Lat2-Terminus16.psfu.gz
showconsolefont
```
To persist your font choice, edit `vconsole.conf`  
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

## Install rEFInd boot manager
Install the rEFInd and efibootmgr packages. Do not shutdown your system until you complete this section or you will not be able to boot  
```
pacman -S refind
```
Run the install script to install rEFInd to the ESP partition  
```
refind-install
```
This will generate the file `/boot/refind_linux.conf`. As we are logged in chroot this will need updating with the correct values to avoid kernel panic on the next boot. First exit the chroot environment  
```
exit
```
Then get the UUID of the Archlinux partition, make a note of the UUID  
```
lsblk -o name,label,uuid
```
Finally, replace the contents of `/mnt/boot/refind_linux.conf` using the UUID of the Archlinux partition  
```
vim /boot/refind_linux.conf
"Boot using default options" "root=UUID=XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX rw"
```

## Reboot
Power off the machine  
```
poweroff
```
Remove the live USB, then reboot and you will be presented with the rEFInd boot screen. You may need to play with your BIOS to get rEFInd to load. On my laptop for example I needed to enter a custom boot entry in the BIOS  
```
EFI\refind\refind_x64.efi
```

## Login
Login as root, you may get some firmware warnings such as Wi-Fi cards, press enter to dismiss for now then proceed to login  
```
root
enter password set earlier
```

----
< [previous](https://github.com/mahmon/rice-gnu-linux/wiki/02-Partition-and-Format) | [next](https://github.com/mahmon/rice-gnu-linux/wiki/04-Initial-Archlinux-Setup) >
