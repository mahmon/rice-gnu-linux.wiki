_Make sure you are continuing from previous section; booted into a live Archlinux environment, connected to the internet and with your hard disk correctly partitioned and formatted._

## Objectives
Install a very minimal Archlinux on the first partition whilst continuing to only work in the CLI
- Install Archlinux

## Mount the file systems
Mount BOOT partition
```sh
mkdir /mnt/boot
mount /dev/sda1 /mnt/boot
```

## Mount SWAP partition
swapon /dev/sda2
```sh
Mount ROOT partition
mount /dev/sda3 /mnt
```

## Install essential packages
Install the base package, Linux kernel and firmware for common hardware
```sh
pacstrap /mnt base base-devel linux linux-firmware
```

Install Network Manager and Vim
```sh
pacstrap /mnt networkmanager vim
```

## Configure the system
Generate an fstab file (use -U to define by UUID)
```sh
genfstab -U /mnt >> /mnt/etc/fstab
```

Check the resulting file and edit it in case of errors.
```sh
cat /mnt/etc/fstab
```

Change root into the new system:
```sh
arch-chroot /mnt
```

## Localisation
Set the time zone (for example Europe/London in place of Region/City) by creating file link
```sh
ln -sf /usr/share/zoneinfo/Region/City /etc/localtime
```

Run hardware clock to generate /etc/adjtime:
```sh
hwclock --systohc
```

Edit /etc/locale.gen and uncomment en_US.UTF-8 UTF-8 and other needed locales
Note that you need the US locale for steam to run.
```sh
vim /etc/locale.gen
i - insert mode
esc - normal mode
:wq - write and quit
```

Generate the locales by running:
```sh
locale-gen
```

Create the locale.conf file, and set the LANG variable accordingly:
```sh
echo LANG=en_GB.UTF-8 > /etc/locale.conf
export LANG=en_GB.UTF-8
```

## Set Keyboard and Console Font
Set the console keyboard layout
```sh
echo KEYMAP=uk > /etc/vconsole.conf
```

The default terminal font (CP437) can be changed. To list fonts on the systems
```sh
ls /usr/share/kbd/consolefonts
```

An image of most available fonts can be seen here: [https://alexandre.deverteuil.net/docs/archlinux-consolefonts/](https://alexandre.deverteuil.net/docs/archlinux-consolefonts/)

To change the font for the current session and preview all characters
```sh
setfont Lat2-Terminus16.psfu.gz
showconsolefont
```

To persist your font choice, edit vconsole.conf
```sh
vim /etc/vconsole.conf
FONT=Lat2-Terminus16
```

----
< [previous](https://github.com/mahmon/rice-gnu-linux/wiki/02-partition-and-format) | [next](https://github.com/mahmon/rice-gnu-linux/wiki/04-tbc) >

