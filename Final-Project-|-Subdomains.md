# Starting the Lab: 
1. AD Server VM (Parent Domain)
2. AD Server VM (Subdomain)
3. Windows 11 VM

## Prepping the VM's:
* First thing I did was take a snapshot of my VM so I can revert back if I mess up.
* Set all net adapters to NAT
* Make sure that all VMs can ping each other
* Once all VMs can ping we can start setting up the AD

# Parent AD Set-up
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

### Adding Subdomain to DNS record on Parent Domain: 
* Go to Server Manager and under _Tools_ click _DNS_
* Click the down arrow on _**ad01-sophia**_, click the down arrow on _Forward Lookup Zone_, and then right click _sophia.local_
* Click _Create a New A (Host)_ and create a Forward Lookup Zone for your ad02-sophia
* Create a reverse lookup zone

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

***

![image](https://github.com/user-attachments/assets/e9c9684c-1ed3-4ad4-add4-a6ac9530d273)

***

* **Paths** → Click _Next_
* **Review Options** → Click _Next_
* **Prerequisites check** → Click _Install_
* Your computer will restart automatically and you can log in with your newly generated password
* This should be the screen you see when your computer restarts: 

***
![{6B775ABA-B119-47DF-B61F-C32A27AE1E5D}](https://github.com/user-attachments/assets/a8e68f33-012f-47a1-b356-4a2c8fa94a85)

***

# Troubleshooting
### Adding the Subdomain Deployment Configuration:
* When I started adding a subdomain to my network I got this error: 

***
![image](https://github.com/user-attachments/assets/0adac6c9-055d-43b0-acbe-791ba889c1c8)

***
1. The first thing I checked was connectivity to my Parent Domain
* From here I realized that I couldn't ping sophia.local from my subdomain VM
* Once I realized this I went to my IPv4 settings and made it so that my parent domain was under the preferred DNS setting
* After changing this I went back and was able to ping and nslookup sophia.local
* Going back to the deploymet configuration I had the same error as before so I realized this wasn't the fix
2. The next thing I did was go to the parent VM and ensure that all the necessary services there were up and running properly which they were
3. The next thing that I tried was logging in with a slightly different username
* Rather than using the credentials _SOPHIA\administrator_ or _sophia\administrator_ I tried _administrator@sophia.local_ and my administrator password which worked

***
![image](https://github.com/user-attachments/assets/7c520370-4390-4f30-92a3-b9f3312c535c)

***

### Subdomain Install Error
* When I was about to install the subdomain I got this error that wouldn't let me continue: 

***
![image](https://github.com/user-attachments/assets/afa66196-acd4-4f8b-b103-60540b478172)

***
1. I quickly realized that I received this error because rather than downloading a new VM I just cloned mine and it has the same identifying information as the parent domain did. With the knowledge that I have now I realize that I simply could have gone to the VM settings and regenerated the MAC addresss, but rather than doing that I redownloaded a new Windows Server 2025.
2. Before I downloaded another VM I attempted to regenerate it from a file
* I went to C:\\Windows\System32\Sysprep and started the application Sysprep
* This will restart my VM to the factory reset and give it new information
3. Unfortunately that didn't end up working so I created a new VM from scratch
* Once I created a new VM (that has to be the same version of the parent VM) I went through the same steps as before and was able to successfully install the subdomain on the VM. 

# References:
1. [Setting Up New Sub-Domain in AD Forest](https://www.youtube.com/watch?v=vAe_pD5OmzQ) 
2. [Active Directory domain join troubleshooting guidance](https://learn.microsoft.com/en-us/troubleshoot/windows-server/active-directory/active-directory-domain-join-troubleshooting-guidance)