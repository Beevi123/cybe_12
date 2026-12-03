#Listing all OU,computers,Names and Desriptions following commands are used

Get-ADOrganizationalUnit -Filter *-List OU
Get-ADOrganizationalUnit -Filter * | Select-Object Name-List OU names
List all users	Get-ADUser -Filter *
List all computers	Get-ADComputer -Filter *
List all groups	Get-ADGroup -Filter *
List all OUs	Get-ADOrganizationalUnit -Filter *
List domain controllers	Get-ADDomainController -Filter *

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


 <img width="1298" height="902" alt="Screenshot 2026-12-02 143025" src="https://github.com/user-attachments/assets/680687e6-781b-43d6-a779-7d7df35bd7ab" />
   




  







Active directory
