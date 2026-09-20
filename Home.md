# Cloud-Based Active Directory Setup and User Management

## 🎯 Objective
The objective of this project is to set up and manage a cloud-based Active Directory environment. This project demonstrates how to provision virtual machines in the cloud, install and configure Active Directory Domain Services (AD DS), and create a functioning domain from scratch.

## 🛠️ Technologies & Tools
* **Cloud Platform:** Microsoft Azure 
* **Infrastructure:** 2x Windows Server Virtual Machines
* **Core Services:** Active Directory Domain Services (AD DS), DNS
* **Administration:** Remote Desktop Protocol (RDP), PowerShell

## 🏗️ Architecture
*(Tip: Add a screenshot of your Azure resource group or a simple draw.io network diagram showing your Domain Controller and Client VM).*

## 📝 Implementation Phases
1. **Cloud Provisioning:** Deployed and configured Windows Server VMs within an Azure Virtual Network.
2. **Server Configuration:** Configured static IP addressing and network security groups.
3. **Domain Creation:** Installed AD DS and DNS roles, and promoted the primary server to a Domain Controller.
4. **Domain Join:** Successfully joined the secondary client VM to the newly established forest.
5. **User Management:** Configured Organizational Units (OUs), security groups, and test user accounts.

## 💡 Challenges & Troubleshooting
  1. We will be going to azure.microsoft.com/free to create a free account for this project.
  2. Select Create Azure account and fill in all required information.
  3. You will also need to enter CC information. 
      - You will not be charged unless you manually upgrade the plan.

 4. Once you have created your account you should now see the Azure Dashboard.

5. You will also be looking up resource groups in the search bar.

<img width="1152" height="1152" alt="image" src="https://github.com/user-attachments/assets/941110a1-9908-4cb9-b282-e8110b12cf48" />



6. Select Create
    - Subscription: Free Trial
    - Resource Group Name: AD-Lab
    - Region: Your nearest region (US-West 2)

<img width="1152" height="1158" alt="resource group" src="https://github.com/user-attachments/assets/43e3c00d-b3db-4ef7-89bf-cbd00e3c9a1c" />


7. Click review + create


8. Create a Virtual Network
     - Search for Virtual Network
     - Select Create
     - Configure the Vnet as follows
            - Resource Group: AD-Lab
            - Name: AD-VNet
            - Region: Same as your resource group from before
     * Leave Address space and subnet as deault
     - Select Review + Create

<img width="1152" height="1152" alt="cirutal network" src="https://github.com/user-attachments/assets/8e1ffa62-3ce5-4ba4-9504-c8f174282e62" />


9. Create Two Windows Server Virtual Machines
        - The first one that we create will be our Domain Controller which is where we will hose our Active Directory Domain services, DNS and as servers.

          - Search for Virtual Machines and select create
          - Configure the first VM as follows
                  - Resource Group: AD-Lab
                  - VM Name: DC-01
                  -Region: Same as your previous steps (US-West2)
                  - OS: Windows Server 2022 Datacenter x64 Gen2
                  - Size: DC1s_v3 (Minimum 4gb of ram)
          - Username and Password configuration is up to you
<img width="893" height="920" alt="image" src="https://github.com/user-attachments/assets/187d0b68-9735-49b8-bdfe-cab176634449" />

          - Allow Selected Ports (3389)
          - Go to the networking tab
                 - Virtual Network: AD-Vnet
                 - Subnet: Default
                 - Public IP: Default
<img width="1253" height="926" alt="image" src="https://github.com/user-attachments/assets/107cd8c8-dd10-4894-b9ee-18c83d9d5712" />

10. Creating a domain joing VM which will be used to test that our Group Policies and user account mangement is working.

THE CLIENT MACHINE MUST BE ON THE SAME VIRTUAL NETWORK

        - Search for Virtual Machine
        - Create
             - OS: Windows 11 ( You can choose Windows 10 or Windows server 22 as well)
             - Size: F1ads_v7 (Minimum 4gb)
             - VM Name: Client-01
             - Region: Same as the previous machine (US-West2)

<img width="1050" height="829" alt="image" src="https://github.com/user-attachments/assets/560e9992-aad6-4830-9214-615bf94ab6e7" />

             - Virtual Network: AD-VNet
             - Subnet: Default
             - Inbound ports: 3389
<img width="1104" height="937" alt="image" src="https://github.com/user-attachments/assets/c109528e-ea96-4b3f-9308-c30c4ecd4fb7" />


11. Configure the Domain Controller
            - Log in to VM1 (DC-01) via RDP
                    - Search Virtual machines
                    - Select DC-01 ---> Connect

<img width="2282" height="1254" alt="image" src="https://github.com/user-attachments/assets/31e6ec4a-fee6-4268-84a5-6164e00c4d40" />

                        - Download the RDP and open it

<img width="1388" height="1152" alt="image" src="https://github.com/user-attachments/assets/49b61b51-4618-4271-9335-937ed0987abc" />

***IF YOU ARE NOT ABLE TO OPEN THE RDP FILE DUE TO SMART APP PLEASE FOLLOW THESE INSTRUCTIONS
   - RIGHT CLICK ON THE RDP FILES AND SELECT PROPERTIES
   - AT THE BOTTOM OF THE GENERAL TAB SELECT UNBLOCK
<img width="626" height="758" alt="image" src="https://github.com/user-attachments/assets/2bac8cf5-0c71-4645-a33c-824ff49dbfdb" />  ***

                    - Once  you are able to open the RDP file you will sign in using the user name and password that you decided when creating the VM

<img width="688" height="612" alt="image" src="https://github.com/user-attachments/assets/975c65f6-b2f9-4602-b105-9f452689f653" />

                  - Select yes when prompted
                  - A new window will pop up if you were successful in logging in
<img width="1073" height="1150" alt="image" src="https://github.com/user-attachments/assets/13df3913-4a28-4789-81d6-9e45523436fe" />

12. Configure the Domain controller continued..

             - Server Manager should open up automatically if it does not, you will search using the windows key

<img width="983" height="1073" alt="image" src="https://github.com/user-attachments/assets/cda078a0-3545-40dc-8b3c-d1a2bcb7dc13" />

             - Once opened select add roles and features
<img width="1152" height="1152" alt="image" src="https://github.com/user-attachments/assets/b69af35c-4958-4083-8272-88eab8d6bb48" />

            * **Installation Type:** Select **Role-based or feature-based installation** → Next.


* **Server Selection:** Select **DC01** → Next.


* **Server Roles:** Check **Active Directory Domain Services** → a pop-up will ask to add features → click **Add Features** → Next.
**Features:** Leave default → Next.

<img width="1028" height="724" alt="image" src="https://github.com/user-attachments/assets/9a276093-2526-4d58-8f2c-3c424efa8848" />



* **AD DS:** Read description → Next.


* **Confirmation:** Check “Restart the destination server automatically if required” → click **Install**.

<img width="1110" height="1151" alt="image" src="https://github.com/user-attachments/assets/cdff0978-cef2-4ca1-abee-7f1828a27221" />




Note: The installation might take a few minutes.

<img width="1123" height="980" alt="image" src="https://github.com/user-attachments/assets/f93996b7-9e29-4c7f-9425-e25a24403bfc" />

* **Click on the notification flag and select promote this erver to a domain controller
<img width="1152" height="1181" alt="image" src="https://github.com/user-attachments/assets/85b36e85-a67a-4af1-a5f4-fcfb375cca85" />

* **Deployment Configuration:**

* Choose **Add a new forest** → **Root domain name:** `corp.local` → Next.




* **Domain Controller Options:**

* Forest and Domain Functional Levels: **Default (Windows Server 2022)**.


* Check **DNS Server** → Next.


* Set **DSRM password** (Directory Services Restore Mode). Remember this password; it's used for recovery → Next.




* **Additional Options:** Leave default → Next.


* **Paths:** Leave default (C:\Windows\NTDS, etc.) → Next.


* **Review Options:** Confirm → Next.


* Click **Install** → The server will automatically reboot after promotion.


* After reboot, DC01 is now the Domain Controller for the new forest `corp.local`.



**Note:** During the domain setup, a domain administrator account named "adminuser" is created. This account has Domain Admin privileges and is used throughout the lab for administrative tasks.

* You will have to open the RDP file again and login. Once you are logged in select tools ---> Active Directory Users and computers.
      - You should see the following corp.local
           
<img width="1159" height="1046" alt="image" src="https://github.com/user-attachments/assets/ad518476-6c91-4e41-8f2d-6204d58529f3" />
 
      - Select tools from the top bar again and select DNS to make sure that your zones were created as needed.

<img width="1133" height="832" alt="image" src="https://github.com/user-attachments/assets/7207b58f-72f4-4e82-8c6d-83e19e263c8c" />


**Step 3: Join Client VM to the Domain**

1. Log in to VM2 (Client machine).


* Do the same with VM1 and download the RDP.


* Open RDP to **CLIENT01** using the credentials set during VM creation.


* Ensure CLIENT01’s **DNS Server** is set to DC01’s private IP:







* Open **Settings** → **Network & Internet** → **Ethernet** → **Change adapter options** → **Right-click your adapter** → **Properties** → **IPv4** → **Properties** → **Preferred DNS**

<img width="1714" height="1267" alt="image" src="https://github.com/user-attachments/assets/b3f71311-9794-4993-8502-d069c1b1e9c1" />


2. Open **System Properties**:


* Right-click **This PC** → **Properties** → **Advanced system settings** → **Computer Name tab** → **Change...**

<img width="1152" height="1152" alt="image" src="https://github.com/user-attachments/assets/023017ea-0378-4a0c-b1a8-4a4c07cdd76c" />



* Select **Domain**

* Enter the domain: `corp.local`

<img width="889" height="801" alt="image" src="https://github.com/user-attachments/assets/6bdeb4e7-8e40-4236-a38a-a998e8f292f2" />


* Click **OK**.




* Enter **Domain Admin credentials** (adminuser) from DC01.



* A pop-up will ask for credentials → type the **Domain Admin username and password** from VM1 (DC01)

<img width="939" height="829" alt="image" src="https://github.com/user-attachments/assets/00eb7ce8-a42a-4829-b9a1-9db778d35c5f" />

* If succesful you will have the following pop up

<img width="930" height="822" alt="image" src="https://github.com/user-attachments/assets/7ef11730-5ec4-4684-b374-4c177ed82ce3" />

*Restart Client-01

*Once the client machine has been restarted you login using the domain credentials.
                  -Username: corp\azureuser
                  -Password: (The same one from DC-01 Creation)

<img width="672" height="829" alt="image" src="https://github.com/user-attachments/assets/2b6731eb-4ecf-47ec-8442-d565c5a9ea94" />

*Open up CMD to verify the account and domain join
       - Type: Whoami
       - Output: corp\adminuser

<img width="1536" height="649" alt="image" src="https://github.com/user-attachments/assets/d43c13f1-cf75-459b-9c5a-c41cefcb184c" />



**Step 4: Create Users and Organizational Units (OUs)**

1. On VM1 ( DC01), open **Active Directory Users and Computers**.


* **Server Manager** → **Tools** → **Active Directory Users and Computers (ADUC)**.




2. Right-click your domain → New → **Organizational Unit**

<img width="1055" height="962" alt="image" src="https://github.com/user-attachments/assets/aa49db60-e26b-49f6-926f-cf20ea52b5a8" />


* **Example:** `TestUsers`

<img width="1128" height="1317" alt="image" src="https://github.com/user-attachments/assets/1595dd52-9609-46e7-8742-edb4af55e3c9" />




3. Right-click **Avengers OU** → **New** → **User**.

<img width="993" height="933" alt="image" src="https://github.com/user-attachments/assets/1e2fd7f8-ab15-4de8-b093-abca47053296" />


Inside the OU, create users:


* Peter


* First name: Peter→ Last name: Parker → User logon name: Peter→ Next


* Set password → uncheck require password change at next login → Next → Finish

<img width="772" height="711" alt="image" src="https://github.com/user-attachments/assets/9a734782-fe7b-47d6-a5e8-070a3554ba69" />


* Repeat for **Bruce Banner** and **Tony Stark**.




* Bruce Banner


* Tony Stark


<img width="962" height="778" alt="image" src="https://github.com/user-attachments/assets/14afa53d-6865-4ddb-885e-53fe5ed6c0f4" />




Ensure all users are **added to the Domain Users group** (default).
   - Do this by right clicking on the user and selecting properties ---> Member of tabs

<img width="994" height="1060" alt="image" src="https://github.com/user-attachments/assets/3dc74ee5-ce17-4b21-b0a3-8c497979af84" />

Once confirmed that they are in the correct domain we will be adding them to the "Remote Desktop Users Group" in the same tab

<img width="1145" height="1142" alt="image" src="https://github.com/user-attachments/assets/830f59e6-ed84-4c5c-aa41-b8efd5474d80" />

2. On **CLIENT01** (the machine you’re RDPing *into*):


* Log in using an **Administrator** account (azureuser)


* **Example:** `corp\azureuser`

<img width="684" height="832" alt="image" src="https://github.com/user-attachments/assets/d26af17f-3d57-4bf7-b2fc-73bb98d4fd10" />




* Open **System Properties**

* **Press Win + R**

* **Type:** `sysdm.cpl`

* Press Enter

<img width="958" height="884" alt="image" src="https://github.com/user-attachments/assets/253493f5-e656-401b-8396-54ef545b875d" />




* Go to the **Remote** tab


* Click **Select Users...**

* Click **Add**

* Enter: `corp\peter`

* Click **Check Names** → OK → OK

<img width="953" height="858" alt="image" src="https://github.com/user-attachments/assets/b1816974-a5b8-4bea-ab0a-a947070a023c" />







This adds Peter to the **Remote Desktop Users** local group.

<img width="901" height="818" alt="image" src="https://github.com/user-attachments/assets/8fc79f27-ed0d-4208-af88-9a432e17fbfc" />


We will now login to the client vm using corp\peter when prompted.

<img width="676" height="865" alt="image" src="https://github.com/user-attachments/assets/fab409e9-f43b-46cf-a7ec-03fb22fe259b" />


Once you have logged in we will opening cmd and using the whoami command to confirm the user and domain

<img width="1742" height="929" alt="image" src="https://github.com/user-attachments/assets/c87d5346-a6e0-429b-91d2-92f3f124ba07" />

We will also be ocnfirming thast we are on the same network as the DC-01 by opening up file explorere and typing \\DC-01
               * Note: You may have a blank window if there is nothing to be shared.
**
<img width="1678" height="932" alt="image" src="https://github.com/user-attachments/assets/b482dd87-ef90-4133-abaf-2a100c3a28cc" />


Another way to confirm that both machines are network connectes is by pinging the DC-01 Private IP address.

<img width="1728" height="920" alt="image" src="https://github.com/user-attachments/assets/aba6de4f-828d-4ff1-b495-3dc2645f5da9" />


We will now be reviewing security logs via the DC-01 machine.
           - Connectg to DC-01 and search for event viewer --> Select Windows logs on the left side ---> select security on the left side

This event viewer contains a log of authentication events, account managemet and policy changes.

If we are looking for a specific event such as a successful login or failed login we can filter the event view by their event ID. You can find a list of event id online. 

    -EVENT ID LIST: https://www.ultimatewindowssecurity.com/securitylog/encyclopedia/default.aspx

   ** NOTE: NOT ALL EVENT ID will be on the website provided since some event id are application dependent

<img width="1529" height="1152" alt="image" src="https://github.com/user-attachments/assets/0743e5b8-98b0-4b86-a05c-c728a57286a5" />

To filer the current log you will select "Filter Current log" on the right side and enter the event ID that you are looking for.

<img width="1000" height="596" alt="image" src="https://github.com/user-attachments/assets/de04f2a7-5d3e-4136-b61b-4e5dde7d3aa6" />

---

*   **Authentication Events**

| Event ID | Description | SOC Relevance |
| :--- | :--- | :--- |
| 4624 | Successful logon | Confirms valid user authentication |
| 4625 | Failed logon | Detects brute-force or password guessing |
| 4648 | Logon using explicit credentials | Indicates lateral movement attempts |

<br>

*   **Account Management Events**

| Event ID | Description | SOC Relevance |
| :--- | :--- | :--- |
| 4720 | User account created | Tracks user provisioning |
| 4722 | User account enabled | Detects reactivated accounts |
| 4723 / 4724 | Password change/reset | Monitors credential changes |
| 4725 | User account disabled | Tracks access revocation |
| 4726 | User account deleted | Identifies account removal |

<br>

*   **Domain & Group Changes**

| Event ID | Description | SOC Relevance |
| :--- | :--- | :--- |
| 4732 | User added to a security group | Privilege escalation monitoring |
| 4733 | User removed from a security group | Access change tracking |
| 4735 | Security group modified | Detects group tampering |

<br>

**Important Note: Event ID Variations**

Some Windows Security Event IDs may vary depending on:

* Windows Server version (e.g., 2016, 2019, 2022)
* Client OS version (Windows 10 vs Windows 11)
* Domain Functional Level


* Audit Policy configuration (Advanced Audit Policy settings)
* Whether the event occurred on the **Domain Controller** or the **client machine**

For example:

* Authentication events (e.g., **4624 / 4625**) may appear on both the **client** and **DC**, but with different **Logon Types**.
* Group membership changes (e.g., **4732**) may be logged on the **Domain Controller** even if the action was initiated from a client.
* Password-related events may display as 4723 or 4724, depending on whether the change was initiated by the user or the administrator.

<br>

3. Correlate Events With Lab Actions

Map **events** to actions performed earlier:

| Lab Action | Expected Event |
| :--- | :--- |
| Password reset | 4724 |
| Account logs in | 4624 |
| Scheduled Task was Updated | 4702 |
| Special privileges assigned to the new logon. | 4672 |
| Group Membership Information | 4627 |
| A new process has been created | 4688 |

<br>

**Note:** Some events may not appear unless the corresponding action is performed. These examples illustrate what SOC analysts commonly monitor in enterprise environments.

<br>

**Correlation Tip:**

If an expected Event ID is not found, verify:

* The action was performed successfully
* You are reviewing logs on the correct system (DC01 vs CLIENT01)

To save your current view so that it can be exported you will right click on security on the left side and save current view as

<img width="1576" height="971" alt="image" src="https://github.com/user-attachments/assets/c7f704c9-7982-4efb-85a2-ef95b40623e9" />

The reason that we save the filter log is so that it can be imported into a SIEM, Splunk for analysis

*(Tip: Add a brief sentence on how this environment mimics a real-world enterprise setup for managing user accounts and access controls).*