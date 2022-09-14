## Objectives
Install a beginner friendly distribution to get up and running in GNU/Linux as quickly as possible  
- Install Ubuntu on separate partition to Archlinux, without default grub bootloader
- Add Ubuntu to rEFInd boot manger
- Test both distributions boot successfully from rEFInd
- Style rEFInd to look good

## Prerequisites
- Make sure you have completed all previous sections  
- Ethernet cable (maybe)

----

## Ubuntu installation image
Use the link below to download an Ubuntu installation image:  
[https://ubuntu.com/#download](https://ubuntu.com/#download)

## Prepare an installation medium
The page linked below gives instructions on how to create a bootable Ubuntu USB drive  
[https://ubuntu.com/tutorials/install-ubuntu-desktop#3-create-a-bootable-usb-stick](https://ubuntu.com/tutorials/install-ubuntu-desktop#3-create-a-bootable-usb-stick)

## Boot the live environment
Insert the USB, boot your PC and make sure that the USB has boot priority. Connect your Ethernet cable ready to download updates during installation  

## Installation
Once booted, if you were able to install Archlinux without the Ethernet cable then select the `Try Ubuntu` option, connect to your Wi-Fi via the system menu (top right corner) then double click the install Ubuntu icon on the desktop, otherwise connect your Ethernet cable and select the `Install Ubuntu` option from the install screen  
- Choose keyboard layout, continue
- Normal installation, download updates and install third party software, continue
- Choose something else option, continue

On the next screen you are presented with all the partitions we set up earlier:  
- Double click `/dev/sda4`
- Use all the space
- Use as Ext4 journaling file system
- Format the partition
- Set mount point to `/`
- Click OK

On the Device for boot loader installation section  
- select the ESP partition `/dev/sda1`

Click install now, ignore the warning and continue  
- Select time location
- Fill in all your details
- Don't use active directory
- Click continue

When finished select restart now, remove the USB when prompted and hit enter  

## Dual Boot
When your computer restarts you should see the rEFInd menu now has an Ubuntu option (again you may need to mess with you BIOS to boot to rEFInd), check that you can boot into Ubuntu without issues. Once Ubuntu launches:  
- Complete initial set up dialogue
- Remove Ethernet cable
- Open system menu (top right corner) and set up Wi-Fi
- If an update dialogue appears run all updates, restart

If you have graphics issues you may need to add proprietary drivers for your GPU  
- click show applications (bottom left)
- type `software & updates` and launch it
- click on `additional drivers` tab and install appropriate drivers
- you may need to reboot for drivers to take effect

Boot into Ubuntu again as a final check, and check you can login and connect to the Wi-Fi. Reboot and this time do the same for Archlinux, check you can launch it from rEFInd, login and use ping to check your Wi-Fi  

## Style rEFInd to look good
The following sections will be carried out in Archlinux as that is where we initially installed rEFInd. First boot into Archlinux then add a rEFInd theme, this one is simple and easy to work with:  
[https://github.com/bobafetthotmail/refind-theme-regular](https://github.com/bobafetthotmail/refind-theme-regular)  
I recommend using the [quick installation method](https://github.com/bobafetthotmail/refind-theme-regular#installation-quick) with these settings:  
- refind insall location `/boot/efi/EFI/refind`
- small icons
- dark theme
- `no` to preserving secondary config file
- `yes` to delete download

Reboot and you should see rEFInd looks a bit better!   

Use vim to adjust the file `/boot/efi/EFI/refind/refind.conf` to set the screen resolution, change the background image and clean up the interface a bit:  
```
doas vim /boot/efi/EFI/refind/refind.conf
```
- line 76 `hideui hints` to remove text instructions from bottom of screen
- line 113 `banner_scale fillscreen` to avoid cropping or borders
- line 191 `resolution 1920 1080` to set the screen resolution to match your monitor
- line 280 `showtools hidden_tags,exit,shutdown` to show minimal non boot tools

Use vim to adjust the rEFInd theme file:  
```
doas vim /boot/efi/EFI/refind/themes/refind-theme-regular/theme.conf
```
- comment out line 28
- add new line below `banner refind_bg.png`

If you do nothing else, on the next boot rEFInd will use the default banner. To avoid this find a suitable image and place it in the refind folder, this may be easier to do if you login to Ubuntu  
- find or make a png of the right size and aspect for your monitor
- rename it to `refind_bg.png`
- place it in the refind folder `/boot/efi/EFI/refind/`

Alternatively use my image from this repo, installing it from the CLI in Archlinux. Download the image and move it to `/boot/efi/EFI/refind/` from your home folder. You will get a warning when using the `mv` command that it failed to preserve ownership, you can ignore this warning, the file has been moved but now marked as owned by root  
```
wget https://raw.githubusercontent.com/mahmon/rice-gnu-linux/main/wallpapers/refind_bg.png
doas mv refind_bg.png /boot/efi/EFI/refind
```

## Clean up rEFInd menu
To make Archlinux and Ubuntu boot in a quiet clean way with minimal console log message we can add custom menu entries. Use vim to adjust the file `/boot/efi/EFI/refind/refind.conf`:  
```
lsblk -o name,label,partlabel,partuuid
doas vim /boot/efi/EFI/refind/refind.conf
```

Add the following code at the bottom of the file just before the last section that loads the theme, adding the PARTUUID of the Archlinux partition:  
```
menuentry "Archlinux" {
  icon    /EFI/refind/themes/refind-theme-regular/icons/128-48/os_arch.png
  volume  "Archlinux"
  loader  /boot/vmlinuz-linux
  initrd  /boot/initramfs-linux.img
  options "root=PARTUUID=xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx rw quiet splash console=tty12"
}
```

Reboot and test the new Archlinux icon loads Archlinux. Repeat the process and add the following second custom menu entry for Ubuntu:  
```
menuentry "Ubuntu" {
  icon    /EFI/refind/themes/refind-theme-regular/icons/128-48/os_ubuntu.png
  volume  "Ubuntu"
  loader  /boot/vmlinuz
  initrd  /boot/initrd.img
  options "root=PARTUUID=xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx rw quiet splash"
}
```

Reboot and test the new Ubuntu icon loads Ubuntu. Finally reboot to rEFInd menu and for each boot icon other than the two we have just added select the icon and press delete to hide it. You can use the manage hidden tags tool to unhide these icons if required. Note that each time you update Ubuntu you may get a new icon added to the rEFInd menu, you can hide this using the minus key and keep using this custom entry  

----
< [previous](https://github.com/mahmon/rice-gnu-linux/wiki/04-Initial-Archlinux-Setup) | [next](https://github.com/mahmon/rice-gnu-linux/wiki/06-ubuntu-setup) >
