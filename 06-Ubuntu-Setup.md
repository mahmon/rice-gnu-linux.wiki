## Objectives   
Clean up and prepare our Ubuntu installation for migrating over to GNU/Linux as our daily driver  
- Clean up the Ubuntu interface
- Set up folder structure
- Transfer user data

## Prerequisites   
- Make sure you are continuing from previous section:
- Booted into Ubuntu from rEFInd
- Logged in and connected to the internet

----

## Clean up desktop      
Open settings in the system menu, turn off natural scrolling in `Mouse & Touchpad` section then close settings. Right click desktop and click `Desktop Icons Settings` to open `Appearance` dialogue  
- Choose `Dark theme`
- Under Desktop Icons turn off `Show Personal folder`
- Expand Configure dock behaviour and uncheck the `Include Unmounted Volumes` and `Include Network Volumes`
- Close settings
- To remove unwanted icons from the dock right click then click `Remove from Favourites`
- Click and drag to rearrange the order of icons
- Note the question mark in blue circle app, this is the Ubuntu help app which is worth reading

## Add missing labels   
Use the `super` key (generally the one with the Windows symbol) to open the `Activities` view and start typing `ubuntu software` press return to launch it. From there, top left to search for `gparted`. Install and run this, it will be useful later if we decide to resize and partitions for adding in other distros  

Close ubuntu software and use super key to launch `gparted`. Notice that the Ubuntu partition has a blank space under label, close gparted  

Open a terminal with the keyboard shortcut `CTRL+ALT+t` and enter the following commands to show labels, update them and reshow them with `e2label` if any are still missing. Be sure to use the correct partition number for your setup  
```
lsblk -o name,label,partlabel
sudo e2label /dev/sda4 Ubuntu
```
The blank space should now be replaced with `Ubuntu`, you can run gparted again to double check. Exit terminal by entering the `exit` command  

## Mount UserData   
Launch `disks` using the super key and typing disks, return  
- Select primary disk
- Highlight UserData partition
- Click play button to mount partition
- Click settings cog and click edit mount options
- Turn off user session defaults
- Check mount at system startup and show in user interface
- Change mount point to `/media/yourusername/UserData`, click ok
- Click settings cog and click Take Ownership
- Enable recursive mode, click ok  

_Repeat this process for the Games partition, changing the mount point to `/media/yourusername/Games`_   

If you now close everything and reboot you should see the UserData volume is mounted and shown in the dock automatically.

## Install Dropbox   
Download the dropbox `.deb` package from [https://www.dropbox.com/install](https://www.dropbox.com/install). Open a terminal and install with the command below (swap Xs for the version number you have downloaded)  

_The command assumes that your current working directory is your home folder. The command `pwd` should output `/home/yourusername` if not then use this command `cd /home/yourusername`. Note that the Dropbox version on the Ubuntu software store is often several versions behind the version you get direct from Dropbox, hence why we install it direct_  
```
sudo apt install ./Downloads/dropbox_XXX.XX.XX_amd64.deb
nautilus --quit
dropbox start -i
```
A browser will open for you to sign in to Dropbox, this process will fail if you are trying to add more devices than your plan allows. Sign in and if necessary use `CTRL+c` to exit the process on the terminal and `exit`  

Click the Dropbox icon in the system menu and select `Preferences`  
- Under general tab check Start Dropbox on system startup
- Under Sync tab move Dropbox location to `/media/yourusername/UserData`

## Move Home folders   
Each of the Home folders - _Documents, Downloads, Music, Pictures, Videos_ - are easily accessed via the Home folder and the side bar in the file manager. Accessing the UserData volume is a little more cumbersome. By using symbolic links we can move each of those folders to our Dropbox folder on UserData to make sure they are backed up to the cloud and accessible from Archlinux later on whilst still being able to access them conveniently from the Home folder and sidebar  

The four commands below will:  
- Delete the original directory
- Make a new version of the directory in your Dropbox folder
- Write a test file to that directory
- Create a symbolic link from the Home directory to the directory just created

Repeat these four commands for Documents, Downloads, Music, Pictures and Videos

_Amazingly the links the in sidebar of the file manager will still work. It is important that there is always at least one file in each directory, hence the test files created here, If you already have these folders in your dropbox account simply miss the second and third commands below_  
```
rm -d /home/yourusername/Documents
mkdir /media/yourusername/UserData/Dropbox/Documents
echo testtext > /media/yourusername/UserData/Dropbox/Documents/testfile
ln -s /media/yourusername/UserData/Dropbox/Documents /home/yourusername/Documents
```

## User data   
Now begins the process of transferring files form your old system to the new one using Dropbox.  

It is simply a case of moving all of your personal files to your Dropbox directory on MacOS, assuming that your are signed into the same account on both MacOS and Ubuntu.  

Note that on MacOS there may be files stored locally, on iCloud or both. Be sure to organise your files into a single location; the Dropbox folder. Obviously inside Dropbox you can organise files into the home folder subfolders we created above, Documents, Pictures etc.  

_WARNING: Do not wipe or cease using MacOS until all files are available in Dropbox AND have uploaded to the Dropbox cloud_  

## Updates   
Note that sometimes there can be an issue with the snap store and updates. To overcome this simply kill the snap store process and refresh with the commands below, then relaunch it from the Utilities menu   
```
sudo killall snap-store
sudo snap refresh snap-store
```

----
< [previous](https://github.com/mahmon/rice-gnu-linux/wiki/05-Install-Ubuntu) | [next](https://github.com/mahmon/rice-gnu-linux/wiki/07-software-equivalents) >
