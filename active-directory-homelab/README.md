# Active Directory Home Lab

The goal of this lab is to build a working Windows Server Active Directory environment in a home lab, and then use it to handle the kind of basic helpdesk requests a real organization deals with.

**Status:** In progress

## Contents

1. [Lab setup](#lab-setup)
2. [Give DC1 a static IP address](#1-give-dc1-a-static-ip-address)
3. [Rename the server to DC1](#2-rename-the-server-to-dc1)
4. [Install Active Directory Domain Services](#3-install-active-directory-domain-services)
5. [Promote the server and create the domain](#4-promote-the-server-and-create-the-domain)
6. [Reconnect DC1 to the internet](#5-reconnect-dc1-to-the-internet)
7. [Create organizational units (OUs)](#6-create-organizational-units-ous)
8. [Create a group for each department](#7-create-a-group-for-each-department)
9. [Create shared folders for each group](#8-create-shared-folders-for-each-group)
10. [Create users](#9-create-users)
11. [Still to come](#still-to-come)

## Lab setup

These are the virtual machines (running in VirtualBox) that I use for this lab:

| VM | Operating system | Role |
| --- | --- | --- |
| DC1 | Windows Server 2022 | Domain controller |
| PC1 | Windows 11 Enterprise | Client workstation |
| Tickets | Ubuntu Server 20.04 | Runs the osTicket ticketing system |

<img width="800" alt="VirtualBox Manager showing the lab VMs" src="https://github.com/user-attachments/assets/5ee88b3c-b114-4e09-a6ee-f5974767626b" />

<!-- TODO: add Ubuntu server screenshot -->

## 1. Give DC1 a static IP address

A domain controller needs a fixed IP address so that clients can always find it. With Server Manager open, I go to **Local Server > Ethernet > Properties > Internet Protocol Version 4 (TCP/IPv4)**.

<img width="800" alt="Server Manager Local Server page on DC1" src="https://github.com/user-attachments/assets/8c264a83-f24b-4773-ac03-6e7d369cb105" />
<img width="800" alt="Ethernet adapter properties with IPv4 selected" src="https://github.com/user-attachments/assets/adc1941e-28b5-4a3b-ae5f-9014fea22d1d" />

Then I enter the new IP address settings and click **OK**.

<img width="800" alt="IPv4 properties with a static IP address entered" src="https://github.com/user-attachments/assets/607f424f-eb64-4139-9557-eb2969f6ebe6" />

## 2. Rename the server to DC1

In **Local Server**, I click the current computer name, click **Change**, type `DC1` and click **OK**. The change takes effect after a reboot.

<img width="800" alt="System Properties window for changing the computer name" src="https://github.com/user-attachments/assets/40e0d8cf-07c5-48f3-bdb2-458ca07240cd" />
<img width="800" alt="Computer name changed to DC1" src="https://github.com/user-attachments/assets/a31b9558-ea9e-446a-a021-653e4d644c2b" />

## 3. Install Active Directory Domain Services

In Server Manager, I go to **Manage > Add Roles and Features**, click **Next** until I reach **Server Roles**, and tick **Active Directory Domain Services**. Then I click **Add Features** and **Install**.

Ticking Active Directory Domain Services is the step that lets this server become a domain controller, so it is a very important one.

<img width="800" alt="Add Roles and Features wizard" src="https://github.com/user-attachments/assets/7f7db1d5-3842-4eb8-8c62-6b734bf7f5df" />
<img width="800" alt="Active Directory Domain Services selected in Server Roles" src="https://github.com/user-attachments/assets/39774f80-052b-49d6-a348-1d204127a64a" />
<img width="800" alt="Confirming the features to install" src="https://github.com/user-attachments/assets/6c52b633-b49c-46e1-9a73-9d3463c56416" />
<img width="800" alt="Active Directory Domain Services installing" src="https://github.com/user-attachments/assets/809bd0dc-0381-4e59-a7ce-8e452b9d7f22" />

## 4. Promote the server and create the domain

When a warning sign appears next to the flag in the top right corner of Server Manager, the install is done.

<img width="800" alt="Server Manager notification flag showing a warning" src="https://github.com/user-attachments/assets/bfdb1168-4387-489c-8d62-876e5e6cef12" />

Next I promote the server to a domain controller by clicking the warning and choosing **Promote this server to a domain controller**. From there I can add a new forest.

<img width="800" alt="Deployment configuration with Add a new forest selected" src="https://github.com/user-attachments/assets/33758d9b-0f65-4d75-b897-a428026dbe2d" />

I named my forest `stephscorp.lab`.

<img width="800" alt="Root domain name set to stephscorp.lab" src="https://github.com/user-attachments/assets/161c4897-3fec-4189-8984-4b5044d1ddab" />

After this step I set a password and follow the wizard to install.

<img width="800" alt="Domain controller promotion wizard" src="https://github.com/user-attachments/assets/815ce972-84cd-43f4-8aee-598d5b971c76" />

When the install is complete, the server restarts.

<img width="800" alt="Server restarting after promotion" src="https://github.com/user-attachments/assets/bed21c1f-fc99-4a4a-8d72-78771daf933e" />

The server is now a domain controller.

<img width="800" alt="DC1 signed in as a domain controller for stephscorp.lab" src="https://github.com/user-attachments/assets/fa574bd3-99dc-4c33-b1a4-16ee47ae0afb" />

## 5. Reconnect DC1 to the internet

It is normal for a domain controller to lose internet access after it is promoted, because it now points to itself for DNS. To fix this I check the DNS forwarders, which tell DC1 where to look up internet names.

I go to **Tools > DNS**, select **DC1**, choose **Action > Properties** from the menu bar, and open the **Forwarders** tab.

<img width="800" alt="DNS Manager with DC1 selected" src="https://github.com/user-attachments/assets/838e6782-f06e-4683-acdf-c9422483963d" />
<img width="800" alt="Forwarders tab in DC1 DNS properties" src="https://github.com/user-attachments/assets/7031c80d-23cd-45c0-bf86-b2b1310a4a86" />

DC1 picked up my ISP's DNS servers as forwarders, so I checked connectivity from Command Prompt. Pinging `google.com` succeeded with good latency and no packet loss, so the domain controller has internet access again.

<img width="800" alt="Command Prompt showing a successful ping to google.com" src="https://github.com/user-attachments/assets/814abb93-1124-4886-9e7f-7831ee25548e" />

## 6. Create organizational units (OUs)

OUs are folders used to organize users, groups and computers in Active Directory.

To create an OU, I go to **Tools > Active Directory Users and Computers (ADUC)**, right click **stephscorp.lab**, and choose **New > Organizational Unit**. I created a top level OU called `stephscorp`.

<img width="800" alt="Active Directory Users and Computers" src="https://github.com/user-attachments/assets/098a304c-0031-49cd-beef-a255a82ccf34" />
<img width="800" alt="New Organizational Unit menu option" src="https://github.com/user-attachments/assets/6e35704e-c74a-4a55-a488-c9f29c826d45" />
<img width="800" alt="New Object dialog for the stephscorp OU" src="https://github.com/user-attachments/assets/6a8e9f4a-f3ad-411e-8868-48b787dfa311" />

Then I created five more OUs under `stephscorp`: **Pharmacy**, **Nursing**, **Billing**, **Workstations** and **Disabled Users**. The steps are the same, except that I right click **stephscorp** instead of **stephscorp.lab**.

<img width="800" alt="The five department OUs under stephscorp" src="https://github.com/user-attachments/assets/1821a9c5-073a-4995-be8c-b61d5ff706c0" />

## 7. Create a group for each department

This works like the previous steps, but I choose **New > Group** instead.

<img width="800" alt="New Group menu option in ADUC" src="https://github.com/user-attachments/assets/4b45af4a-39e0-4e9a-81b5-2d3adb9c9acb" />
<img width="800" alt="New Group dialog with Global scope and Security type" src="https://github.com/user-attachments/assets/db2b68a6-abea-4c58-8706-ca6df1257a13" />

- **Group scope: Global.** The members all come from my domain, and a global group can be used anywhere in the forest.
- **Group type: Security.** Security groups can be given permissions, which I need for the shared folders.

## 8. Create shared folders for each group

In File Explorer, I created a folder named `Shares` on the C: drive, with a folder inside it for each group.

<img width="800" alt="Shares folder on the C drive" src="https://github.com/user-attachments/assets/dc631a0a-2d50-4b9d-97ea-4e67f45ba229" />
<img width="800" alt="A folder for each department inside Shares" src="https://github.com/user-attachments/assets/d6d2c987-5c16-4290-a057-7dad29178c4a" />

### Share permissions

Next I set permissions to control what each group can do. I right click each folder, go to **Properties > Sharing**, and click **Advanced Sharing**.

<img width="800" alt="Folder properties Sharing tab" src="https://github.com/user-attachments/assets/17582af3-036d-4dd6-a564-9b1a7acec49f" />
<img width="800" alt="Advanced Sharing dialog" src="https://github.com/user-attachments/assets/44fd88fd-c4f6-4c17-9d06-ba5e2897185a" />
<img width="800" alt="Share permissions dialog" src="https://github.com/user-attachments/assets/acf75402-05ae-4a2b-8097-8c5086d0cbb5" />
<img width="800" alt="Adding the department group to share permissions" src="https://github.com/user-attachments/assets/a31cbd6a-a0d5-4806-843a-69a6f7af115b" />
<img width="800" alt="Share permissions set for administrators and the group" src="https://github.com/user-attachments/assets/01d95690-a945-4ec0-bb02-2c1f9b549046" />

I gave Administrators **Full Control**, and gave each group only **Read** and **Change**.

### Security (NTFS) permissions

Then I set the security permissions on the shared folders. The steps are the same, but I use the **Security** tab.

<img width="800" alt="Folder properties Security tab" src="https://github.com/user-attachments/assets/e0b893f3-0348-42c3-8938-df56ac49a35b" />
<img width="800" alt="Advanced Security Settings for the folder" src="https://github.com/user-attachments/assets/c8a72d06-7d17-449d-8f41-5865cf7efd0a" />

I disabled inheritance, so each folder no longer follows the permissions of its parent folder, `Shares`.

<img width="800" alt="Disabling inheritance on the folder" src="https://github.com/user-attachments/assets/d6e2e946-c14a-406a-9f84-31fe4c9b97cd" />
<img width="800" alt="Permission entries after removing Users" src="https://github.com/user-attachments/assets/19f4b0e6-72d7-4e0a-9d51-7833cf5299c2" />

I removed **Users** so that people can't read files they aren't allowed to see. For the Billing folder, only the Billing group and administrators can get in.

This is the **principle of least privilege**: give users only the access they need to do their job, and nothing more. I applied the same setup to the rest of the groups.

## 9. Create users

Next I created users for each department by right clicking an OU and choosing **New > User**.

<img width="800" alt="New User wizard in ADUC" src="https://github.com/user-attachments/assets/d293d2e6-6a4c-48ce-85ce-8517309758c1" />

I give each user a temporary password and tick the option that makes them change it at first sign in, for security.

<img width="800" alt="Setting a temporary password that must be changed at next logon" src="https://github.com/user-attachments/assets/4362602d-5bb6-4f77-8727-9cc0c5f32b52" />

After this step, the user has been created.

## Still to come

- Join PC1 to the `stephscorp.lab` domain
- Set up osTicket on the Tickets server
- Work through common helpdesk tickets in the lab
