# Networking dhcp01
* Ensure you change the network adapter settings to your name LAN

## Configuring dhcp01
* username: root
* Password: Ch@mpl@1n!22

* Command: `nmtui` 
* Click edit a connection --- > ens192

* IPv4 address --- > 10.0.5.3/24
* Gateway --- > 10.0.5.2
* DNS Servers --- > 10.0.5.5
* Search Domains --- > sophia.local
* Automatically connect --- > X

* OK ---> Back --- > Set a system hostname
* hostname: dhcp01-sophia
* quit

* command: `ifconfig `(check if IP address was added)
* _systemctl restart network_
* _ifconfig_ (if IP not there it should be set now)
* _exit_
-----
## Adding a new user
* login: root
* password: Ch@mpl@1n!22

* _useradd sophia_
* _passwd sophia _
* enter and retype new password
* _usermod -aG wheel sophia_
* _exit_

* login: sophia
* password: new password
* _sudo -i_
* enter password for sophia
-----
### Networking Test

* If everything went right you should be able to ping systems inside and outside your network:

* _ping google.com_
* _ping ad01-sophia_
* _ping fw01-sophia_


# Remote Access from ad01
*** USE AD01-SOPHIA***
* Open powershell as an administrator
* _hostname_
* _ssh sophia@dhcp01-sophia_
* "Are you sure you want to continue connecting?" _yes_

# Getting around and sudo
***staying in the same powershell tab***

* Show the present working directory
* _pwd /home/sophia_ 
-----
* Navigate up to the /home directory and list the contents
* _cd /home_ 
* _ls_ (Lower case L not 1)
* **should output name**
-----
* Navigate up to the parent directory using a relative cd .. command. It is relative to where you are in the directory structure.
* _cd.._
* _ls_ (Lower case L not 1)
* **should output a list of files/directories**
-----
* long listing of files and directories with ls -l.
* _ls -l_ (Lower case L not 1)
* **Should output 16 total files and directories**
-----
* Use the "tilde" shortcut to go to the home directory ~
* _cd ~ _
* _pwd /home/sophia_
* **Should bring you to the ~ directory** 
-----
* Create and navigate to a directory called sys255 in your home directory
* _mkdir sys255_
* _cd sys255/ _
* _pwd /home/sophia/sys255_
* **Should create a sys255 directory**
-----
* Try to install the "tree" package as the named non root user.  This should fail because your named account does not have privileges to install software.
* _yum install -y tree_
* **This command should fail**
-----
* Elevate privileges using the sudo command.  This will only work if you set your named user to be an administrator.  The sudo command run this way will execute a single command as a privileged user then drop you back down to normal permissions.
* _sudo yum install tree_
* enter password for sophia
* "is this ok?" _y_
* **This should install the tree package**
-----
* Show the groups your user has been assigned to.  In this case, the wheel group is analogous to the Administrator's group in Windows.
* _groups_
* Should output **sophia wheel** because at the beginning of this lab we put ourselves into the wheel group
-----
* Become root for an extended time with sudo -i.  This is necessary if you have a lot to do in a privileged state, be sure to "exit" the root shell when you are done.  A second exit will probably close your SSH session. The whoami command will show what user you are logged in as.
* _pwd /home/sophia/sys255_
* _sudo -i_
* _whoami_
* output: **root**
* _pwd /root_
* _exit _
* _whoami_
* output: **sophia**
* _pwd /home/sophia/sys255_


# History
* To show the last 10 commands
* _history | head -n 10_
-----
* _ls ~_ (Lower case L not 1)
* Output: **sys255**
* _ls -la ~_
-----
* look at **.bash_history** if it isn't there log out of ssh and back in
* command if logged out: _ssh sophia@dhcp01-sophia_ and password for sophia
* _ls .bash_history_ (Lower case L not 1)
* _cat .bash_history_
-----
* How do you clear .bash_history? 
* _clear_ or _history -c_




