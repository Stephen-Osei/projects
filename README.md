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
<img width="1024" height="768" alt="VirtualBox_DC1_19_12_2026_23_55_34" src="https://github.com/user-attachments/assets/fa574bd3-99dc-4c33-b1a4-16ee47ae0afb" />

















