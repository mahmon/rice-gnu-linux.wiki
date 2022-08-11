## Objectives
Install GNU/Linux software equivalents of all MacOS apps used and begin process of working on GNU/Linux as daily driver
- Install GNU/Linux software alternatives

## Prerequisites
- Make sure you are continuing from previous section:
- Booted into Ubuntu from rEFInd
- Logged in and connected to the internet
- Have completed the transfer of all your data to a cloud service such as Dropbox

----
## Code and Git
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





I use [Atom](https://atom.io/) for my code editor as it is platform agnostic and has git integration built in. Follow the instructions here to [install Atom](https://flight-manual.atom.io/getting-started/sections/installing-atom/). Note that Git command line tools are installed by default when you install Atom.  

Once Atom is installed, install the `sync-settings` package with the atom package manager  
```
apm install sync-settings
```
Open preferences with `CTRL + ,`, find the sync-settings package, click on the settings for that package and enter a Personal Access Token and a Gist ID. This will then synchronise your set up, packages and themes so you can back up your set up  

When you open or create a project open the Git tab and enter the user name and email associated with your GitHub account to make commits with the correct credentials.



## Software alternatives
Now begins the process of finding GNU/Linux versions of software and applications that were only supported on your old system. The following table shows the name of each application from MacOS and an equivalent alternative that you can use on GNU/Linux. Beneath the table is more information about the migration process for each application  

|Task |MacOS application |GNU/Linux alternative |
|:--- |:--- |:--- |
|Web browser |Safari |Firefox |
|Email |Mail |Thunderbird |
|Calendar |iCal |Thunderbird |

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

### Thunderbird Mail  
Thunderbird is installed on Ubuntu by default. The first time you launch Thunderbird it will ask you to set up your account, if not open the hamburger menu and click on `Account Settings`. Click `Add Mail Account` under `Account Actions`  

Note that you need your `@me.com` email address and an [app specific password](https://support.apple.com/en-gb/HT204397) to login to your iCloud account. [This article](https://discussions.apple.com/thread/3880703) may help to trouble shoot the settings if you have any problems  

Once set up you may need to tweak various settings such as adding your iCloud email in place of your me.com email. For the layout I prefer vertical view

### Calendar App
ToDo  

----
< [previous](https://github.com/mahmon/rice-gnu-linux/wiki/06-ubuntu-setup) |
