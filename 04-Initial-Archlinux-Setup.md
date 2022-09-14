## Objectives
Enhance the our minimal Archlinux installation with wifi, a user account and some system utilities, all from the CLI
- Set up Wi-Fi
- Create a user account
- Run your first update to Archlinux

## Prerequisites
- Make sure you are continuing from previous section:
- Booted into Archlinux from your hard drive
- Logged in as root
- Connected to the internet via Ethernet

----

## Post Installation Network Set up
List device labels (e.g Ethernet - enp0s25) check status and set to up if required  
```
ip link
ip link set enp0s25 up
```
Enable and start NetworkManager  
```
systemctl status NetworkManager
systemctl enable NetworkManager
systemctl start NetworkManager
systemctl status NetworkManager
```
Reboot system and login as root again  
```
reboot
```
List devices and their connection, this should show Ethernet as green  
```
nmcli device
```
Check for inet ip4 address on Ethernet then ping as final test  
```
ip addr
ping 8.8.8.8
ctrl+c to exit ping
ping bbc.com
```
Add drivers for Wi-Fi card. This is optional, I had to do this for my laptop but didn't need to for my desktop. If the `nmcli device` command listed a Wi-Fi device such as wlan0 then you are all set for Wi-Fi drivers, skip down to the line 'Shutdown and restart'. List your pci devices, look for a network controller and identify your card  
```
lspci
```
Then search the arch wiki for your card driver and instructions. These instructions For Broadcom drivers for my laptop wifi card install b43-fwcutter and Install Broadcom firmware  
```
pacman -S b43-fwcutter
export FIRMWARE_INSTALL_DIR="/lib/firmware"
wget http://www.lwfinger.com/b43-firmware/broadcom-wl-6.30.163.46.tar.bz2
tar xjf broadcom-wl-6.30.163.46.tar.bz2
b43-fwcutter -w "$FIRMWARE_INSTALL_DIR" broadcom-wl-6.30.163.46.wl_apsta.o
rm broadcom-wl-6.30.163.46.*
```
Shutdown and restart. List devices and their connection status (up / down), if required set Wi-Fi to up and turn radio Wi-Fi on  
```
reboot
ip link
nmcli device
nmcli radio wifi on
```

## Connect to WIFI Network
Remove Ethernet cable, then list available Wi-Fi networks  
```
nmcli device wifi list
```
Connect with nmcli using your ISPs SSID and Password  
```
nmcli device wifi connect SSID password PASSWORD
```
Check connection is green, remove ethernet cable then ping  
```
nmcli device
ping bbc.com
```
If bbc.com ping fails try another site, if that fails restart and try ping again  

## Add an admin user account and update
Add your user account with default settings, then set a password  
```
useradd -m yourusername
passwd yourusername
```
Allow user to run admin tasks using `doas`. Add user to the group `wheel` then check membership  
```
gpasswd -a yourusername wheel
groups yourusername
```
Install and configure opendoas package to allow members of wheel group to issue commands as root  
```
pacman -S opendoas
vim /etc/doas.conf
permit persist :wheel

```
Note that `/etc/doas.conf` must end with a newline. Update permissions  
```
chown -c root:root /etc/doas.conf
chmod -c 0400 /etc/doas.conf
doas -C /etc/doas.conf && echo "config OK" || "config error"
```
Sudo is installed by default. Add user to `sudoers` file (needed when installing AUR packages)  
```
export EDITOR=/usr/bin/vim
visudo /etc/sudoers
```
Add the following line under User privilege specification  
```
yourusername ALL=(ALL:ALL) ALL
```
Now logout of root  
```
exit
```

## Configure VIM
Login as `yourusername` and set initial config for vim  
```
vim ~/.vimrc
"Turn on line numbering:
set number
"Reduce tabbed spaces from 8 to 4
set tabstop=4
"Allow paste from clipboard with CTRL+SHIFT+V
set paste
```
Create a sym-link for same vim configs to apply when using `doas` as root  
```
doas ln -s /home/yourusername/.vimrc /root/.vimrc
```

## System Management
It is recommended to perform full system upgrades regularly via `pacman`. Before upgrading, users are expected to visit the Arch Linux home page to check the latest news. When updates require out-of-the-ordinary user intervention an appropriate news post will be made  

Visit this link for more information:  
[https://wiki.archlinux.org/title/System_maintenance#Upgrading_the_system](https://wiki.archlinux.org/title/System_maintenance#Upgrading_the_system)  
Synchronise the package databases and upgrade system  
```
doas pacman -Syu
```

## Utilities Required
Install lshw, used for identifying hardware, and polkit to allow systemctl calls without root privilege  
```
doas pacman -S lshw polkit
```
Enable multilib for 32 bit application support  
```
doas vim /etc/pacman.conf
```
Uncomment the following lines of code  
```
[multilib]
Include = /etc/pacman.d/mirrorlist
```
Synchronise and update again  
```
doas pacman -Syu
```

## Removing unused packages (orphans)
Recursively remove orphans and their configuration files  
```
doas pacman -Qtdq | doas pacman -Rns -
```
If no orphans were found, the output is `error: argument '-' specified with empty stdin` This is expected as no arguments were passed to pacman -Rns because there were no orphans at this time  

## Reboots and Shutdowns
You can now shutdown or reboot from the user account using sytemd calls  
```
reboot
poweroff
```

----
< [previous](https://github.com/mahmon/rice-gnu-linux/wiki/03-Install-Base-Archlinux) | [next](https://github.com/mahmon/rice-gnu-linux/wiki/05-Install-Ubuntu) >
