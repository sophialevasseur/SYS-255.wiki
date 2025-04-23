# dhcp01 Set-up
## Network Adapter + Prerequisites
* Take a snapshot of your VM while shut off (it will take less time to load while powered off)
* Ensure you change the network adapter settings to your name-LAN

## Configuring dhcp01
* Username: `root`
* Password: `Ch@mpl@1n!22`

***

* Command: `nmtui` 
* Arrow over and select _Edit a connection_, then click _ens192_
* Arrow down and change IPv4 setting from _Automatic_ to _Manual_
>* IPv4 address -> 10.0.5.3/24
>* Gateway -> 10.0.5.2
>* DNS Servers -> 10.0.5.5
>* Search Domains -> sophia.local
>* Automatically connect -> X
* _OK_ -> _Back_ -> _Set a system hostname_
* Hostname: dhcp01-sophia
* _Quit_

***

* `systemctl restart network`
* `ifconfig` (if IP is not there or command doesn't work, try powering off the VM and logging back on)

***


## Adding a new user
* Login: root
* Password: Ch@mpl@1n!22

* `useradd sophia` (Adds the username sophia to the system)
* `passwd sophia` (Gives the username sophia a password)
>* Enter and retype new password
* `usermod -aG wheel sophia` (Adds the username sophia to the group of privilidged users)
* `exit`

* Login: sophia
* Password: New Password
* `sudo -i`
>* Enter password for sophia

***

## DNS Set-up:
* In your ad01, go to Server Manager and under _Tools_ click _DNS_
* Click the down arrow on _**ad01-sophia**_, click the down arrow on _Forward Lookup Zone_, and then right click _sophia.local_
* Click _Create a New A (Host)_ and create a Forward Lookup Zone for your dhcp01-sophia 
* Create a reverse lookup zone by right-clicking on it and create a new A record

***
![image](https://github.com/user-attachments/assets/f1f14f26-12e2-4d2a-893a-5871bea9a0dc)

***
![image](https://github.com/user-attachments/assets/26b6c2af-7432-4d81-b891-4dba5e55e54d)

***

## Networking Test
* If everything went right you should be able to ping systems inside and outside your network:

* `ping google.com`
* `ping ad01-sophia`
* `ping fw01-sophia`

# Remote Access from ad01
***USE AD01-SOPHIA*** (In the instructions it says to use your workstation but it won't work unless you use ad01-sophia)
* Open **Powershell** as an administrator
* `hostname` (Notice your hostname is ad01-sophia)
* `ssh sophia@dhcp01-sophia`
* When the prompt "Are you sure you want to continue connecting?" pops up click _yes_
* Enter the credentials for your dhcp01-sophia account
* `hostname` (Notice how you are now accessing your dhcp01 remotely)

## Getting around and sudo
***Staying in the same **Powershell** tab***

* Show the present working directory:
* `pwd /home/sophia`

***

* Navigate up to the /home directory and list the contents:
* `cd /home`
* `ls` (Lower case L not 1)
* **should output your name**

***

* Navigate up to the parent directory using a relative `cd ..` command. It is relative to where you are in the directory structure:
* `cd..`
* `ls` (Lower case L not 1)
* **should output a list of files/directories**

***

* long listing of files and directories with ls -l:
* `ls -l` (Lower case L not 1)
* **Should output 16 total files and directories**

***

* Use the "tilde" shortcut to go to the home directory ~ : 
* `cd ~` 
* `pwd /home/sophia`
* **Should bring you to the ~ directory** 

***

* Create and navigate to a directory called sys255 in your home directory:
* `mkdir sys255`
* `cd sys255/`
* `pwd /home/sophia/sys255`
* **Should create a sys255 directory**

***

* Try to install the **tree** package as the named non-root user. This should fail because your named account does not have privileges to install software:
* `yum install -y tree`
* **This command should fail**

***

* Elevate privileges using the sudo command. This will only work if you set your named user to be an administrator. The sudo command run this way will execute a single command as a privileged user then drop you back down to normal permissions:
* `sudo yum install tree`
>* Enter password for sophia
* "is this ok?" `y`
* **This should install the tree package**

***

* Show the groups your user has been assigned to. In this case, the wheel group is analogous to the Administrator's group in Windows:
* `groups`
* **Should output **sophia wheel** because at the beginning of this lab we put ourselves into the wheel group**

***

* Become root for an extended time with `sudo -i`. This is necessary if you have a lot to do in a privileged state, be sure to "exit" the root shell when you are done. A second exit will probably close your SSH session. The `whoami` command will show what user you are logged in as:
* `pwd /home/sophia/sys255`
* `sudo -i`
* `whoami`
* Output: **root**
* `pwd /root`
* `exit`
* `whoami`
* Output: **sophia**
* `pwd /home/sophia/sys255`

## History
* To show the last 10 commands:
* `history | head -n 10`

***

* How do you clear .bash_history? 
* _clear_ or _history -c_

***
# References:
* Video Tutorial: [Configuring dhcp VM](https://drive.google.com/file/d/159rkSPeDkNa1tEDCzLfifZNbSoiXVGUq/view?pli=1)
* Lab Instructions: [Lab 03 - Linux](https://docs.google.com/document/d/125Ow1J6dk_h_MnZB4vrpCgLh4LokoBaU-RCKISzvHsY/edit?tab=t.0#heading=h.4t7nt7wg2rro)