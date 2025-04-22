# Lab Note
**Teachers Note** 
* This lab is the very first step in building a small enterprise network and will serve as the foundation of future labs.  Some of you may be familiar with VMWare Workstation.  This environment is very similar but allows remote access and leverages the VMWare vsphere product.  In this lab you will:

1. Become familiar with your lab environment
2. Configure your own firewall that separates your student local area network from the other students in the class (SYS255-WAN)
3. Configure a single Windows 10 Workstation to communicate with the Internet

# fw01
## VM Settings
* In your VM settings change your network adapters 
* Network Adapter 1: SYS-255-02-WAN
* Network Adapter 2: SYS-255-02-LAN sophia-levasseur

***

* Power on your fw01 VM and Open a VM Console
* **Teachers Note**: The default username for pfsense is Champuser
* **Teachers Note**: The default password for pfsense is Ch@mpl@1n!22
* **The default passwords are linked at the bottom of this page**

***

![image](https://github.com/user-attachments/assets/10927132-968f-4d76-b6d4-2e7e00879c49)

***

## Assign Interfaces
* **Self Note**: Selecting 4 will reset to factory defaults
### Select 1 to reassign Network Interfaces and follow the following steps:
* "Should VLANS be set up now?" --- > No
* WAN Interface Name: EM0
* LAN Interface Name: EM1
* "Would you like to proceed?" --- > Yes
### Select 2 to Set WAN interface IP address
* "Enter the number of the interface you wish to configure" --- > 1 (WAN)
* "Configure IPv4 address WAN interface via DHPC?" --- > No
* "Enter the new WAN IPv4 address" --- > 10.0.17.109 
* **Self Note**: Every person has an individually assigned IP address that should be linked to the top of the lab
* "Enter the new WAN IPv4 subnet bit count" --- > 24
* "For a WAN, enter the new WAN IPv4 upstream gateway address" --- > 10.0.17.2
* "Configure IPv6 address WAN interface via DHPC6" --- > No
* "Press enter for none"
* "Do you want to revert to http as the web configurator protocol?" --- > No
* **You should be back at the main firewall screen**
### Select 2 to set the LAN interface IP address
* "Enter the number of the interface you wish to configure" --- > 2 (LAN)
* "Enter the new LAN IPv4 address" --- > 10.0.5.2
* "Enter the new LAN IPv4 subnet bit count" --- > 24
* "For a LAN, enter the new WAN IPv4 upstream gateway address" --- > None
* "Enter the new LAN IPv6 address " --- > No
* "Do you want to enable the DHCP server on LAN?" --- > No
* "Do you want to revert to http as the web configurator protocol?" --- > No
-----
* Firewall should look like this: 
![image](https://github.com/user-attachments/assets/474ffd06-8055-41dc-a8a8-c4999c007295)
-----
# wks01
* In your VM settings change your network adapter
* Network Adapter 1: **SYS-255-02-LAN sophia-levasseur**
* Open up and sign into your workstation
-----
## Computer Hostname
* Open File Explorer
* Right-click on **This PC**
* Click **Properties**
* Click on **Change Settings**
* Click **Change** next to **To rename this computer…**
* Rename: **wks01-sophia**
-----
## Admin Privileges 
* In the Windows search type **lusrmgr.msc**
* Right-click on **Users** and select **New User**
* Username: **sophia.levasseur-loc**
* Full Name: **sophia.levasseur-loc**
* Description: **New Local Admin Acct**
* Create a password
* select **Password never expires** and then **Create**
-----
![image](https://github.com/user-attachments/assets/74cd942e-a17c-47be-8ebd-37990cc90389)
----- 
* Add your user to the local administrator's group.
* Under Users click on the user you just added
* Enter the following information: 
-----
![{3ED655F0-7F32-4A12-A4B5-528E72BA7310}](https://github.com/user-attachments/assets/1c1bb5fa-1469-450e-8be1-298abb57eb83)
-----
* Click Ok and Ok 
* Logout and log back in again
-----
## Network Configuration
* **Network and Sharing Center** ---> **Ethernet0** --- > **Properties** --- > Select **Internet Protocol Version (TCP/IPv4)** and click **Properties**
* Select "Use the following IP address" 
* IP Address: **10.0.5.100**
* Subnet Mask: **255.255.255.0**
* Default Gateway: **10.0.5.2**
* Select "Use the following DNS server address"
* Preferred DNS Server: **10.0.5.2**
* Click **Ok** to save work
-----
## fw01 gui configuration
* On your wks open up Chrome
* Type in the IP address of your firewall --- > **10.0.5.2**
* Click **Advanced** and then **Proceed to 10.0.5.2**
* This will bring you to the pfsense website
* pfsense username: **admin**
* pfsense password: **pfsense**
* Click next until you see the following screen: 
-----
![{DCBE616B-EE94-4412-8A21-9567D37847A6}](https://github.com/user-attachments/assets/0ef48a6c-cd51-4b6a-a2d7-4f3826b4f9d1)
-----
* Hostname: fw01-sophia
* Domain: sophia.local
* Ensure **Override DNS** is checked
* Click **Next**
* No changes to the Time Server Information, click **Next**
* At the bottom of the Configure WAN interface page uncheck **Block private networks from entering via WAN** and click **Next**
* if LAN interface page looks like this then you are all good and click **Next **
-----
![{342E9493-5C0A-49C5-AA76-BEF6112619AA}](https://github.com/user-attachments/assets/971cebec-9f82-4121-a16e-86c5570ce2a2)
-----
* Set and confirm admin password then click **Next**
* Click **Reload**
* Once page is loaded click **Finish**, **Accept**, then **Close**
-----
* To test if everything was configured correctly you should be able to open up Champlains website or Google
-----
# References: 
* Video Tutorial: [Lab 01 | Environment Setup](https://www.youtube.com/watch?v=chi8JYeoYWk)
* Default Passwords: [Default VM Passwords](https://docs.google.com/document/d/1h97gchVRnHQyo4mL3GtkHYTuKJqeFtwbqCwcLnZ1Reo/edit?tab=t.0#heading=h.m87nwp9nkyur)
* Lab Instructions: [SYS255-Lab01](https://docs.google.com/document/d/1-XcJ2gEjgBkTEluPB4NYKCjHchag2m1UZANIAqLSLMU/edit?tab=t.0#heading=h.23gysb7e448l)