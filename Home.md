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

## ✅ Outcomes
*(Tip: Add a brief sentence on how this environment mimics a real-world enterprise setup for managing user accounts and access controls).*