# Disable SSH Root Login
* Performed on DHCP VM
* Edit the SSH config file:
* `sudo nano /etc/ssh/sshd_config`
* Once you are in find the line "**#PermitRootLogin yes"**
* Remove the hashtag and change **yes** to **no**

***
<img width="190" alt="image" src="https://github.com/user-attachments/assets/eb69cf2d-0834-49a2-a0cd-4baf2f49675c" />

***
* Save and exit the file by typing **Ctrl+X**, then **Y**, then hit **Enter**
* Restart SSH file by typing: 
* `sudo systemctl restart sshd`

## Testing SSH on WKS
* Using Powershell or Putty on WKS01 try to ssh into DHCP as a root user
* `ssh root@dhcp01-sophia`
* This command should give an error

***
![image](https://github.com/user-attachments/assets/85b489f7-185e-49c8-88f4-535a4152caaf)

***
## Checking Logs on DHCP
* On your DHCP VM type the following command to check the logs: 
* `sudo journalctl -u sshd --since "10 minutes ago"`

***
![image](https://github.com/user-attachments/assets/2edbfcd0-2e44-4ada-a399-3fa1f681e121)

***

# Root User ID Command
* To get the root user ID type this command: 
* `id root`

***
![image](https://github.com/user-attachments/assets/5f6c6496-18e2-4b03-98fb-7934e4ecd3f4)




