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







 




   




  







Active directory
