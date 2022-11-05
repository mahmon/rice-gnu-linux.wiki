## Objectives   
Make Archlinux useable beyond the command line and lay the foundation for 'ricing'   
- Enable video card
- Install a window manager
- Launch window manager on boot up

## Prerequisites   
- Completed all previous sections
- Booted into Arch and check your network connection is still working

----
## Update Arch   
If it has been sometime since you launched Archlinux there will likely be many updates as Archlinux is a rolling release. Update before moving on. If you have any problems updating you may need to clean your package cache and update your archlinux-keyring. Once done try updating again
```
doas pacman -S archlinux-keyring
doas pacman -Sc
doas pacman -Syu
```

## Enable Video   
First identify your graphics card with the following command
```
lshw -C video  
```
Then search the [Archlinux Wiki](https://wiki.archlinux.org) for more information about the appropriate drivers for your card. For example, my current desktop has an Nvidia GTX1650 and requires the following packages to be installed   
```
doas pacman -S nvidia
doas pacman -S nvidia-utils
doas pacman -S lib32-nvidia-utils
reboot
```
After installing the Nvidia driver your tty console might display at a lower resolution, to display the console at the native resolution of your monitor change the `/boot/efi/EFI/refind/refind.conf` file at around line 243   
```
use_graphics_for linux
```
Finally, install xorg group and xorg-xinit display server
```
doas pacman -S xorg xorg-xinit
```

## Add Window Manager   
Instead of a full desktop, we will run Archlinux with a lightweight window manager, i3wm. Specifically we will install a fork of i3wm that has the option to add rounded corners and gaps between the windows. We will install this from the Archlinux User Repositories, the AUR. First install git   
```
doas pacman -S git
```
Then create a `Builds` folder in your home directory, cd into it and clone the required repository
```
mkdir ~/Builds
cd Builds
git clone https://aur.archlinux.org/i3-gaps-rounded-git.git
```
Now move into the repo directory and run the `makepkg` command to build the package ready for installation. If you run into problems try updating Archlinux with `doas pacman -Syu` and run the `makepkg` command again   
```
cd i3-gaps-rounded-git
makepkg -s -c PKGBUILD
```
Finally, install the package using pacman   
```
doas pacman -U <package_name-version-architecture>.pkg.tar.zst
```
To run updates on AUR packages see this [article](https://wiki.archlinux.org/title/Arch_User_Repository#Getting_started) in the Archlinux wiki.

##Add a Terminal Emulator, App launcher and Browser
Update your system and then install Alacritty terminal emulator, Rofi launcher and Firefox browser with the following commands. We will also install the d-menu and i3status packages that i3wm uses as default   
```
daos pacman -Syu
doas pacman -S dmenu i3status
doas pacman -S alacritty rofi firefox
```

## Initial Test   
Now it is time for an initial test. First reboot, then launch i3
```
reboot
startx /usr/bin/i3
```
If i3wm launches you will be given the chance to create a config file, choose your preferred mod key and do this for the first launch, I prefer to use ALT as the default mod key. To test if Alacritty runs open a terminal window with the default key bind `alt-enter`   

Now open a Firefox browser window using d-menu. Use the key bind `alt-d` to launch d-menu then type `firefox` and hit enter to launch it. You should have a browser window open next to the alacritty terminal window. You can use the mouse or `alt-left arrow` to move back to terminal window   

## Launch i3 at Login   
To set i3 to launch by default when you start Archlinux we need to alter the startx configuration file and then run that file after login on the console (boot back into Archlinux and launch i3 as above). First, copy the default `xinitrc` file and make initial changes to launch i3 with `startx` command
```
cp /etc/X11/xinit/xinitrc /home/<username>/.xinitrc
vim ~/.xinitrc
```
Remove the last few lines that start twm, xterm and xclock and replace with the following
```
exec i3
```
Then, to automatically execute `startx` command on login edit your bash profile file
```
doas vim ~/.bash_profile
```
Simply add the following if statement to the end of the file, note that whitespace is important here
```
if [ -z "${DISPLAY}" ] && [ "${XDG_VTNR}" -eq 1 ]; then
    exec startx
fi
```
Finally, reboot and check that i3 launches
```
reboot
```

## Enable Audio   
At this stage we will enable a single audio output source, in this case the HDMI socket of my graphics card, later we will use `pulseaudio` to manage this and other sources such as the headphone jack. First add ALSA utilities and firmware
```
doas pacman -S alsa-utils alsa-firmware
```
By default ALSA may have channels muted, use the command `alsamixer` to visually check levels and unmute channels. There maybe be more than one card, use F6 to check. Use arrows to adjust channel and volume, and the M key to toggle mute on a channel. ESC will close Alsamixer. Next, display all sound card details to get card number and device number
```
aplay -l 
```
To test audio on a specific card / device pairing use the `speaker-test` using the `-D` flag to specify a device. Note that first digit is the card number and the second digit is the device. The flag `-c2` is telling the test to run on 2 channels; stereo speakers
```
speaker-test -D plughw:1,7 -c2
```
NOTE: You will probably have an analog pairing for your headphone jack `0,0 for example` and a separate digital pairing for your HDMI port. Play around with the values of `plughw:` above until you get sound out of where you want it. Finally make an `.asoundrc` config file to default sound output to the pairing that worked in your speaker test. Note the names of my monitor and graphics card will need to be changed for your set up.
```
vim ~/.asoundrc

pcm.LGMonitorHDMI {
    type hw
    card NVidia
    device 7
}

pcm.!default {
    type plug
    slave.pcm "LGMonitorHDMI"
}
```
You should now be able to run the `speaker-test` without needing to specify the device
```
speaker-test -c2
```
NOTE: We will add a more sophisticated set up later to allow headphones hot plug and volume control

## Configure i3   
Open a terminal in i3 with `ALT+ENTER`, note that to quit any window is `ALT+SHIFT+Q`. In the terminal type various special characters to check you have a the correct keyboard layout / correct keymaps. If not you may have to create a keyboard config file using the localectl command. See [this article](https://wiki.archlinux.org/title/Xorg/Keyboard_configuration) if you need to make changes   

Now create a key binding for rofi so you can then use `mod+d` to launch rofi instead of d-menu
```
vim ~/.config/i3/config
alter the dmenu line to the following:
bindsym $mod+d exec —-no-startup-id “rofi -modi drun, run -show drun”
```
Reload i3 with the keybind `ALT+SHIFT+R` and then launch rofi with `ALT+D`. Assuming all works you can now use rofi to launch applications and you can remove dmenu   
```
doas pacman -R dmenu
```
Then, comment out the lines for changing layout to stacked or tabbed, as it does not look good with gaps and rounded corners set up
```
vim ~/.config/i3/config
# bindsym $mod+s layout stacking
# bindsym $mod+w layout tabbed
```
Finally add gaps and rounded corners   
```
vim ~/.config/i3/config
# Add the following to the end of the file
for_window [class="^.*"] border pixel 0 
gaps inner 24
gaps outer 12
border_radius 4
```
Press `ALT+SHIFT+R` to reload i3, gaps and rounded corners should be present. Adjust the values to what you think looks best. Note that things will not look too pretty at this stage but we will fix that later when we rice   

## i3 Commands   
Assuming that ALT is the MOD key, the following keyboard shortcuts are some of the most useful. The full cheatsheet can be found [here](https://i3wm.org/docs/refcard.html)   

**Basics**
- `ALT + ENTER` > Launch a new window with a terminal in it   
- `ALT + v` > Set container to vertical split to place next window underneath the preceding one   
- `ALT + h` > Set container to horizontal split to place next window next to the preceding one   

**Launch and Quit**
- `ALT + d` > Open `Rofi`   
  - Type name of app to launch and press enter   
  - Or hit `ESC` to close `Rofi`   
- `ALT + SHIFT + Q` > Quit the focused window and application   

**Move Windows**
- `ALT + arrow keys` > Shift focus up down left right
  - Focus also shifts automatically to a window if the mouse pointer moves into it
- `ALT + SHIFT + arrow keys` > Move the focused window up down left right   
- `ALT + SHIFT + SPACE` > Toggle floating window mode 
- `ALT + SHIFT + arrow keys` > Move floating window up down left right
  - `ALT + Left click and drag` can also be used to move a floating window

**Resize Windows**
- `ALT + f` > Toggle focused window fullscreen, works on floating and docked windows
- `ALT + r` > Enter resize mode   
- `arrow keys` > Resize the focused window
  - Works on floating and docked windows
  
**Workspaces**
- `ALT + 0-9` > Switch to another workspace   
- `ALT + SHIFT + 0-9` > Moved focused window to another workspace   

To shutdown the system, open a terminal and issue the following command
```
poweroff 
```

----
< [previous](https://github.com/mahmon/rice-gnu-linux/wiki/07-software-equivalents) | [next](https://github.com/mahmon/rice-gnu-linux/wiki/09-rice-arch-part-i) >
