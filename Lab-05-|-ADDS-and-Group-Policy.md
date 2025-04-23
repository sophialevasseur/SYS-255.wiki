# Organizational Unit Structure and Creation
* Right now the goal is to create an organizational unit called SYS255
* Within SYS255 we will have 3 separate child organizational units: Accounts, Computers, & Groups

***

* In your ad01-sophia, navigate to **Server Manager**, click _Tools_, then select _Active Directory Users and Computers_
* Right click on your domain, arrow over from New, select Organizational Unit
* Name your organizational unit SYS255

***

![image](https://github.com/user-attachments/assets/e4ff5843-8c98-4364-bc7a-9ff491e54652)

***

* From here right click on the SYS255 organizational unit and make 3 new organizational units within it called Accounts, Computers, and Groups
* It should look something like this: 

***

![image](https://github.com/user-attachments/assets/181f15e9-4580-4fb3-ab72-4fd931ddadef)

***

## Creating Users and Groups in an Organizational Unit: 
* Right click on _Accounts_ and select _New_
* Create three new users under accounts named Alice, Bob, & Charlie

***
![image](https://github.com/user-attachments/assets/afc4873f-677a-4e69-baae-753d1d7d9e8c)

***

* Drag wks01-sophia from sophia.local computers to SYS255 computers


***
![image](https://github.com/user-attachments/assets/3cc75c75-f903-46ec-9020-17928bd1d77b)


***

* Right click on _Groups_ folder and select _New_
* Add a _Global_ _Security_ group called _custom-desktop_ and then click _Ok_

***
![image](https://github.com/user-attachments/assets/14747f68-80c5-42b8-9199-17a1d6a1ad4a)

***

* Right click on _custom-desktop_, go to the _Members_ tab, and click _Add_
* Add Alice and Bob to the _custom-desktop_ group

***
![image](https://github.com/user-attachments/assets/de8e4794-2ab9-4dbf-8e1f-e6b306916896)

***

# Group Policy 
* In **Server Manager**, click on _Tools_, and select _Group Policy Management_

## Creating a User Policy 
* Under Group Policy Management right click on SYS255 folder and select _Create a GPO in this Domain, and link it here_
* By default, All Authenticated Users have access to apply and read group policy, we will restrict this through the following steps

***
![image](https://github.com/user-attachments/assets/32dc96b9-79b0-428f-af9e-13f942e02c63)

***

1. Add the custom-desktop group created earlier to the Security Filter
>* Right click on sys255-desktop
>* Display links in this location: sophia.local
>* Location: SYS255
>* Security filtering: Add _custom-desktop_

***
![image](https://github.com/user-attachments/assets/e0cb0799-9147-4162-a2f7-9d0b53940a51)

***

2. Remove Authenticated Users from the Security Filter
>* Select _Authenticated Users_
>* Click _Remove_
* When removing authenticated users you will receive the following warning, select _Ok_

***
![image](https://github.com/user-attachments/assets/1fc56671-80cb-48e2-ba49-2f6a40cb3ebe)

***

3. Add Domain Computers
>* Click _Add_
>* Add _Domain Computers_

***
![image](https://github.com/user-attachments/assets/9da4af07-0289-415d-b22d-2c99d3ece5b3)

***

4. Delegation Tab
>* Switch to the _Delegation_ tab
>* Click _Advanced_
>* Uncheck _Apply Group Policy_ and then select _Deny_
>* Click _Ok_ 

***
![image](https://github.com/user-attachments/assets/c383032b-ea73-4642-a805-2ba83ded1cb0)

***
* Right click on SYS255 Organizational Unit, click _Edit_ and ensure that the link is enabled

***
![image](https://github.com/user-attachments/assets/a4ad1f46-c06c-4ad6-be30-152af8bf34c1)

***

## Getting Rid of the Recycling Bin
* Follow this path to get to the Trash Bin folder:
>* SYS255-desktop -> User Configuration -> Administrative Temp -> Desktop
>* Click Desktop
* Scroll down and select _Remove recycling bin from Desktop_

***
![image](https://github.com/user-attachments/assets/c2b0e99c-c4ac-464e-b335-f181e702f876)

***

* Enable the _Remove Recycling Bin from Desktop_ setting
* Click _Apply_, _Ok_, then close the **Group Policy** Editor

***
![image](https://github.com/user-attachments/assets/9ba7d79e-b042-4a05-bac0-899f1102f289)

***

## Creating a Computer Policy
* In Group Policy Management, Under SYS255/Computers create an organizational unit called Disablelastlogin

***
![image](https://github.com/user-attachments/assets/eaa659c8-b9dc-4bbb-98d1-7fc39d5b6d01)

***

* Similar to earlier in this lab, switch the security filter to Domain Computers rather than Authenticated Users
* Navigate your way back to the Group Policy Management Editor 
* * Follow this path to get to the Trash Bin folder:
>* SYS255 -> Computer Configuration -> Policies -> Windows Settings -> Security Settings -> Local Policies -> Security Options
>* Click _Interactive Logon: Don't display last signed-in Properties_
* Make sure the feature is _Enabled_, click _Apply_, then _Ok_ 

***
![image](https://github.com/user-attachments/assets/3a7625a3-729e-4de2-829f-25480b92f406)

***

# References: 
* [ADDS Lab](https://docs.google.com/document/d/1x9crY4B8ykKc1JTd3JYN8G-cKPt9YJsb_GH1wrTxhoo/edit?tab=t.0#heading=h.qg0tbd3bytvz)
***
