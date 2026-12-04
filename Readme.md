#Listing all OU,computers,Names and Desriptions following commands are used

Get-ADOrganizationalUnit -Filter *-List OU
Get-ADOrganizationalUnit -Filter * | Select-Object Name-List OU names
List all users	Get-ADUser -Filter *
List all computers	Get-ADComputer -Filter *
List all groups	Get-ADGroup -Filter *
List all OUs	Get-ADOrganizationalUnit -Filter *
List domain controllers	Get-ADDomainController -Filter *


Setting up Virtual box andconfigurations
Set up Windows Server as a Domain Controller.
Install Active Directory.
Configure networking and DNS.
Generate users using PowerShell.
Manage users and accounts.


Lab Environment
- Windows Server 2022
- Windows 11 Pro
- VirtualBox
- Domain:ROOT.corp

Setting up Virtual Box and configurations

<img width="1047" height="530" alt="Screenshot 2026-11-20 135732" src="https://github.com/user-attachments/assets/88d3aa29-cf0f-4af7-92d4-9178806ba102" />



<img width="1097" height="570" alt="Screenshot 2026-11-20 135809" src="https://github.com/user-attachments/assets/c1a8e7a1-601b-4a11-b14b-c1577ca8acde" />


<img width="1052" height="512" alt="Screenshot 2026-11-20 135849" src="https://github.com/user-attachments/assets/9ddbc1bf-920f-49b5-9cdd-1e315ef8a3e8" />


<img width="960" height="655" alt="Screenshot 2026-11-20 140509" src="https://github.com/user-attachments/assets/af296394-8a53-4e84-8f5b-7b6152edb1dc" />



<img width="1011" height="677" alt="Screenshot 2026-11-20 140535" src="https://github.com/user-attachments/assets/35d6aed7-aa0b-4900-962c-848ef45d53cf" />






#Users are organized into orgaizational units OU and belong to one or more security groups
Step 1. Promote your server to Domain Controller
1. Open Server Manager.
2. Click the notification flag.
3. Select Promote this server to a domain controller.
4. Select Add a new forest.
5. Enter domain name: corp.local.
6. Select DNS Server and Global Catalog.
7. Set the Directory Services Restore Mode (DSRM) password.
8. Click Next through the remaining screens.
9. Click Install.
10. Server will restart.

    <img width="1300" height="941" alt="Screenshot 2026-12-02 143744" src="https://github.com/user-attachments/assets/93ee0db3-eaa7-4482-aaad-99857a2375ae" />



 <img width="1298" height="902" alt="Screenshot 2026-12-02 143025" src="https://github.com/user-attachments/assets/680687e6-781b-43d6-a779-7d7df35bd7ab" />


 <img width="1105" height="862" alt="Screenshot 2026-12-02 181256" src="https://github.com/user-attachments/assets/f5244e2c-5414-4bc4-85e3-318d8441c530" />



 <img width="1105" height="862" alt="Screenshot 2026-12-02 181256" src="https://github.com/user-attachments/assets/21e48b86-6544-4e57-8266-ae9673bc294e" />



 <img width="1008" height="875" alt="Screenshot 2026-11-19 212605" src="https://github.com/user-attachments/assets/46f540f4-c49e-4417-9594-c7a8493e0ba4" />



 <img width="922" height="570" alt="Screenshot 2026-11-19 212626" src="https://github.com/user-attachments/assets/6a2d68e6-75ec-4d7f-82c9-2bc5304b6a72" />




 Manage users and accounts.
Created domain users and groups.
Created Organizational Units (OUs).
Configured Group Policy Objects (GPOs).

 <img width="1065" height="731" alt="Screenshot 2026-11-19 221910" src="https://github.com/user-attachments/assets/a169ce1b-abbf-44be-a9ec-b0ec0386878f" />


 #using script 1000 users are generated

 <img width="977" height="626" alt="Screenshot 2026-12-02 235345" src="https://github.com/user-attachments/assets/dfe7fb93-bdf1-4bf3-bf7c-a2f16d8f8f2c" />

 <img width="1132" height="872" alt="Screenshot 2026-12-02 235905" src="https://github.com/user-attachments/assets/7efb8222-ea66-483e-b613-552874484794" />




 Adding Windows 11 to the admin
 <img width="440" height="481" alt="Screenshot 2026-12-04 091502" src="https://github.com/user-attachments/assets/cecdab76-0ff0-4206-92a8-1638dd4ad571" />



Windows Server 2022 – Active Directory Practice Guide

Level: Beginner to Junior Active Directory Administrator
Environment: Windows Server 2022
Domain: corp.local
Practice OU: IT

1. Create an Organizational Unit (OU)

Scenario: Your company wants a separate OU for IT department employees.

Command:

New-ADOrganizationalUnit -Name "IT" -Path "DC=corp,DC=local"

Explanation:

New-ADOrganizationalUnit – creates an OU.

-Name – specifies the OU name.

-Path – specifies where the OU is created.

Verify:

Get-ADOrganizationalUnit -Filter *

2. Create a Security Group

Scenario: Your IT manager wants a security group called IT-Team.

Command:

New-ADGroup -Name "IT-Team" `
-GroupScope Global `
-GroupCategory Security `
-Path "OU=IT,DC=corp,DC=local"

Explanation:

New-ADGroup – creates an AD group.

-Name – group name.

-GroupScope Global – creates a global group.

-GroupCategory Security – creates a security group.

-Path – places the group in the IT OU.

Verify:

Get-ADGroup -Identity "IT-Team"

Note: Create the group only once. If it already exists, do not recreate it.

3. Create a New Employee Account – Sarah Johnson

Scenario: Sarah Johnson joins the IT department.

Account details:

Full name: Sarah Johnson

Username: sjohnson

OU: IT

Command:

New-ADUser -Name "Sarah Johnson" `
-SamAccountName "sjohnson" `
-Path "OU=IT,DC=corp,DC=local"

Explanation:

New-ADUser – creates a user account.

-Name – employee's full name.

-SamAccountName – login username.

-Path – OU where the account is created.

Important: This creates the account but does not automatically enable it. To create an enabled account with a password:

$Password = Read-Host "Enter temporary password" -AsSecureString

New-ADUser -Name "Sarah Johnson" `
-SamAccountName "sjohnson" `
-Path "OU=IT,DC=corp,DC=local" `
-AccountPassword $Password `
-Enabled $true

4. Create Another Employee Account – Michael Brown

Scenario: Michael Brown joins the IT department.

Account details:

Full name: Michael Brown

Username: mbrown

OU: IT

Command:

New-ADUser -Name "Michael Brown" `
-SamAccountName "mbrown" `
-Path "OU=IT,DC=corp,DC=local"

Verify:

Get-ADUser "mbrown"

5. Add Employees to the IT-Team Group

Scenario: Your IT manager wants Sarah and Michael added to the IT-Team security group.

Command:

Add-ADGroupMember -Identity "IT-Team" -Members "mbrown","sjohnson"

To add John Smith as well:

Add-ADGroupMember -Identity "IT-Team" -Members "mbrown","sjohnson","jsmith"

Explanation:

Add-ADGroupMember – adds users to a group.

-Identity – identifies the group.

-Members – identifies the user accounts.

Verify:

Get-ADGroupMember -Identity "IT-Team"

6. Check Whether an Account Is Enabled or Locked

Scenario: Michael Brown reports that he cannot log in. You need to investigate his account.

Command:

Get-ADUser "mbrown" -Properties Enabled,LockedOut

Explanation:

Enabled – checks whether the account is enabled.

LockedOut – checks whether the account is locked.

Example output:

Enabled   : True
LockedOut : True

This means the account is enabled but locked out.

7. Unlock an Employee Account

Scenario: Michael's account is locked. Your manager authorizes you to unlock it.

Command:

Unlock-ADAccount -Identity "mbrown"

Verify:

Get-ADUser "mbrown" -Properties LockedOut

Expected output:

LockedOut : False

8. Disable an Employee Account

Scenario: John Smith leaves the company. HR requests that his account be disabled.

Command:

Disable-ADAccount -Identity "jsmith"

Verify:

Get-ADUser "jsmith" -Properties Enabled

Expected output:

Enabled : False

Explanation: Disabling an account prevents the user from signing in with that AD account.

9. Reset an Employee Password

Scenario: Sarah Johnson forgets her password. Your manager authorizes a password reset.

Step 1: Set a temporary password.

$Password = Read-Host "Enter temporary password" -AsSecureString

Set-ADAccountPassword -Identity "sjohnson" -Reset -NewPassword $Password

Step 2: Require a password change at next login.

Set-ADUser -Identity "sjohnson" -ChangePasswordAtLogon $true

Explanation:

Set-ADAccountPassword – resets the account password.

-Reset – performs an administrative password reset.

-NewPassword – specifies the new secure password.

Set-ADUser – modifies user account properties.

-ChangePasswordAtLogon $true – requires the user to change the temporary password at their next sign-in.





 




   




  







Active directory
