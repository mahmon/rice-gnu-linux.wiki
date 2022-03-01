## Arch installation image
Use the link below to download and arch installation image:

[https://archlinux.org/download/](https://archlinux.org/download/)

## Prepare an installation medium
The page linked below gives instructions on how to create an Arch Linux Installer USB drive. Note, when you have any issues remember the phrase ‘check the wiki’!

[https://wiki.archlinux.org/title/USB_flash_installation_medium](https://wiki.archlinux.org/title/USB_flash_installation_medium)

## Boot the live environment
Insert the USB, boot your PC and enter bios. Disable secure boot and, if possible, set UEFI mode only; no hybrid CSM or legacy boot. Make sure that the USB has boot priority.

## Set the console keyboard layout
Once Archlinux launches, type a few special symbols such as @ and # to check you have the correct keyboard layout loaded. If not you can change it with the `loadkeys` command. For example uk keyboard:
```
loadkeys uk
```

## Verify the boot mode
Check that UEFI boot mode was successful by entering the command below. If the command shows the directory contents without error, then the system is booted in UEFI mode.
```
ls /sys/firmware/efi/efivars
```

Note: The command `ls` will list the contents of the current working directory (the directory you are currently in). If `ls` is followed by a pathname then it will list the contents of the directory located at that location. You can clear the terminal screen with the `clear` command.
```
clear
```
