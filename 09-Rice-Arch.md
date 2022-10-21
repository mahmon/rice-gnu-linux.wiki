## Objectives
Make Archlinux look more appealing without adding any significant overhead to performance   
- Make desktop and windows look better   
- Create a custom status bar   
- Add some relevant widgets to status bar   

## Prerequisites
- Completed all previous sections   
- Booted into Arch with network connection working   

----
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

## Todo
Todo  
```
todo
```

----
< [previous](https://github.com/mahmon/rice-gnu-linux/wiki/08-back-to-archlinux) | 
