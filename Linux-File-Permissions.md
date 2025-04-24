# Making your Users, Groups, and adding Users to Groups:
## Creating Users:
* On your DHCP VM
* Elevate to root: 
* `sudo -i`
* To add users via DHCP: 
* `useradd alice`
* To give your user a password: 
* `passwd alice`

***
![image](https://github.com/user-attachments/assets/aea4f849-633b-4f1d-b12b-7f0e58b601eb)

***

## Making your groups: 
* To make new groups use this command: 
>* Ensure you are still elevated to root
* _groupadd marketing_
* _groupadd management_

***
![image](https://github.com/user-attachments/assets/8bbe6404-1755-40c1-a035-b44a18eca280)

***

## Adding Users to Groups:
* Since bob and fred are both in marketing lets move them into their correct group: 
* `sudo usermod -aG marketing bob`
* `sudo usermod -aG marketing fred`

***
![image](https://github.com/user-attachments/assets/1c4de8bb-d304-4136-b877-e4b563250bf8)

***

* For adding alice to management we will use this command: 
* `sudo usermod -aG management alice`

***
![image](https://github.com/user-attachments/assets/d38e53af-bda2-4d77-bed4-ac786c11931c)

***

# Creating Directories
* First thing is to create the directories: 
* `sudo mkdir /marketing`
* `sudo mkdir /management`

***
![image](https://github.com/user-attachments/assets/949bd2b7-1724-4132-9e97-11ce54455ddb)

***

* Next is to give the groups ownership: 
* `sudo chown :marketing /marketing`
* `sudo chown :management /management`

***
![image](https://github.com/user-attachments/assets/8445c076-033b-4303-ab88-41830bc5ba31)

***

* Last we just want to restrict access: 
* `sudo chmod 770 /marketing`
* `sudo chmod 770 /management`
>* 7 = owner
>* 7 = group
>* 0 = restricted access for others

***
![image](https://github.com/user-attachments/assets/0eafc395-d4b2-47b7-870c-88d1460a201a)

***

# Creating the Files: 
## Marketing
* We are now creating files for the users
* The following commands allow for...
>* Fred (The Group owner) to read and write
>* Bob (A group member) to read
>* Others to have no access
* `sudo touch /marketing/newproducts.txt`
* `sudo chown fred:marketing /marketing/newproducts.txt`
* `sudo chmod 640 /marketing/newproducts.txt`

***
![image](https://github.com/user-attachments/assets/4b3c1ec7-784a-4e28-aa7b-f7f9fe8ed360)

***

## Management
* We are now creating files for the users
* `sudo touch /management/bobreview.txt`
* `sudo chown alice:management /management/bobreview.txt`
* `sudo chmod 640 /management/bobreview.txt`

***
![image](https://github.com/user-attachments/assets/a90a615b-c036-4b0a-ba77-347d0f5a359e)

***

## Checking your files: 
* `ls -ld /marketing`
* `ls -l /marketing`
* `ls -ld /management`
* `ls -l /management`


***
![image](https://github.com/user-attachments/assets/d4e1c05e-c479-4d3f-b826-15c5c469f091)

***
