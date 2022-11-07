## Objectives
Continue ricing Archlinux to look more appealing without adding any significant overhead to performance   
- Additional styling   
- Customise the status bar   
- Add some relevant widgets   

## Prerequisites
- Completed all previous sections   
- Booted into Arch with network connection working   

----
## Arch Logo Shutdown Block
Add the Archlinux logo to the bar and use it to launch a shutdown menu. Install the logo font from the AUR (remember to cd into repo before making)
```
cd ~/Builds
git clone https://aur.archlinux.org/ttf-font-logos.git
makepkg -s -c PKGBUILD
doas pacman -U *.pkg.tar.zst
```
Install LibreOffice with `doas pacman -S libreoffice-still`. Launch libre office writer and on a blank page select the font `font-logos` and insert a special character, this will allow you to add the Archlinux logo to the document. Copy this character then add the following code to the i3Blocks config file, pasting the Archlinux logo into the `full_text` line in place of `X`
```
[Arch Logo]
full_text=<span font_family='font-logos'> X </span>
color=#00a2ff
command=scripts/shutdown_menu
interval=0
```
Make a directory to store i3Blocks scripts in, copy the `shutdown_menu` script from my repo and make it executable
```
mkdir ~/.config/i3blocks/scripts
cd ~/.config/i3blocks/scripts
wget https://raw.githubusercontent.com/mahmon/rice-gnu-linux/main/scripts-configs/i3blocks/scripts/shutdown_menu
chmod +x shutdown_menu
cd ~
```
Reload i3 and the Archlinux logo should now be clickable and produce a small rofi menu that can be used to reboot, shutdown etc. Later we will style ROFI to make this look better

## i3Blocks Username and Time
Add your full name to your user in the comment section
```
doas usermod -c "Full Name" <username>
```
Add the following to the i3Blocks config file above the previous code block
```
[User]
command=scripts/user
interval=once
```
Copy the `user` script from my repo and make it executable
```
cd ~/.config/i3blocks/scripts
wget https://raw.githubusercontent.com/mahmon/rice-gnu-linux/main/scripts-configs/i3blocks/scripts/user
chmod +x user
```
Add the following to the i3Blocks config file above the previous code block
```
[Time]
command=scripts/time
interval=1
```
Copy the `time` script from my repo and make it executable
```
cd ~/.config/i3blocks/scripts
wget https://raw.githubusercontent.com/mahmon/rice-gnu-linux/main/scripts-configs/i3blocks/scripts/time
chmod +x time
```

## i3Blocks WiFi, Focused Window and Arch Updates
For wifi status first Install iw
```
doas pacman -S iw
```
Add the following to the i3Blocks config file above the previous code block
```
[Wifi]
command=scripts/wifi
interval=10
```
Copy the `wifi` script from my repo and make it executable
```
cd ~/.config/i3blocks/scripts
wget https://raw.githubusercontent.com/mahmon/rice-gnu-linux/main/scripts-configs/i3blocks/scripts/wifi
chmod +x wifi
```
For focused window first Install xdotool
```
doas pacman -S xdotool
```
Add the following to the i3Blocks config file above the previous code block
```
[Active-Window]
command=scripts/window
interval=repeat
```
Copy the `window` script from my repo and make it executable
```
cd ~/.config/i3blocks/scripts
wget https://raw.githubusercontent.com/mahmon/rice-gnu-linux/main/scripts-configs/i3blocks/scripts/window
chmod +x window
```
For arch updates first Install pacman-contrib
```
pacman -S pacman-contrib
```
Add the following to the i3Blocks config file just above the Arch Logo code block
```
[Num-Updates]
command=scripts/updates
interval=1800
```
Copy the `updates` script from my repo and make it executable
```
cd ~/.config/i3blocks/scripts
wget https://raw.githubusercontent.com/mahmon/rice-gnu-linux/main/scripts-configs/i3blocks/scripts/updates
chmod +x updates
```

## System Font
Change system font to Yosemite San Francisco. First install ‘lxappearance’ package
```
pacman -S lxappearance
```
Run via ROFI and increase text size by one and apply to generate the following configs:
```
.gtkrc-2.0
.config/gtk-3.0/settings.ini
```
Use Vim to change font value manually in both files to `System San Francisco Display Regular 10`

## GTK Theme, Icons and Cursors
Clone two AUR packages into the builds directory
```
cd Builds
git clone https://aur.archlinux.org/orchis-theme.git
git clone https://aur.archlinux.org/paper-icon-theme.git
```
cd into each package directory, make package with -s and -c flags and install with pacman
```
makepkg -s -c PKGBUILD
pacman -U <package_name-version-architecture>.pkg.tar.zst
```
Open LXAppearance and make the following changes
- on the Widget tab select Orchis-Dark
- on the Icon Theme tab select Paper
- on the Mouse Cursor tab select Paper
- on the Font tab    enable antialiasing and hinting
- on the Other tab toolbar text only, uncheck images on buttons and menus

## Style ROFI
Rofi is styled in two places, a config file and a theme file that is called from the config file. Copy these two files from my repo and customise to suit your tastes. Note that the theme file `*{}` contains colour variables in rgb format, set your theme colours here. Note that the second block of code in the theme file, `window{}`, has large values for padding based on my large monitor, adjust these to suit your monitor size 
```
mkdir .config/rofi
cd .config/rofi/
wget https://raw.githubusercontent.com/mahmon/rice-gnu-linux/main/scripts-configs/rofi/config.rasi
cd /usr/share/rofi/themes/
doas wget https://raw.githubusercontent.com/mahmon/rice-gnu-linux/main/scripts-configs/rofi/rofirice.rasi
```
Adjust the i3 config file to show icons when launching rofi and reload i3
```
bindsym $mod+d exec --no-startup-id "rofi -show drun -show-icons"
```
Finally, to clean up the drun menu and remove items, look for .desktop files in `/usr/share/applications`. For each item your want to remove from menu, open .desktop with doas vim and add `NoDisplay=true`

## Style Vim and Alacritty
For Vim, turn on syntax highlighting, allow paste in insert mode, show line numbers, show line and column numbers, and reduce default tab stops to 4 spaces, use vim to edit your vim config file `~/.vimrc` as follows
```
"Turn on Syntax highlighting:
syntax on
"Set line number colour to grey:
hi LineNr ctermfg=Grey
"Allow cust and paste in insert mode with CTRL+SHIFT+V:
set paste
"Show line numbers
set number
"Show line and column number bottom right:
set ruler
"Set tab stops to 4 spaces:
set tabstop=4
```
For Alacritty, first install the Meslo font from the AUR. As above with other AUR packages, once cloned cd into the repo use `makepkg -s -c PKGBUILD` to build the package and then install with pacman using the -U flag
```
cd ~/Builds
git clone https://aur.archlinux.org/ttf-meslo.git
```
Then create a directory and copy the `alacritty.yml` file from my git repo. Adjust colours and fonts to suit your theme and tastes
```
mkdir ~/.config/alacritty/
cd ~/.config/alacritty/
wget https://raw.githubusercontent.com/mahmon/rice-gnu-linux/main/scripts-configs/alacritty/alacritty.yml
```

# i3Lock 
Install AUR package i3lock-color
```
cd ~/Builds
git clone https://aur.archlinux.org/ttf-meslo.git
```
Make a directory and copy i3lock script from Git repo, make executable, and customise to suit your theme
```
mkdir ~/.config/i3lock_script
cd ~/.config/i3lock_script
wget https://raw.githubusercontent.com/mahmon/rice-gnu-linux/main/scripts-configs/i3lock/i3lock_script
chmod +x i3lock_script
```
Finally, add a keybind in the i3 config file to allow you lock your screen with `ALT+SHIFT+X`
```
bindsym $mode+Shift+x exec --no-startup-id ~/.config/i3lock/i3lock_script
```

## Todo
Carry on from middle of page 45 of my notes
- clean up config files
- store them in the repo

----
< [previous](https://github.com/mahmon/rice-gnu-linux/wiki/09-rice-arch-part-i) | 
