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

<img width="2293" height="1262" alt="image" src="https://github.com/user-attachments/assets/86c419d5-b4dd-4fe6-87bf-622412ac2ab8" />

## ✅ Outcomes
*(Tip: Add a brief sentence on how this environment mimics a real-world enterprise setup for managing user accounts and access controls).*