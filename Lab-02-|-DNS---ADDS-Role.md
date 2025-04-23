# Prelab Notes: 
* Any sizable environment needs a Domain Name Server (DNS) so that you don't need to manually associate IP addresses with hostnames.  In Windows environments, you will often find that the DNS Server and a directory lookup service called Active Directory are combined on one platform.  We will configure such a system on a Windows Server 2019 virtual machine that provides Domain Name and Active Directory Services for the 10.0.5.0/24 network

## Pre-requisites: 
1. Lab 01 is completed
* wks01 can ping champlain.edu through fw01
2. Take a snapshot of your active directory before powering it on

# AD01 Setup
## VM Adapter Settings: 
* Change the adapter from WAN to LAN-your name
* Click _Save_
* Ensure you have taken a snapshot of the VM
* Power on your Active Directory

## Host and Network Configuration: 
* Click the Network icon on the bottom-right in the taskbar

***
![image](https://github.com/user-attachments/assets/4d339337-2812-45b1-ae28-f658816e0777)

***
* In the properties tab of your IPv4 set the following: 
>* IP Address: 10.0.5.5
>* Netmask: 255.255.255.0
>* Gateway: 10.0.5.2
>* DNS: 10.0.5.2

* If this option shows up select Yes: 

***
![image](https://github.com/user-attachments/assets/287d5ed9-11cf-46a5-929d-14325f1a3267)

***

* Computer name: ad01-sophia

### Checking the Network Accessibility
* In **Powershell** succesfully enter the following commands before moving on:
> * `whoami`
> * `ping google.com`

***
![image](https://github.com/user-attachments/assets/e04c47e2-5ade-4f26-8f07-f915b5da1f92)

***

## Installing the ADDS Role: 
* Open **Server Manager** and Select _Add Roles and Features_
* **Before you begin** → Click _Next_
* **Installation type** → Click _Next_ (default role-based)
* **Server Selection** → Click _Next_ (ensure your ad01-sophia is selected)
* **Server Roles** → Select _Active Directory Domain Services_ → _Add Features_ → _Next_
***
![image](https://github.com/user-attachments/assets/c3431503-f487-4a78-90ad-63d3db7234ba)
***
* **Features** → Click _Next _
* **AD/DS** → Click _Next_
* **Confirmation** → _Install_
* Once installed, click the option that says _Promote this server to a domain controller_
***
<img width="460" alt="image" src="https://github.com/user-attachments/assets/ab8d1e98-0809-46ec-9bbc-c05c8f959bbd" />

***

## Configuring the Domain Controller:
* **Deployment Configuration** → Select _Add a New Forest_ and next to root domain name type sophia.local
* **Domain Controller Options** → Under the password field, create and confirm a new password → Click _Next_
* **DNS Options** → Click _Next_
* **Aditional options** → Your name should pop up like this:

***
![image](https://github.com/user-attachments/assets/6048c9ba-a7b8-4696-b246-3dbf67289cdb)

***
* **Paths** → Click _Next_
* **Review Options** → Click _Next_
* **Prerequisites check** → Click _Install_
* Your computer will restart automatically and you can log in with your newly generated password

## DNS Set-up:
* Go to Server Manager and under _Tools_ click _DNS_
* Click the down arrow on _**ad01-sophia**_, click the down arrow on _Forward Lookup Zone_, and then right click _sophia.local_
* Click _Create a New A (Host)_ and create a Forward Lookup Zone for your workstation 11 (Don't make one for Subdomain yet)
* Create a reverse lookup zone by right-clicking on it and create a new A record

***
![image](https://github.com/user-attachments/assets/f1f14f26-12e2-4d2a-893a-5871bea9a0dc)

***
![image](https://github.com/user-attachments/assets/26b6c2af-7432-4d81-b891-4dba5e55e54d)

***

## Create Named Domain Users on ad01
* Open up your **Server Manager**, click on _Tools_, and then click _Active Directory Users and Computers_
* Arrow down until you see your domain's folders, then right-click on _Users_ → _New_ → _User_

***
![image](https://github.com/user-attachments/assets/59dfa032-4988-45d4-83e8-673101da09c5)

***

* Fill out your user information as it applies to you

***
![image](https://github.com/user-attachments/assets/a8b7656c-dfff-4aa6-9609-e47bca3875c0)

***
* In your users folder you should now be able to see the user you created, right-click it then select _Add to Group..._
* In the select groups section click _Advanced_ then _Find_, from there you can scroll down and select Domain Admins
* You should see something similar to this:

***
![image](https://github.com/user-attachments/assets/1cb6fb02-dd44-4fb7-afad-4d5fb72674c0)

***
* Once you see that screen, click _OK_ 
* To add a non-priviledged account complete the same process but skip the addition to Domain Admins

## Preparing wks01 to join sophia.local
* In your wks01 VM go to your IPv4 settings and change the preferred DNS to 10.0.5.5 (ad01 address)

***
![image](https://github.com/user-attachments/assets/ea6617a1-8bbb-4d5b-ac26-3c4511253504)

***

## Joining WKS01 to your new domain
### Naming wks01 (If you haven't done so already)
* Right-click on _This PC_
* Click _Advanced System Settings_ 
* In _System Properties_, click _Computer Name_, then _Change_
* I changed my computer to **ad01-sophia**
* It then requires a restart of your computer

***
![image](https://github.com/user-attachments/assets/35187fb6-942b-4470-bd54-326e42766292)

***
![image](https://github.com/user-attachments/assets/a074f10e-3e16-4353-b791-3a9529907a8b)

***

* From here your wks01 should restart and be added to sophia.local

# References
* Video Tutorial: [Lab 02 | DNS + ADDS Role](https://www.youtube.com/watch?v=01eqPCVmAZI)
* Lab Instructions: [SYS-255-Lab02-ADDS](https://docs.google.com/document/d/1p_SAaRlDF_noFukhFArUedUR1bblM1nifSaRPDSG1tY/edit?tab=t.0#heading=h.2ijma45asmp2)