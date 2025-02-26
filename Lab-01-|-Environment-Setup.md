# fw01
* **Teachers Note**: This lab is the very first step in building a small enterprise network and will serve as the foundation of future labs.  Some of you may be familiar with VMWare Workstation.  This environment is very similar but allows remote access and leverages the VMWare vsphere product.  In this lab you will:
1. Become familiar with your lab environment
2. Configure your own firewall that separates your student local area network from the other students in the class (SYS255-WAN)
3. Configure a single Windows 10 Workstation to communicate with the Internet
-----
* In your VM settings change your network adapters 
* Network Adapter 1: SYS-255-02-WAN
* Network Adapter 2: SYS-255-02-LAN sophia-levasseur
-----
* Power on your fw01 VM and Open a VM Console
* **Teachers Note**: The default username for pfsense is Champuser
* **Teachers Note**: The default password for pfsense is Ch@mpl@1n!22
![image](https://github.com/user-attachments/assets/10927132-968f-4d76-b6d4-2e7e00879c49)
-----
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
* Username: sophia.levasseur-loc
* Full Name: sophia.levasseur-loc
* Description: New Local Admin Acct
* Create a password
* select **Password never expires** and then **Create**
-----
![image](https://github.com/user-attachments/assets/74cd942e-a17c-47be-8ebd-37990cc90389)
----- 
* 




* **Network and Sharing Center** ---> **Ethernet0** --- > **Properties** --- > Select **Internet Protocol Version (TCP/IPv4)** and click **Properties**
* Select "Use the following IP address" 
* IP Address: **10.0.5.100**
* Subnet Mask: **255.255.255.0**
* Default Gateway: **10.0.5.2**
* Select "Use the following DNS server address"
* Preferred DNS Server: **10.0.5.2**
* Click **Ok** to save work
-----




















