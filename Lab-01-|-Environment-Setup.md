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
![image](https://github.com/user-attachments/assets/10927132-968f-4d76-b6d4-2e7e00879c49)
* **Teachers Note**: The default username for pfsense is Champuser
* **Teachers Note**: The default password for pfsense is Ch@mpl@1n!22
-----
## Assign Interfaces
* **Self Note**: Selecting 4 will reset to factory defaults
### Select 1 to reassign Network Interfaces and follow the following steps:
* "Should VLANS be set up now?" --- > No
* WAN Interface Name: EM0
* LAN Interface Name: EM1
* "Would you like to proceed?" --- > Yes
## Set interface IP address
*










* ## In settings ensure that adapter 1 is connected to WAN and that adapter 2 is connected to LAN-sophia
* ## Power on fw01

# Assigning interfaces to fw01:
*## WAN should be associated with the first interface and the LAN should be associated with the second interface
*## To double check & match network interface addresses, first find out the MAC addresses of the FW01’s network interfaces

*## Select 1 to reassign Network Interfaces and follow the following steps:
-###  For due diligence, double check the MAC addresses to match what vSphere displays above. In this example, we cabled the WAN network adapter on 00:50:56:B3:65:C0 in vSphere, which matches em0 in PfSense. This is good as it means we cabled it correctly and PfSense sees the Network Adapter we want to use for WAN connectivity. The similar principle of matching MAC addresses applies to the LAN network adapter and its MAC address displaying in PfSense for em1. If these MAC addresses do not match, then effectively you have miscabled the VM, and thus no network connectivity until that is resolved.
-###  Do not configure VLANs now
-###  The WAN interface name should be changed to em0
-###  The LAN interface name should be changed to em1
-###  If prompted for an optional interface, just select <ENTER>


# Set Interface IP Addresses: 
*##  The first interface em0 will be assigned to an WAN address that is documented in the course Network Assignments in Canvas. This interface represents the outside of your network.  Make sure to use your assigned IP address instead of the instructor IP address shown in the following screenshots.
*## Select 2 to Set interface IP Address
-###  Select 1 again to pick the WAN interface
-###  Do not use DHCP for the WAN IPv4 address
-###  You are using a 24 bit subnet mask
-###  For the WAN, your upstream gateway is 10.0.17.2
-###  Use the gateway as your IPv4 name server as well
-###  We will not be using IPv6, respond no when asked about DHCP.
-###  Press <ENTER> to bypass IPv6 configuration
-###  When asked about HTTP for the GUI, respond no (we want to use secure https)

*##  Select 2 again to configure the other Interface's IP Address
-###  Select 2 to pick the LAN interface
-###  We are not using DHCP
-###  Your LAN IP Address is 10.0.5.2.  This is the same for every student.
-###  You are using a 24 bit subnet mask
-###  You do not have an upstream LAN gateway (you are the gateway for the LAN).  Press <ENTER>
-###  No DHCP
-###  Press <ENTER> to bypass IPv6 configuration
-###  Do not enable a LAN DHCP Server
-###  Do not revert to HTTP

wks01
* Adjust VMware network configuration so that it is your name
- Your hostname/computer name should be set to wks01-yourfirstname.
- Open File Explorer
- Right-click on “This PC”
- Click “Properties”
- Click on “Change Settings”
- Click “Change” next to “To rename this computer…”
- Then type: wks01-yourfirstname
- Check “firstname” to your real first name.
*****create an admin account******
* access internet protocol version 4: and enter your ip address, subnet, and default, and preferred dns server

* enter default gateway into search engine
* your usernname is admin and password is pfsense

* System Wizard: General Information
- Hostname: fw1-yourfirstname
- Domain: yourfirstname.local
- Primary DNS: 8.8.8.8
- Secondary DNS: 1.1.1.1
* System Wizard:  Configure WAN Interface
- RFC1918 Networks:  Uncheck "Block private networks from entering via WAN"
* System / User Manager:  Set Root Password
- Up to you. If you set it, then you need to remember it!


