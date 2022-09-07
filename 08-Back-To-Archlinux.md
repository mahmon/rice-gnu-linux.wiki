## Objectives
Make Archlinux useable beyond the command line and lay the foundation for 'ricing'   
- Enable video and audio
- Install a window manager
- Launch window manager on boot up

## Prerequisites
- Completed all previous sections
- boot into Arch and check your network connection is still working

----
## Update Arch
If it has been sometime since you launched Archlinux there will likely be many updates as Archlinux is a rolling release. Update before moving on. If you have any problems updating you may need to clean your package cache and refresh your keys. Once done try updating again
```
doas pacman-key --refresh-keys
doas pacman -Sc
doas pacman -Syu
```

## Enable Video
First identify your graphics card and add appropriate drivers with the following command
```
lshw -C video  
```

----
< [previous](https://github.com/mahmon/rice-gnu-linux/wiki/07-software-equivalents) | [next](https://github.com/mahmon/rice-gnu-linux/wiki/09-rice-arch) >
