## Objectives
Install GNU/Linux software equivalents of all MacOS apps used and begin process of working on GNU/Linux as daily driver
- Install GNU/Linux software alternatives

## Prerequisites
- Make sure you are continuing from previous section:
- Booted into Ubuntu from rEFInd
- Logged in and connected to the internet
- Have completed the transfer of all your data to a cloud service such as Dropbox

----
## QOL
Before proceeding there are a few quality of life adjustments to make to our set up   

Using the terminal can get annoying if we are several directories deep and have a long address prompt. First thing is to shorten the device name to something concise if it is too long, this is easily done in `Settings > About > Device Name`. The next thing is to trim the address of the current working directory to just show that directory and not all the levels before it. We can do this with vim in our home directory   
```
vim .bashrc
# Add the follwoing line to the end of the file
PROMPT_DIRTRIM=1
```
Setting up a code editor and Git / Github will allow me to continue the process of editing this wiki on the new machine. First install git via the command line and set name and email to use for all commits and repos   
```
sudo apt install git
git config --global user.email "github_email"
git config --global user.name "github_username"
```
The install GitHub command line tools and authenticate via the command line with a personal access token
```
sudo apt install gh
gh auth login
```
Once Git and GitHub are set up any text editor can be used to edit the wiki files. I am using the default text editor in Ubuntu for now but `vim` is also handy to have installed `sudo apt install vim`. The git repo can be managed in the CLI as follows, note that you must be in the repo directory for these commands to work   
```
# Add all changes for a commit
git add -A
# Commit the changes to the repo with a commit message
git commit -m 'message here'
# Push the repo changes to GitHub
git push
```

## Software alternatives
Now begins the process of finding GNU/Linux versions of software and applications that were only supported on your old system. The following table shows the name of each application from MacOS and an equivalent alternative that you can use on GNU/Linux. Beneath the table is more information about the migration process for each application  

|Task |MacOS application |GNU/Linux alternative |
|:--- |:--- |:--- |
|Web browser |Safari |Firefox |
|Email |Mail |iCloud Web App |
|Calendar |iCal |iCloud Web App |
|Word Processing |Pages |LibreOffice Writer |
|Spreadsheets |Numbers |LibreOffice Calc |

### Firefox  
Sign up for a Firefox account using Safari as this will save your password in your MacOS keychain, be sure to set up 2FA and store your recovery key, if you lose your password you lose your data  

Next in the Safari menu bar choose `File > Export > Passwords` and save your passwords as a `Passwords.csv` on your desktop. Quit Safari and install Firefox browser on MacOS, launch it and sign in to your Firefox account  

Firefox does not support importing passwords from file by default, enable that options as follows:  
- Open Firefox and type `about:config` in the address bar
- click on "Accept the risk and continue" to open Advanced preferences
- type `signon.management.page.fileImport.enabled` in the search box
- double-click on the `signon.management.page.fileImport.enabled` parameter to change its value from false to true
- restart Firefox  

Now open `about:logins` by typing that in the address bar or clicking the hamburger menu and clicking `Passwords`. Click the three dots top right of the page and you should now see the option to import from file, follow the on screen prompts. Next import Safari bookmarks into Firefox by clicking `File > Import From Another Browser` and follow the on screen prompts. Once you have imported and synced all passwords, sign out of Firefox and sign back in  

Finally, back on Ubuntu install Firefox from the `Ubuntu Software` app and sign in  

### iCloud Web App 
As I am still using an iPhone and iPad as my mobile devices it makes sense to keep using Apple's mail for email and iCal for calendar. For any desktop OS it these can be accessed via [icloud.com](https://www/icloud.com)  

However, for the sake of convenience it would be nice to be able to launch iCloud as a desktop app for easy access to Mail and iCal. This can be easily achieved with a CLI program called [nativefier](https://github.com/nativefier/nativefier)  

Check the repo for all the documentation or install as follows  
```
# install nodejs and node package manager
# then install nativefier via node package manager
sudo apt install nodejs
sudo apt install npm
sudo npm install -g nativefier
```
Once nativefier is installed a web app can be created from any URL with a single line of code. First make a directory to store any webapps to keep things tidy (assuming your are currently in your home folder), cd into that directory and then run nativefier to create the app  
```
mkdir webApps
cd webApps
nativefier -n iCloud -p linux -a x64 \
--height 1080 --width 1920 \
--disable-dev-tools --single-instance \
https://www.icloud.com
```
The flags `n`,`p` and `a` set values for the app name, the platform and the architecture, height and width set the size for the window on opening, the final value is the URL of the site we are creating the app. Once complete there will be a new directory in webApps called iCloud-linux-x64, cd into this directory and launch the app to test
```
cd iCloud-linux-x64
./iCloud
```
To add this app to the Applications Launcher, cd into `~/.local/share/applications` and create a custom Desktop Entry with vim called `icloud.desktop`   
```
[Desktop Entry]
Type=Application
Name=iCloud
Path=/home/wayner/webApps/iCloud-linux-x64
Exec=/home/wayner/webApps/iCloud-linux-x64/iCloud
Icon=/home/wayner/webApps/iCloud-linux-x64/resources/app/icon.png
```
Once the app is in the launcher you can right click the icon to move it to favourites   

### LibreOffice Writer
Ubuntu comes pre-installed with LibreOffice Writer, a word processing app. The interface more closely resembles Microsoft Word than Apple Pages, however it can open `.pages` files and will maintain the formatting reasonably well. Once opened files need to be saved as `.odt` files  

### LibreOffice Calc
Ubuntu comes pre-installed with LibreOffice Calc, a spreadsheet app. The interface more closely resembles Microsoft Exel than Apple Number, however it can open `.numbers` files and will maintain the formatting reasonably well. Once opened files need to be saved as `.ods` files  

## Other Applications
The table below lists other applications that I use on MacOS that are also supported on GNU/Linux with any notes that you might need for installing or using them   

|Task |Application |
|:--- |:--- |
|Gaming |Steam |
|Social |Discord |
|Image Manipulation |Gimp |
|RPG map maker |Dungeondraft |
|Media Player |VLC |

### Steam  
First download the .deb installer package from [Steam](https://store.steampowered.com/about/) then run it from your home folder with the following command   
```
sudo apt install ./Downloads/steam_latest.deb
```
A dialog window will open asking you to start Steam, this will then open a new terminal, follow all the terminal prompts to complete installation   

Depending on your set up you may need to install a graphics card driver. First update and upgrade the system then check for recommended drivers   
```
sudo apt update && sudo apt upgrade -y
ubuntu-drivers devices
```
If the output list a driver as recommended then you can auto install it with this command below, otherwise you may need to specify the driver for install   
```
sudo ubuntu-drivers autoinstall
```
Finally the following settings need to be adjusted aftert the first launch of steam. Relaunch Steam for these settings to take effect   
- Settings > Interface > Set Library to open with Steam starts
- Settings > Downloads > Steam Library Folders > + Games partition, Make Default
- Settings > Steam Play > Advanced > Enable Steam Play for all other titles (latest Proton version) 

### Discord
Download the .deb installer package from [Discord](https://discord.com/) then run it from your home folder with the following command   
```
sudo apt install ./Downloads/discord-*.deb
```
On launch sign in and that's it  

### Gimp
GNU Image Manipulation Program is a free open source program with much of the same capabilities as Photoshop. It can be easily installed from the Ubuntu Software App. Note that once installed the install button in the app store disappears and is replaced with a bin icon and a permissions button. Depending on your set up and needs you may want to adjust permissions to allow printing of documents and access to removable drives  

### Dungeondraft
I use this app for drawing maps for D&D games. Once purchased from their site, [Dungeondraft](https://dungeondraft.net/), Download the .deb package from your account at [Humble Bundle](https://www.humblebundle.com/) then install it from the command line with the following command   
```
sudo apt install ./Downloads/Dungeondraft-*.deb

```
Open via the Applications menu or right click and add to favourites   

### VLC Media Player
VLC is an open source media player that can play just about anything, inclduing DVDs. It can be easily installed from the Ubuntu Software App  

----
< [previous](https://github.com/mahmon/rice-gnu-linux/wiki/06-ubuntu-setup) | [next](https://github.com/mahmon/rice-gnu-linux/wiki/08-back-to-archlinux) >
