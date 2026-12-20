# projects
This repo contains projects I have worked on through my course work
The goal of this lab is to build a working windows server active directory environment in a home lab and use it to handle basic helpdesk request that are handled in a real organization
<img width="962" height="751" alt="image" src="https://github.com/user-attachments/assets/5ee88b3c-b114-4e09-a6ee-f5974767626b" />
- add ubuntu sever screeshoot 
These are the VMs i will be using for this lab

- DC1 is running on windows server 2022 and it serves as the Domain Contrller
- PC1 runs on windows 11 enterprise 
- Tickts is an ubuntu server 20.04 for running OSTicket Ticketing System

- he i have the severmanger opend and im about to assign DC1 with a fixed IP address by goint to local server>ethernet>properties>Internet protocol version 4 (TCP/IPV4) 
<img width="1024" height="768" alt="VirtualBox_DC1_19_12_2026_21_52_33" src="https://github.com/user-attachments/assets/8c264a83-f24b-4773-ac03-6e7d369cb105" />
<img width="1024" height="768" alt="VirtualBox_DC1_19_12_2026_22_13_03" src="https://github.com/user-attachments/assets/adc1941e-28b5-4a3b-ae5f-9014fea22d1d" />

Then i enter my IP address changes and ckilck ok
<img width="1024" height="768" alt="VirtualBox_DC1_19_12_2026_22_18_52" src="https://github.com/user-attachments/assets/607f424f-eb64-4139-9557-eb2969f6ebe6" />

- RENAMING THE COMPUTER TO DC1
To rename i go to local server>click next to the computer name> click on change> Type in DC1  and click on ok (This chane will take effect after a reboot)
<img width="1024" height="768" alt="VirtualBox_DC1_19_12_2026_22_37_42" src="https://github.com/user-attachments/assets/40e0d8cf-07c5-48f3-bdb2-458ca07240cd" />
<img width="1024" height="768" alt="VirtualBox_DC1_19_12_2026_22_37_42" src="https://github.com/user-attachments/assets/a31b9558-ea9e-446a-a021-653e4d644c2b" />

- INSTALLING ACTIVE DIRECTORY

  to install ative directory i go to the manage tab> add roles and features>click through next to the server roles and tick active directory domain services (ticking Active domain servises is what turns the computer into a domain controller so this step is very importnt)> click add fretures> install button
<img width="1024" height="768" alt="VirtualBox_DC1_19_12_2026_22_53_12" src="https://github.com/user-attachments/assets/7f7db1d5-3842-4eb8-8c62-6b734bf7f5df" />
<img width="1024" height="768" alt="VirtualBox_DC1_19_12_2026_22_55_57" src="https://github.com/user-attachments/assets/39774f80-052b-49d6-a348-1d204127a64a" />
<img width="1024" height="768" alt="VirtualBox_DC1_19_12_2026_23_06_15" src="https://github.com/user-attachments/assets/6c52b633-b49c-46e1-9a73-9d3463c56416" />
<img width="1024" height="768" alt="VirtualBox_DC1_19_12_2026_23_06_46" src="https://github.com/user-attachments/assets/809bd0dc-0381-4e59-a7ce-8e452b9d7f22" />

- CREATING A DOMAIN
once there is a caution sing near the flag at the top right conner of the server manger window it means the install is done.
<img width="1024" height="768" alt="VirtualBox_DC1_19_12_2026_23_18_39" src="https://github.com/user-attachments/assets/bfdb1168-4387-489c-8d62-876e5e6cef12" />
now i will have to promt the server to a domain contorller by clicking on he caution and choosing promote to  domain contrller then now i can add a forest 

<img width="1024" height="768" alt="VirtualBox_DC1_19_12_2026_23_27_01" src="https://github.com/user-attachments/assets/33758d9b-0f65-4d75-b897-a428026dbe2d" />
I will be nming my forst stephscorp.lab
<img width="1024" height="768" alt="VirtualBox_DC1_19_12_2026_23_32_50" src="https://github.com/user-attachments/assets/161c4897-3fec-4189-8984-4b5044d1ddab" />
after this step i set a password and follow the wizard to install
<img width="1024" height="768" alt="VirtualBox_DC1_19_12_2026_23_47_45" src="https://github.com/user-attachments/assets/815ce972-84cd-43f4-8aee-598d5b971c76" />
after the install is complete the server restarts
<img width="1024" height="768" alt="VirtualBox_DC1_19_12_2026_23_51_49" src="https://github.com/user-attachments/assets/bed21c1f-fc99-4a4a-8d72-78771daf933e" />
Now the sever has been promoted to a domain controller
<img width="1024" height="768" alt="VirtualBox_DC1_19_12_2026_23_55_34" src="https://github.com/user-attachments/assets/fa574bd3-99dc-4c33-b1a4-16ee47ae0afb" />
CONNECT DC1 TO THE INTERNET 
It is nornaml after a promotion for the domain controler to lose connectivit to the internet 
i will reconnect it by looking up some internet names
 i will do this by clicking on tools at the top right> click on DNS> go to properties on DC1 by clicking on DC1 and click on action from the menu bar> then click on forwarders tab from the popup window
 <img width="1024" height="768" alt="VirtualBox_DC1_20_12_2026_01_33_44" src="https://github.com/user-attachments/assets/838e6782-f06e-4683-acdf-c9422483963d" />
<img width="1024" height="768" alt="VirtualBox_DC1_20_12_2026_01_43_31" src="https://github.com/user-attachments/assets/7031c80d-23cd-45c0-bf86-b2b1310a4a86" />
DC1 picked up my ISP DNS servers as forwarders so now i will check connectivity using command promt
By using the Ping command i was able to establish a connection with google.com at a good latency rate and no packets were lost therefore my Domanin contorller has connectivity to the internet
<img width="1024" height="768" alt="VirtualBox_DC1_20_12_2026_01_48_53" src="https://github.com/user-attachments/assets/814abb93-1124-4886-9e7f-7831ee25548e" />

- CREATING  ORGANIZATIONAL UNITS OUs
   OUs are folders used to organize users and groups in Active directory
  to create a new OU i will go to tools> then click on active directory users and computers (ADUC) and right click on stephscorp.lab> go to new from the popup menu> and click on organizational unit
  <img width="1024" height="768" alt="VirtualBox_DC1_20_12_2026_02_00_19" src="https://github.com/user-attachments/assets/098a304c-0031-49cd-beef-a255a82ccf34" />
<img width="1024" height="768" alt="VirtualBox_DC1_20_12_2026_02_01_47" src="https://github.com/user-attachments/assets/6e35704e-c74a-4a55-a488-c9f29c826d45" />
<img width="1024" height="768" alt="VirtualBox_DC1_20_12_2026_02_02_35" src="https://github.com/user-attachments/assets/6a8e9f4a-f3ad-411e-8868-48b787dfa311" />
now i will be creating 5 more OUs under stephscorp. Pharmacy, nursing, Biling, workstations and disabled users.
The step is the same as i did before but i will be right clicking on stephscorp instad of stephscorp.lab
<img width="1024" height="768" alt="VirtualBox_DC1_20_12_2026_02_16_17" src="https://github.com/user-attachments/assets/1821a9c5-073a-4995-be8c-b61d5ff706c0" />
- CREATING GROUPS FOR EACH DEPARTMENT
  I will do this like the pervious two step but i will click on group from the pop up 
<img width="1024" height="768" alt="VirtualBox_DC1_20_12_2026_02_27_55" src="https://github.com/user-attachments/assets/4b45af4a-39e0-4e9a-81b5-2d3adb9c9acb" />
<img width="1024" height="768" alt="VirtualBox_DC1_20_12_2026_02_28_55" src="https://github.com/user-attachments/assets/db2b68a6-abea-4c58-8706-ca6df1257a13" />
the group scope is global because the users are from my domain and i want them to have the ability to be used anywher in the forest
The group type is security so i can give them permissions
- CREATING SHARED FOLDERS FOR EACH GROUP
now i will go to file exploer to create folders for each group in a folder i will name "Shares" in the C Drive
<img width="1024" height="768" alt="VirtualBox_DC1_20_12_2026_02_44_47" src="https://github.com/user-attachments/assets/dc631a0a-2d50-4b9d-97ea-4e67f45ba229" />
<img width="1024" height="768" alt="VirtualBox_DC1_20_12_2026_02_45_55" src="https://github.com/user-attachments/assets/d6d2c987-5c16-4290-a057-7dad29178c4a" />
Now that i have created the folders for each group i will set pemissions to control access of what can be done.
I will do this by right cicking on each folder> go to properties> then click on the  sharing tab> click on advaanced sharing on the next pop up screen
<img width="1024" height="768" alt="VirtualBox_DC1_20_12_2026_03_04_51" src="https://github.com/user-attachments/assets/17582af3-036d-4dd6-a564-9b1a7acec49f" />
<img width="1024" height="768" alt="VirtualBox_DC1_20_12_2026_03_05_10" src="https://github.com/user-attachments/assets/44fd88fd-c4f6-4c17-9d06-ba5e2897185a" />
<img width="1024" height="768" alt="VirtualBox_DC1_20_12_2026_03_06_11" src="https://github.com/user-attachments/assets/acf75402-05ae-4a2b-8097-8c5086d0cbb5" />
<img width="1024" height="768" alt="VirtualBox_DC1_20_12_2026_03_08_04" src="https://github.com/user-attachments/assets/a31cbd6a-a0d5-4806-843a-69a6f7af115b" />
<img width="1024" height="768" alt="VirtualBox_DC1_20_12_2026_03_12_17" src="https://github.com/user-attachments/assets/01d95690-a945-4ec0-bb02-2c1f9b549046" />
i gave administrtos full acces / control while i gave the groups the permission to only read and change
now im about to set securities for the shred folders
this will be the same as my previous step but i will click on he securiy tab 
<img width="1024" height="768" alt="VirtualBox_DC1_20_12_2026_03_24_59" src="https://github.com/user-attachments/assets/e0b893f3-0348-42c3-8938-df56ac49a35b" />
<img width="1024" height="768" alt="VirtualBox_DC1_20_12_2026_03_25_41" src="https://github.com/user-attachments/assets/c8a72d06-7d17-449d-8f41-5865cf7efd0a" />
i disabled inheritance and this will prevent the folders from follwing the permissons of its parent folder "Shares" which is the folder.  
<img width="1024" height="768" alt="VirtualBox_DC1_20_12_2026_03_37_47" src="https://github.com/user-attachments/assets/d6e2e946-c14a-406a-9f84-31fe4c9b97cd" />
<img width="1024" height="768" alt="VirtualBox_DC1_20_12_2026_03_39_03" src="https://github.com/user-attachments/assets/19f4b0e6-72d7-4e0a-9d51-7833cf5299c2" />

I removed all users to to prevent other others from reding files they are not permitted to. doing this gives only billing group and admins access to get in.
This is the principle of leaste privilage. giving users only the informaton they need to do their job and only thier job.  
i will apply this to the rest of the groups

- CREATING USERS
in this step i will be creating users for my departments
I did his by right cicking on an OU and selcting new> user 
<img width="1024" height="768" alt="VirtualBox_DC1_20_12_2026_04_02_57" src="https://github.com/user-attachments/assets/d293d2e6-6a4c-48ce-85ce-8517309758c1" />
now i will create a tempoary password for each user and have them change their password after the first login for security purposes

<img width="1024" height="768" alt="VirtualBox_DC1_20_12_2026_04_09_06" src="https://github.com/user-attachments/assets/4362602d-5bb6-4f77-8727-9cc0c5f32b52" />
After this step a user has been sucesfully created 
 
  













