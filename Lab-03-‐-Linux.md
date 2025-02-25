# Networking dhcp01
* Ensure you change the network adapter settings to your name LAN

## Configuring dhcp01
* username: root
* Password: Ch@mpl@1n!22

* _nmtui_ --- > edit a connection --- > ens192

* IPv4 address --- > 10.0.5.3/24
* Gateway --- > 10.0.5.2
* DNS Servers --- > 10.0.5.5
* Search Domains --- > sophia.local
* Automatically connect --- > X

* OK ---> Back --- > Set a system hostname
* hostname: dhcp01-sophia
* quit

* _ifconfig_ (check if IP address was added)
* _systemctl restart network_
* _ifconfig_ (if IP not there it should be set now)
* _exit_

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
* Navigate up to the /home directory and list the contents
* _cd /home_ 
* _ls_ (Lower case L not 1)
* **should output name**
* Navigate up to the parent directory using a relative cd .. command. It is relative to where you are in the directory structure.
* _cd.._
* _ls_ (Lower case L not 1)
* **should output a list of directories**
* 





