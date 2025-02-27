# SSH from AD01 -> DHCP01
## Disable IE Enhanced Security Configuration
* **Teacher Notes**: Use either PuTTY (which you download + install) or Powershell SSH from AD01 to access your Rocky Linux server from now on! This allows you to copy/paste from your Windows system (you can login into Canvas from here).  You can open up multiple windows should you wish.
* **Teacher Notes**: Powershell SSH is somewhat newer, and you may experience occasional keyboard issues.  If this is the case, move to PuTTY.  In order to pull down PuTTY from the internet, you will want to disable IE Enhanced Security Configuration on Server Manager as shown below: 

![{FE1B1E6A-5AAB-4BBC-AFAE-AE606A308E36}](https://github.com/user-attachments/assets/c5a68862-7777-4e3b-8ed3-4842ad62a4b2)
* **Teacher Notes**: While it may seem otherwise, your Windows Server does indeed have a web browser. There are a number of ways to run the Program File iexplorer.exe.
-----
* On your ad01-sophia: 
* Open command prompt as an admin
* Command: **ssh sophia@dhcp01-sophia**
* Go to this website to download Rocky Linux 8 https://docs.rockylinux.org/guides/8_6_installation/
* To download the ISO directly from the command line, use the **wget** command
* Command: **wget https://download.rockylinux.org/pub/rocky/8.9/isos/x86_64/Rocky-8.9-x86_64-minimal.iso**


* control pannel --- > programs and features --- > "Turn windows features on or off" 

