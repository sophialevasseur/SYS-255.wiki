# Starting the Lab: 
1. AD Server VM (Parent Domain)
2. AD Server VM (Subdomain)
3. Windows 11 VM

## Prepping the VM's:
* First thing I did was take a snapshot of my VM so I can revert back if I mess up.
* Set all net adapters to NAT
* Make sure that all VMs can ping each other
* Once all VMs can ping we can start setting up the AD

# AD Set-up
### Naming the Parent AD:
* Right-click on _This PC_
* Click _Advanced System Settings_ 
* In _System Properties_, click _Computer Name_, then _Change_
* I changed my computer to **ad01-sophia**
* It then requires a restart of your computer
* Once rebooted go to Command Prompt and type `whoami`, you should see this: 
***
![image](https://github.com/user-attachments/assets/d04c8f6c-789d-46e5-b16a-8db2437a91d5)
***
### Setting up the Domain:
* In Server Manager, on the Dashboard click _Add Roles and Features_
* **Before you begin** → Click _Next_
* **Installation type** → Click _Next_ (default role-based)
* **Server Selection** → Click _Next_ (ensure your ad01-sophia is selected)
* **Server Roles** → Select _Active Directory Domain Services_ → _Add Features_ → _Next_
***
![image](https://github.com/user-attachments/assets/c3431503-f487-4a78-90ad-63d3db7234ba)
***
* **Features **→ Click _Next _
* **AD/DS** → Click _Next_
* **Confirmation** → _Install_
* Once installed, click the option that says _Promote this server to a domain controller_
***
<img width="460" alt="image" src="https://github.com/user-attachments/assets/ab8d1e98-0809-46ec-9bbc-c05c8f959bbd" />

***

### Configuring the Domain Controller:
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

### DNS Set-up:
* Go to Server Manager and under _Tools_ click _DNS_
* Click the down arrow on _**ad01-sophia**_, click the down arrow on _Forward Lookup Zone_, and then right click _sophia.local_
* Click _Create a New A (Host)_ and create a Forward Lookup Zone for your Windows 11 (Don't make one for Subdomain yet)
* Create a reverse lookup zone

***
![image](https://github.com/user-attachments/assets/f1f14f26-12e2-4d2a-893a-5871bea9a0dc)

***

# Creating the Subdomain
### Naming the subdomain AD: 
Right click on _This PC_
* Click _Advanced System Settings _
* In System Properties, click _Computer Name_ then _Change_
* I changed my computer to **ad02-sophia**
* It then requires a restart of your computer

### Setting up the Subdomain portion:
* ***You will be setting up the first section similar to how you set up the domain portion***
* On Server Manager click on _Add Roles and Features_
* **Before you begin** → Click _Next_
* **Installation type** → Click _Next_ (default role-based)
* **Server Selection** → Click _Next_ (ensure your ad02-sophia is selected)
* **Server Roles** → Select _Active Directory Domain Services_ → _Add Features_ → Click _Next_
* **Features** → Click _Next_ 
* **AD/DS** → Click _Next_
* **Confirmation** → _Install_
* Once installed click the option that says _Promote this server to a domain controller_



* **Deployment Configuration** → Select _Add a new domain to an existing forest_. Below that click _Select_ and type your domain admin credentials in from your parent domain (my admin username didn't directly work so I used **administrator@sophia.local**) your sophia.local admin account should show up in a separate box, click that. Below for your new domain name I typed sophia2. Then click _Next_
* **Domain Controller Options** → Under the password field, create and confirm a new password → Click _Next_
* **DNS Options** → Click _Next_
* **Aditional options** → Your name should pop up like this:




* **Paths** → Click _Next_
* **Review Options** → Click _Next_
* **Prerequisites check** → Click _Install_
* Your computer will restart automatically and you can log in with your newly generated password








