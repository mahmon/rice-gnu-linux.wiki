## Objectives
Install a beginner friendly distribution to get up and running in GNU/Linux as quickly as possible
- Install Ubuntu on separate partition to Archlinux
- Test both distributions boot successfully
- Install rEFInd boot manager and configure for multi-booting into either distribution
- Style rEFInd to look good

## Prerequisites
- Make sure you have completed all previous sections  
- Ethernet cable

----

## Ubuntu installation image
Use the link below to download an Ubuntu installation image:

[https://ubuntu.com/#download](https://ubuntu.com/#download)

## Prepare an installation medium
The page linked below gives instructions on how to create a bootable Ubuntu USB drive

[https://ubuntu.com/tutorials/install-ubuntu-desktop#3-create-a-bootable-usb-stick](https://ubuntu.com/tutorials/install-ubuntu-desktop#3-create-a-bootable-usb-stick)

## Boot the live environment
Insert the USB, boot your PC and make sure that the USB has boot priority. Connect your ethernet cable ready to download updates during installation

## Installation
Once booted, select the install ubuntu option from the install screen:
- Choose your keyboard, continue
- Normal installation option, download updates and install third party software, continue
- Choose something else option, continue

On the next screen you are presented with all the partitions we set up earlier:
- Double click `dev/sda4`
- Use all the space
- Use as Ext4 journaling file system
- Format the partition
- Set mount point to `/`
- Click ok

In the device for boot loader installation section choose your ESP partition;
- `/dev/sda1`

Click install now, ignore the warning and continue
- Select time location
- Fill in all your details
- Don't use active directory
- Click continue

When finished select restart now, remove the USB and hit enter.

## Boot and efibootmgr
You may need to play with your BIOS or manually select boot entries to get to the grub loader screens. On my laptop for example I ned to hit `f9` to get to the boot menu and manually select the `ubuntu` or `archlinux` entry:
- boot archlinux and check you can login in and all is fine, then `poweroff`
- boot ubuntu and check you can login in and all is fine
- set up WiFi in ubuntu via the taskbar menu, then `poweroff`

For now set the system to launch the `ubuntu` grub entry as this gives the option to boot to Archlinux or Ubuntu. Note: For my laptop I needed to enter a custom boot entry in the BIOS to avoid having to hit f9 every time
```
EFI\ubuntu\grubx64.efi
```

Depending on your set up you may have some old efi entries stored in NVRAM that are no longer relevant. List the entries in a terminal window; you can use the keyboard shortcut `CTRL+ALT+T` to launch a terminal window in Ubuntu
```
efibootmgr
```

If there are any entries that you want to remove use the following command, you do not need to include and 0 prefixes, for example entry 0001 would be removed as follows:
```
efibootmgr --delete-bootnum --bootnum 1
```

Restart and you should now be able to easily choose to boot to Archlinux or Ubuntu from the grub menu, reboot to both again just to check you can login and access the internet via WiFi, use `ping` to test as before.

## Install rEFInd boot manager
Boot into Ubuntu, open a terminal and install the rEFInd package, a terminal prompt screen will appears asking you to confirm installation to the ESP partition, select yes
```
sudo apt install refind
```

After installation list the `efibootmgr` boot options and you should now see rEFInd Boot Manager listed as the first option
```
efibootmgr
```

Reboot and you should now find rEFInd has replaced grub as the default boot loader. Again you may need to mess around in the BIOS with the boot order, especially if you added a custom boot entry.





## Configure rEFInd for multi-booting into either distribution
Todo

## Style rEFInd to look good
Todo

----
< [previous](https://github.com/mahmon/rice-gnu-linux/wiki/04-Initial-Archlinux-Setup) | [next](https://github.com/mahmon/rice-gnu-linux/wiki/06-tbc) >
