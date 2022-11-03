## Objectives
Make Archlinux look more appealing without adding any significant overhead to performance   
- Make desktop and windows look better   
- Create a custom status bar   
- Add some relevant widgets to status bar   

## Prerequisites
- Completed all previous sections   
- Booted into Arch with network connection working   

----
## Github CLI
It can be useful to store your wallpapers and config files in a github repo for rebuilding later. Install github command line tools, launch the authentication and follow the on screen instructions, choosing https and auth via web browser
```
doas pacman -S github-cli
gh auth login
```

## Add Wallpaper
Make directories for downloads and Wallpapers and install 'feh'. Use `ALT+Enter` to launch a terminal window   
```
mkdir ~/Downloads ~/Wallpaper
doas pacman -S feh
```
Use `ALT+D` to open rofi and launch Firefox. Then browse for a wallpaper image, download it, and move it into the Wallpaper directory. Finally, open it with `feh` using the background scale flag to test how it looks      
```
mv ~/Downloads/<filename>.jpg ~/Wallpaper/
feh --bg-scale ~/Wallpaper/<filename>.jpg
```
If you are happy add the following line to the end of the i3 config file to run this command on launch   
```
exec_always --no-startup-id feh --bg-scale ~/Wallpaper/<filename>.jpg
```
reboot to test it loads okay

## Add Compositor
Adding a compositor will allow us to make windows semi transparent and add shadows. Install picom and copy the default config file   
```
doas pacman -S picom
mkdir ~/.config/picom
cp /etc/xdg/picom.conf ~/.config/picom/ 
```
Open `picom.conf` in vim and add an opacity rule to override configs for certain classes, for example to make Alacritty 90% transparent when focused and 70% when not add the following code at the bottom of the opacity section
```
opacity-rule = [
	"70:class_g = 'Alacritty' && !focused",
	"90:class_g = 'Alacritty' && focused"
];
```
NOTE: you can get window class by running this command `xprop WM_CLASS` and clicking on the window. Next add a background blur block at the bottom of the background blurring section   
```
blur:
{
	method = "gaussian";
	size = 5;
	deviation = 10;
}
```
In the general section set the following parameters
```
backend = "glx";
vsync = true;
detect-rounded-corners = true;
use-ewmh-active-win = true;
```
Finally, add a glowing border on focused windows with a colour that suits the look you going for. In the shadows section set the following parameters and add `!focused` to the `shadow-exclude` array    
```
shadow = true;
shadow-radius = 8;
shadow-offset-x = -8;
shadow-offset-y = -8;
shadow-color = "#ffbf00";
shadow-exclude = [
    "!focused",
    etc...
];
```
You can now run picom to test the results
```
picom --experimental-backends
```
If all is well add the following code to the end of the i3 config file to run picom at launch
```
exec —-no-startup-id picom --experimental-backends
```
Relaunch i3 with `ALT+SHIFT+R` to reload and test your results


## Adding Fonts
Install font awesome and remove regular icons (we will use the solid icons only)
```
doas pacman -S ttf-font-awesome
doas rm /usr/share/fonts/TTF/fa-regular-400.ttf
```
Install unzip with `doas pacman -S unzip`. Then install Yosemite San Francisco Font. Open Firefox and navigate to this repo [https://github.com/supermarin/YosemiteSanFranciscoFont](https://github.com/supermarin/YosemiteSanFranciscoFont) and follow the link in the manual install instructions to download the file. Next, use unzip command to extract font files, make a directory to store them in, and copy the fonts for system wide use with a wild card
```
unzip Downloads/YosemiteSanFranciscoFont-master.zip
doas mkdir /usr/share/fonts/TTF/YosemiteSanFrancisco/
doas cp Downloads/<yosemite_folder>/*.ttf /usr/share/fonts/TTF/YosemiteSanFrancisco/
```
Finally, update the font cache `fc-cache -f -v`

## Style i3 Bar
Adjust the i3 config file (line 16) to change the system font   
```
font pango:System San Francisco Display Bold 12
```
In the `bar {}` section at the bottom of the config file, set variables for colours and update the bar code as shown below. This will style the bar, adjust the hex values of the variables to suit the wallpaper. Note that some hex values have an additional two digits used to set alpha values
```
set $bar-bg	    #00000090
set $separator	#ffffff
set $bar-text	#eeeeee
set $foc-wksp	#cf0a0a
set $inact-wksp	#00000090
set $urg-wksp	#1793do90

bar {
    status_command i3status
	position top
	height 25
	i3bar_command i3bar --transparency
	colors {
		background  $bg-bar
		separator   $separator
		#workspace_name     #border_colour  #background_colour #text_colour
		focused_workspace	$foc-wksp       $foc-wksp	$bar-text
		inactive_workspace	$inact-wksp	    $inact-wksp	$bar-text
		urgent_workspace	$urg-wksp	    $urg-wksp	$bar-text
	}
}
```

## Add i3Blocks Module
Replace i3Status with the i3Blocks module
```
doas pacman -S i3blocks
```
In the `bar {}` section of i3 config file alter the first line to load i3blocks
```
status_command i3blocks
```
Reload i3 with `ALT + SHIFT + R`. Copy the default i3Blocks config file to use for customising the bar
```
mkdir .config/i3blocks
cp /etc/i3blocks.conf ~/.config/i3blocks/config
```
Use vim to delete all default blocks and set separator values
```
vim ~/.config/i3blocks/config
separator=false
separator_block_width=0
```

## Arch Logo Shutdown Block
Add the Archlinux logo to the bar and use it to create a shutdown menu. Install the aur logo font (remember to cd into repo before making)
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
command=scripts/shutdown_menu
markup=pango
color=#1793d0
interval=0
```




Copy ‘shutdown_menu’ script from i3blocks/scripts in the repo and make executable
# mkdir ~/.config/i3blocks/scripts
# cp ~/GitRepos/arch-riced/i3blocks/shutdown_menu ~/.config/i3blocks/scripts
# chmod +x ~/.config/i3blocks/scripts/shutdown_menu

Copy i3blocks config file from git repo to enable all blocks
# cp ~/GitRepos/arch-riced/i3blocks/config ~/.config/i3blocks/config

If not done already, copy i3 config file from git repo to enable key bind signals
# cp ~/GitRepos/arch-riced/i3/config ~/.config/i3/config





## Todo
- clean up config files
- store them in the repo

----
< [previous](https://github.com/mahmon/rice-gnu-linux/wiki/08-back-to-archlinux) | 
