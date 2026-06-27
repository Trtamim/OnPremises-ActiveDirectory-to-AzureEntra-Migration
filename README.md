# OnPremises Active Directory to Azure Entra ID Migration

![Azure](https://img.shields.io/badge/Azure-0078D4?style=flat&logo=microsoft-azure&logoColor=white)
![Windows Server](https://img.shields.io/badge/Windows_Server_2025-0078D4?style=flat&logo=windows&logoColor=white)
![Entra ID](https://img.shields.io/badge/Microsoft_Entra_ID-0078D4?style=flat&logo=microsoft&logoColor=white)
![PowerShell](https://img.shields.io/badge/PowerShell-5391FE?style=flat&logo=powershell&logoColor=white)
![Status](https://img.shields.io/badge/Status-Completed-success)

---

## The Story

Imagine a company called **CorpLab** running its entire user management on an old on-premises Windows Server. Every user, every department, every password — all managed locally on a single Domain Controller sitting in a server room.

The IT team decided it was time to **move to the cloud**. The goal: migrate all identities from on-premises Active Directory to **Microsoft Entra ID** — Microsoft's modern cloud identity platform — without disrupting users or losing any data.

This is the story of how that migration was planned, executed, and verified — step by step.

---

## Architecture

![Architecture](screenshots/architecture.png)

---

## Technologies Used

| Technology | Purpose |
|------------|---------|
| Microsoft Azure | Cloud infrastructure hosting |
| Windows Server 2025 | Domain Controller operating system |
| Active Directory Domain Services | On-premises identity management |
| Microsoft Entra ID | Cloud identity platform |
| Microsoft Entra Connect | Identity synchronization tool |
| Group Policy (GPO) | Security and configuration management |
| Multi-Factor Authentication (MFA) | User security enforcement |
| Password Hash Synchronization | Cloud authentication method |
| Seamless SSO | Single Sign-On configuration |
| PowerShell | Automation and verification |
| Remote Desktop Protocol (RDP) | Remote server management |

---

## Phase 1 — Building the Foundation in Azure

Every great migration starts with solid infrastructure. Before anything could be migrated, we needed a place to simulate the on-premises environment.

### Step 1 — Creating the Resource Group

The first thing we did was create a dedicated **Resource Group** in Microsoft Azure called `AD-Migration-Lab`. Think of this as a folder in the cloud that holds everything related to our project — the virtual machine, the network, the storage disk, and the IP address. Keeping everything in one Resource Group makes it easy to manage, monitor costs, and clean up when finished.

![Step 1 - Resource Group Created](screenshots/01_Resource_Group_Created.png.png)

*The resource group AD-Migration-Lab was created in the West Europe region, keeping the infrastructure close to Germany for low latency.*

---

### Step 2 — Deploying the Windows Server 2025 Virtual Machine

Next, a **Windows Server 2025 Virtual Machine** named `DC01` was deployed inside the resource group. This VM would become our simulated on-premises Domain Controller — the heart of the entire Active Directory environment.

We chose the **Standard B2s** size (2 vCPUs, 4GB RAM) — powerful enough to run Active Directory smoothly while keeping Azure credit costs low.

When Azure creates a VM it automatically creates several supporting resources: a Network Interface Card, a Public IP address, a Network Security Group (firewall), a Virtual Network, and an OS Disk. All of these were created automatically and grouped neatly in our resource group.

![Step 2 - VM DC01 Created](screenshots/02_VM_DC01_Created.png.png)

*The VM DC01 running Windows Server 2025 Datacenter deployed successfully in West Europe Zone 1.*

---

### Step 3 — Connecting via Remote Desktop Protocol (RDP)

With the VM running, it was time to connect to it. Using **Remote Desktop Protocol (RDP)**, we logged into the Windows Server 2025 desktop from our local machine. This is exactly how real IT administrators manage remote servers — no physical access needed.

The Server Manager dashboard opened automatically on login, confirming that Windows Server was running correctly and ready for configuration.

![Step 3 - RDP Connected](screenshots/03_VM_RDP_Connected.png)

*Successfully connected to DC01 via RDP showing the Windows Server 2025 Server Manager dashboard.*

---

## Phase 2 — Setting Up Active Directory

With the server running, it was time to transform it from a plain Windows Server into a fully functional **Domain Controller** — the brain of our Active Directory environment.

### Step 4 — Installing the Active Directory Domain Services Role

Active Directory does not come pre-installed on Windows Server. It needs to be added as a **Role**. Using the Server Manager, we clicked "Add roles and features" and selected **Active Directory Domain Services (AD DS)**. This also automatically included **Group Policy Management** — which we would use later.

The installation took about 5 minutes to complete.

![Step 4 - AD Role Installed](screenshots/04_AD_Role_Installed.png)

*The AD DS role installed successfully on DC01 with the message "Installation succeeded".*

---

### Step 5 — Promoting the Server to a Domain Controller

Installing the role is only half the job. The server then needed to be **promoted to a Domain Controller**. This is the step that actually creates the Active Directory domain.

We clicked "Promote this server to a domain controller", selected "Add a new forest", and set the domain name to **corp.local**. A DSRM (Directory Services Restore Mode) password was set for emergency recovery purposes.

After clicking Install, the server automatically restarted — a normal part of the promotion process. When it came back online, it was no longer just a Windows Server. It was now a fully functioning **Active Directory Domain Controller** for the corp.local domain.

![Step 5 - Domain Controller Promoted](screenshots/05_Domain_Controller_Promoted.png)

*Server Manager now shows AD DS and DNS in the left menu confirming successful domain controller promotion.*

---

### Step 6 — Creating Organisational Units (OUs)

Now that Active Directory was running, it was time to build the company structure inside it. **Organisational Units (OUs)** are like folders inside Active Directory — they help organise users, computers, and groups by department.

Three OUs were created to represent CorpLab's three departments:

- **IT-Department** — for the technical team
- **HR-Department** — for human resources
- **Finance-Department** — for the finance team

This structure mirrors how real enterprise companies organise their Active Directory — by department, location, or function.

![Step 6 - OUs Created](screenshots/06_OUs_Created.png)

*Active Directory Users and Computers showing all three Organisational Units created under corp.local.*

---

### Step 7 — Creating 9 User Accounts with PowerShell

Manually creating users through the GUI is slow and error-prone. Like a real IT administrator, we used **PowerShell** to automate the creation of all 9 user accounts across the three departments.

Each user was created with their full name, username, UPN (User Principal Name), department OU path, and a default password.

```powershell
# Create IT Department Users
New-ADUser -Name "John Smith" -GivenName "John" -Surname "Smith" `
-SamAccountName "jsmith" -UserPrincipalName "jsmith@corp.local" `
-Path "OU=IT-Department,DC=corp,DC=local" `
-AccountPassword (ConvertTo-SecureString "Password@123" -AsPlainText -Force) `
-Enabled $true

New-ADUser -Name "Sarah Jones" -GivenName "Sarah" -Surname "Jones" `
-SamAccountName "sjones" -UserPrincipalName "sjones@corp.local" `
-Path "OU=IT-Department,DC=corp,DC=local" `
-AccountPassword (ConvertTo-SecureString "Password@123" -AsPlainText -Force) `
-Enabled $true

New-ADUser -Name "David Miller" -GivenName "David" -Surname "Miller" `
-SamAccountName "dmiller" -UserPrincipalName "dmiller@corp.local" `
-Path "OU=IT-Department,DC=corp,DC=local" `
-AccountPassword (ConvertTo-SecureString "Password@123" -AsPlainText -Force) `
-Enabled $true

# Create HR Department Users
New-ADUser -Name "Mike Brown" -GivenName "Mike" -Surname "Brown" `
-SamAccountName "mbrown" -UserPrincipalName "mbrown@corp.local" `
-Path "OU=HR-Department,DC=corp,DC=local" `
-AccountPassword (ConvertTo-SecureString "Password@123" -AsPlainText -Force) `
-Enabled $true

New-ADUser -Name "Lisa White" -GivenName "Lisa" -Surname "White" `
-SamAccountName "lwhite" -UserPrincipalName "lwhite@corp.local" `
-Path "OU=HR-Department,DC=corp,DC=local" `
-AccountPassword (ConvertTo-SecureString "Password@123" -AsPlainText -Force) `
-Enabled $true

New-ADUser -Name "Anna Schmidt" -GivenName "Anna" -Surname "Schmidt" `
-SamAccountName "aschmidt" -UserPrincipalName "aschmidt@corp.local" `
-Path "OU=HR-Department,DC=corp,DC=local" `
-AccountPassword (ConvertTo-SecureString "Password@123" -AsPlainText -Force) `
-Enabled $true

# Create Finance Department Users
New-ADUser -Name "Tom Black" -GivenName "Tom" -Surname "Black" `
-SamAccountName "tblack" -UserPrincipalName "tblack@corp.local" `
-Path "OU=Finance-Department,DC=corp,DC=local" `
-AccountPassword (ConvertTo-SecureString "Password@123" -AsPlainText -Force) `
-Enabled $true

New-ADUser -Name "Emma Wagner" -GivenName "Emma" -Surname "Wagner" `
-SamAccountName "ewagner" -UserPrincipalName "ewagner@corp.local" `
-Path "OU=Finance-Department,DC=corp,DC=local" `
-AccountPassword (ConvertTo-SecureString "Password@123" -AsPlainText -Force) `
-Enabled $true

New-ADUser -Name "Klaus Mueller" -GivenName "Klaus" -Surname "Mueller" `
-SamAccountName "kmueller" -UserPrincipalName "kmueller@corp.local" `
-Path "OU=Finance-Department,DC=corp,DC=local" `
-AccountPassword (ConvertTo-SecureString "Password@123" -AsPlainText -Force) `
-Enabled $true

# Verify all users were created successfully
Get-ADUser -Filter * | Select-Object Name, SamAccountName, Enabled | Format-Table
```

The verification command at the end confirmed all 9 users were created and enabled.

**Users Created:**

| Department | Name | Username |
|------------|------|----------|
| IT | John Smith | jsmith |
| IT | Sarah Jones | sjones |
| IT | David Miller | dmiller |
| HR | Mike Brown | mbrown |
| HR | Lisa White | lwhite |
| HR | Anna Schmidt | aschmidt |
| Finance | Tom Black | tblack |
| Finance | Emma Wagner | ewagner |
| Finance | Klaus Mueller | kmueller |

![Step 7 - Users Created via PowerShell](screenshots/07_Users_Created_PowerShell.png.png)

*PowerShell output confirming all 9 users created and enabled, visible alongside Active Directory Users and Computers.*

---

### Step 8 — Creating Security Groups and Adding Members

With users created, the next step was to create **Security Groups** — one for each department. Security Groups in Active Directory are used to manage access permissions. Instead of assigning permissions to each user individually, you assign them to the group.

```powershell
# Add users to IT-Team
Add-ADGroupMember -Identity "IT-Team" -Members "jsmith","sjones","dmiller"

# Add users to HR-Team
Add-ADGroupMember -Identity "HR-Team" -Members "mbrown","lwhite","aschmidt"

# Add users to Finance-Team
Add-ADGroupMember -Identity "Finance-Team" -Members "tblack","ewagner","kmueller"

# Verify group members
Write-Host "=== IT-Team Members ===" -ForegroundColor Green
Get-ADGroupMember "IT-Team" | Select-Object Name

Write-Host "=== HR-Team Members ===" -ForegroundColor Yellow
Get-ADGroupMember "HR-Team" | Select-Object Name

Write-Host "=== Finance-Team Members ===" -ForegroundColor Cyan
Get-ADGroupMember "Finance-Team" | Select-Object Name
```

![Step 8 - Groups Created and Members Assigned](screenshots/08_Groups_Created.png)

*PowerShell confirming all three groups have the correct members assigned.*

After verifying via PowerShell, the Active Directory Users and Computers 
console was used to visually confirm the groups and users were correctly 
placed inside their respective department OUs. This provides a clear 
visual representation of the complete Active Directory structure.

![Step 8b - Groups Visible in AD](screenshots/08_Groups_Created_in_visual_mode.png)

*Active Directory Users and Computers showing HR-Department OU with 
HR-Team security group and all three HR users visible — confirming 
the complete department structure.*

---

## Phase 2.5 — Enforcing Security with Group Policy

Before migrating to the cloud, the on-premises environment needed proper security policies. **Group Policy Objects (GPOs)** are the standard way to enforce security settings across all computers and users in an Active Directory domain.

### Step 9 — Opening Group Policy Management Console

The **Group Policy Management Console (GPMC)** was opened from Server Manager Tools. The domain corp.local was expanded showing the existing Default Domain Policy and all three department OUs ready for policy assignment.

![Step 9 - GPMC Opened](screenshots/09_GPMC_Opened.png)

*Group Policy Management Console showing the corp.local domain structure with all OUs visible.*

---

### Step 10 — Creating the Password Security Policy

A new GPO named **Password-Security-Policy** was created and linked to the corp.local domain. Inside the GPO editor we navigated to:

`Computer Configuration → Policies → Windows Settings → Security Settings → Account Policies → Password Policy`

The following settings were configured:

| Setting | Value | Reason |
|---------|-------|--------|
| Minimum password length | 10 characters | Prevents weak passwords |
| Maximum password age | 90 days | Forces regular password changes |
| Password must meet complexity | Enabled | Requires mixed characters |
| Enforce password history | 5 passwords | Prevents password reuse |

![Step 10 - Password Policy GPO](screenshots/10_Password_Policy_GPO.png)

*Password Policy GPO showing all security settings configured and applied.*

---

### Step 11 — Creating the Account Lockout Policy

A second GPO named **Account-Lockout-Policy** was created. This policy protects against brute force attacks by locking accounts after a set number of failed login attempts.

`Computer Configuration → Policies → Windows Settings → Security Settings → Account Policies → Account Lockout Policy`

| Setting | Value | Reason |
|---------|-------|--------|
| Account lockout threshold | 5 attempts | Blocks brute force attacks |
| Account lockout duration | 30 minutes | Temporary lock prevents persistent attacks |
| Reset lockout counter after | 30 minutes | Clears counter after quiet period |

![Step 11 - Account Lockout Policy GPO](screenshots/11_Lockout_Policy_GPO.png)

*Account Lockout Policy showing all three lockout settings configured correctly.*

---

### Step 12 — Creating the IT Department Policy

A third GPO named **IT-Department-Policy** was created and linked specifically to the IT-Department OU. This policy enforces a standard desktop wallpaper for all IT staff — a common enterprise practice for branding and security awareness.

`User Configuration → Policies → Administrative Templates → Desktop → Desktop → Desktop Wallpaper`

The wallpaper was set to the default Windows Server wallpaper path: `C:\Windows\Web\Wallpaper\Windows\img0.jpg`

![Step 12 - IT Department GPO](screenshots/12_Department_GPO.png)

*Desktop Wallpaper policy set to Enabled with the wallpaper path configured.*

---

### Step 13 — Verifying All GPOs with PowerShell

After creating all three GPOs, PowerShell was used to verify they were all active and properly configured across the domain.

```powershell
# Force Group Policy update across the domain
gpupdate /force

# List all GPOs and their status
Get-GPO -All | Select-Object DisplayName, GpoStatus, CreationTime

# Check GPO inheritance on corp.local
Get-GPInheritance -Target "DC=corp,DC=local"
```

The output confirmed all GPOs were showing **AllSettingsEnabled** status.

![Step 13 - GPOs Verified via PowerShell](screenshots/13_GPO_Verified_PowerShell.png)

*PowerShell output showing all GPOs active: Default Domain Policy, Password-Security-Policy, Account-Lockout-Policy, and IT-Department-Policy.*

---

## Phase 3 — The Migration: Connecting On-Premises AD to Entra ID

This is the heart of the project — the actual migration. **Microsoft Entra Connect** is the tool that creates a bridge between on-premises Active Directory and Microsoft Entra ID in the cloud.

### Step 14 — Downloading and Installing Microsoft Entra Connect

Microsoft Entra Connect was downloaded directly inside the VM using Microsoft Edge. The installer `AzureADConnect.msi` (145MB) was downloaded from Microsoft's official download page.

The installer was launched and the setup wizard guided through the configuration process. The **Customize** option was selected instead of Express Settings because our domain `corp.local` is a non-routable domain — meaning it does not exist on the public internet and requires custom configuration.

```powershell
# After installation - install Microsoft Graph module for additional management
Install-Module Microsoft.Graph -Force -Scope CurrentUser -Repository PSGallery

# Connect to Microsoft Graph using device authentication
Connect-MgGraph -TenantId "your-tenant-id" `
-Scopes "User.ReadWrite.All","Directory.ReadWrite.All" `
-UseDeviceAuthentication
```

![Step 14 - Entra Connect Downloaded and Installed](screenshots/14_ADConnect_Installed.png)

*AzureADConnect.msi downloaded successfully in the VM browser ready for installation.*

With the Microsoft 365 Business Basic trial activated, a dedicated 
work tenant was created giving full Global Administrator access. 
This tenant — CorpLab — became the target destination for all 
migrated identities from the on-premises Active Directory.

![Step 14b - M365 Admin Center](screenshots/14b_M365_Admin_Center.png)

*Microsoft 365 Admin Center showing the CorpLab tenant successfully 
created with Global Administrator access — ready to receive synced 
identities from Entra Connect.*

---

### Step 15 — Connecting Active Directory to Entra ID

Inside the Entra Connect wizard the **User Sign-In** page was configured with:
- Sign-on method: **Password Hash Synchronization**
- **Enable Single Sign-On**: checked

On the **Connect Your Directories** page, the corp.local forest was added as the directory to sync. Domain Administrator credentials were entered to allow Entra Connect to read the Active Directory and create its service account.

After providing the credentials, a **green checkmark** appeared next to corp.local — confirming the directory was successfully connected and Entra Connect had the permissions it needed.

![Step 15 - Directory Connected](screenshots/15_Entra_Connect_Directory_Connected.png)

*Entra Connect showing corp.local (Active Directory) with a green checkmark confirming successful connection.*

---

## Phase 3.5 — Enabling Seamless Single Sign-On

**Seamless SSO** allows users to automatically sign into cloud applications when they are logged into their domain-joined computer — without having to type their password again. This is a key feature for user productivity in hybrid environments.

### Step 16 — Configuring SSO Credentials

On the **Enable Single Sign-On** page of the Entra Connect wizard, the **Enter credentials** button was clicked. Domain administrator credentials for corp.local were entered. After a few seconds the green checkmark appeared confirming SSO was successfully configured for the corp.local forest.

![Step 16 - SSO Configured](screenshots/16_SSO_Configured.png)

*Single Sign-On page showing corp.local with green checkmark confirming SSO credentials accepted.*

---

### Step 17 — Ready to Configure

The final configuration summary page showed everything that Entra Connect was about to do:

- Configure synchronization services
- Enable single sign-on
- Configure Source Anchor Attribute
- Configure CorpLab041.onmicrosoft.com — AAD Connector
- Configure corp.local Connector
- Enable Password Hash Synchronization
- Start the synchronization process automatically

The **"Start the synchronization process when configuration completes"** checkbox was already ticked — meaning the first sync would begin immediately after installation.

![Step 17 - Ready to Configure](screenshots/17_Ready_To_Configure.png)

*Configuration summary showing all components ready to be configured with sync set to start automatically.*

---

## Phase 4 — Verification: Did the Migration Work?

After clicking Install and waiting for the configuration to complete, it was time to verify everything worked correctly.

### Step 18 — Configuration Complete

The Entra Connect wizard displayed the success message:

> **"Microsoft Entra Connect Sync configuration succeeded. The synchronization process has been initiated."**

This confirmed that Entra Connect was fully configured and the first synchronization had started running in the background.

![Step 18 - Entra Connect Configuration Complete](screenshots/18_Entra_Connect_successfully_Completed.png
)

*Entra Connect showing "Configuration complete" with confirmation that synchronization has been initiated.*

---

### Step 19 — Verifying Sync in Entra ID Portal

Logging into the **Microsoft Entra admin center** with the Global Administrator account revealed the proof of success:

- **Microsoft Entra Connect: Enabled** with a green checkmark
- **11 users** visible in the tenant
- **12 groups** visible in the tenant

The dashboard showed exactly what we hoped to see — the on-premises identities had successfully arrived in the cloud.

![Step 19 - Entra ID Sync Verified](screenshots/19_Entra_ID_Sync_Verified.png)

*Entra ID admin center showing Microsoft Entra Connect as Enabled with 11 users and 12 groups synced.*

---

### Step 20 — Confirming All 9 Users Migrated

Clicking **View Users** revealed the complete list of all synced user accounts. Every single user from the on-premises Active Directory was now visible in Microsoft Entra ID with their correct usernames and email addresses.

| User | Entra ID UPN | Synced |
|------|-------------|--------|
| Anna Schmidt | aschmidt@CorpLab041.onmicrosoft.com | Yes |
| David Miller | dmiller@CorpLab041.onmicrosoft.com | Yes |
| Emma Wagner | ewagner@CorpLab041.onmicrosoft.com | Yes |
| John Smith | jsmith@CorpLab041.onmicrosoft.com | Yes |
| Klaus Mueller | kmueller@CorpLab041.onmicrosoft.com | Yes |
| Lisa White | lwhite@CorpLab041.onmicrosoft.com | Yes |
| Mike Brown | mbrown@CorpLab041.onmicrosoft.com | Yes |
| Sarah Jones | sjones@CorpLab041.onmicrosoft.com | Yes |
| Tom Black | tblack@CorpLab041.onmicrosoft.com | Yes |

![Step 20 - All Users Synced Successfully](screenshots/20_Users_Synced_Successfully.png)

*Entra ID Users page showing all 9 AD users successfully migrated to the cloud.*

---

### Step 21 — Confirming All Groups Migrated

The Groups page confirmed that all three Security Groups from Active Directory had also been synced to Entra ID:

- **IT-Team** — Security group with all IT department members
- **HR-Team** — Security group with all HR department members
- **Finance-Team** — Security group with all Finance department members

![Step 21 - All Groups Synced Successfully](screenshots/21_Groups_Synced_Successfully.png)

*Entra ID Groups page showing IT-Team, HR-Team and Finance-Team all successfully synced from on-premises AD.*

---

### Step 22 — Enabling Multi-Factor Authentication for All Users

With all users now in the cloud, the final security step was to enable **Multi-Factor Authentication (MFA)** for every user. MFA requires users to verify their identity with a second factor (like a phone app or SMS code) in addition to their password.

This is a critical security measure in any modern cloud environment. In the Per-user MFA settings all 9 synced users plus the admin account were selected and MFA was enabled with a single click.

![Step 22 - MFA Enabled for All Users](screenshots/22_MFA_Enabled.png)

*Per-user MFA page showing all users with status "enabled" or "enforced" after enabling MFA.*

---

### Step 23 — Exploring Conditional Access

**Conditional Access** is Microsoft's advanced security policy engine. It allows administrators to create rules like: "Only allow sign-in if the user is on a trusted network" or "Require MFA for all admin accounts".

The Conditional Access page was explored to understand how policies can be created and managed. This is the next level of security beyond basic MFA.

![Step 23 - Conditional Access](screenshots/23_Conditional_Access_Page.png)

*Microsoft Entra Conditional Access overview page showing the policy management interface.*

---

## Final Results

| Component | Details | Status |
|-----------|---------|--------|
| Azure VM | Windows Server 2025, Standard B2s, West Europe | Completed |
| Active Directory | corp.local domain, fully configured | Completed |
| Organisational Units | IT-Department, HR-Department, Finance-Department | Completed |
| User Accounts | 9 users across 3 departments (PowerShell automated) | Completed |
| Security Groups | IT-Team, HR-Team, Finance-Team with members | Completed |
| Password Policy GPO | 10 char min, 90 day expiry, complexity enabled | Completed |
| Account Lockout GPO | 5 attempts, 30 min lockout | Completed |
| IT Department GPO | Desktop wallpaper enforcement | Completed |
| Entra Connect | Password Hash Sync configured | Completed |
| Seamless SSO | corp.local forest configured | Completed |
| Users Migrated | All 9 AD users visible in Entra ID | Completed |
| Groups Migrated | All 3 security groups visible in Entra ID | Completed |
| MFA | Enabled for all users | Completed |
| Conditional Access | Explored and documented | Completed |

---

## Certifications

- MS-900: Microsoft 365 Fundamentals
- MS-102: Microsoft 365 Administrator
- SC-300: Microsoft Identity and Access Administrator

---

## Related Projects

- [SharePoint Online Intranet & Power Automate Workflows](https://github.com/Trtamim/SharePoint-Intranet-PowerAutomate)

---

## Author

**Tiabur Rahman Tamim**
GitHub: [Trtamim](https://github.com/Trtamim)
