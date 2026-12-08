# Windows Domain setup

## Summary

In this showcase I have created a simple Windows domain in Hyper-V on my home PC. The network includes 2 DC’s handling ADDS, DNS and DHCP. A filer server and one client PC. This virtual network was created as part of my own self guided retraining. 

## VMSwitch.

First I configured a virtual switch inside of PowerShell by running the commands below on the host machine.

```jsx

New-VMSwitch -Name "NewNATNetwork" -SwitchType Internal

New-NetIPAddress -InterfaceAlias "vEthernet (HyperV-NAT-Switch)" -IPAddress
192.168.200.1 -PrefixLength 24

New-NetNat -Name "NewNATNetwork" -InternalIPInterfaceAddressPrefix
192.168.200.0/24

```

![VM Switch.JPG](Windows%20Domain%20setup/VM_Switch.jpg)

## Creating virtual machines

Next I created the virtual machines for DC01, DC02, FILE-SRV and CLIENT-01. The aim is to have two domain controllers which replicated Active Directory and DNS, A filer server which handles network shares and a windows client that will allow 3 test users to login to test permissions and group policy. 

Below are the settings used for the three servers. The client will be a Windows 10 VM running 2GB or RAM with a smaller 40GB VHDD. 

![DC-01 Settings.JPG](Windows%20Domain%20setup/DC-01_Settings.jpg)

![DC-02 Settings.JPG](Windows%20Domain%20setup/DC-02_Settings.jpg)

![FILE-SRV Settings.JPG](Windows%20Domain%20setup/FILE-SRV_Settings.jpg)

Now these are created, I can install the OS and begin configuring the server roles and the domain. 

![VMS.JPG](Windows%20Domain%20setup/VMS.jpg)

All servers were installed with the Windows Server Desktop Experience. 

## DC-01

Starting from the top down, I’ll begin with configuring the network details, installing ADDS and DNS on DC-01. Then verify that these are working before moving onto the other servers. 

### Network config

For this I’ll be using an elevated PowerShell instance and completing the setup in CLI since I find this approach quicker and cleaner. 

First I query the server for the Net Adapter and then run the following commands:

```jsx

New-NetIPAddress -InterfaceAlias "Ethernet" -IPAddress 192.168.200.10 -PrefixLength 24 -DefaultGateway
192.168.200.1

Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ServerAddresses 192.168.200.10

```

![Network IP config.JPG](Windows%20Domain%20setup/Network_IP_config.jpg)

Doing this sets a static IP of 192.168.200.10 for DC-01 and sets the DNS server as itself for internal resolution. 

Net I run the command Get-NetIPConfiguration to verify the settings. 

![Net-IPconfiguration.JPG](Windows%20Domain%20setup/Net-IPconfiguration.jpg)

Now I’ll move onto installing Active Directory and DNS. Again, I’ll do this in PowerShell to make the process cleaner. although to do this via server manager the following steps would be taken:

Click Start → Server Manager → Add roles and features.

1. Choose Role-based or feature-based installation.
2. Select DC01 from the server	list.
3. Tick Active Directory Domain	Services.
4. Tick DNS Server if it is not already selected.
5. When asked, choose Add Features for the required tools.
6. Click Next until you reach Install, then click Install.

## Installing ADDS, DNS and configuring DHCP

Here you can see i have run the install-windowsfeature command to install ADDS and DNS along with its management tools 

![installing AD DNS.JPG](Windows%20Domain%20setup/installing_AD_DNS.jpg)

![AD DNS installed.JPG](Windows%20Domain%20setup/AD_DNS_installed.jpg)

This can be verified in the server manager. Next I will promote DC-01 to a domain controller and configure the DNS forwarders and reverse lookup zones.

To promote DC-01 to a domain controller, I’ll use PowerShell again as it can be completed in a one line command. However, to do this in the GUI the follwing can be used inside of the server manager:

1. In Server Manager, click the notification flag near the top-right.
2. Choose Promote this server to a domain controller.
3. Choose Add a new forest.
4. Enter lab.example.com as the	root domain name.
5. Leave DNS Server and Global	Catalog selected.
6. Create a Directory Services Restore Mode password. Keep it safe and do not include it in	screenshots.
7. Continue through the pages. A DNS delegation warning is normal in this small standalone lab.
8. Run the checks, then click Install. DC01 will restart.
9. After restart, sign in using LAB\Administrator or lab.example.com\Administrator.

Using: Install-ADDSForest -DomainName "lab.example.com" -DomainNetbiosName "LAB" -InstallDNS promotes the server to a domain controller and asks for a secure recovery password. 

![ad forrest setup.JPG](Windows%20Domain%20setup/ad_forrest_setup.jpg)

After confirming that the server will be promoted, the VM is restarted and we can verify that it was successful in the server manager

![dc-01.JPG](Windows%20Domain%20setup/dc-01.jpg)

Now, I’ll open PowerShell again and verify that ADDS and DNS are working correctly before configuring forwarders and the reverse lookup zone.

As we can see. running the below commands return results that verfiy that the services are running as they should. 

```jsx

Get-Service NTDS,DNS,DFSR,Netlogon

Get-ADDomain

Get-ADForest

dcdiag /test:dns

nslookup dc01.lab.example.com
```

![Get service.JPG](Windows%20Domain%20setup/Get_service.jpg)

![get domain.JPG](Windows%20Domain%20setup/get_domain.jpg)

![get forest.JPG](Windows%20Domain%20setup/get_forest.jpg)

![test dns and nslookup.JPG](Windows%20Domain%20setup/test_dns_and_nslookup.jpg)

### Setting DNS forwarders

Now i’ll move onto configuring the DNS forwarders and the reverse lookup zones. This time I’ll do this within the server manager by following these steps:

Forwarders:

1. Open Server Manager →	Tools → DNS.
2. Right-click DC01 and choose	Properties.
3. Open the Forwarders tab.
4. Click Edit and add a reliable	external DNS service, such as 1.1.1.1 or 8.8.8.8.
5. Click OK to save.

![google forwarder.JPG](Windows%20Domain%20setup/google_forwarder.jpg)

Reverse lookup zone:

1. In DNS Manager, expand DC01.
2. Right-click Reverse Lookup	Zones and choose New Zone.
3. Choose Primary Zone. If asked,	store it in Active Directory.
4. Choose IPv4 Reverse Lookup	Zone.
5. Enter the Network ID	192.168.200.
6. Allow secure dynamic updates.
7. Finish the wizard.

![reverse lookup.JPG](Windows%20Domain%20setup/reverse_lookup.jpg)

Now to verify the settings in PowerShell by running these two commands 

```jsx

Get-DnsServerZone

Resolve-DnsName dc01.lab.example.com
```

![verify dns.JPG](Windows%20Domain%20setup/verify_dns.jpg)

### Configuring DHCP

Next I will configure DHCP on DC-01 so that connected client PCs are automatically assigned an IP address. For this I will go back to PowerShell as it can be done in 4 commands. These are as follows:

```jsx

Install-WindowsFeature DHCP -IncludeManagementTools

Add-DhcpServerInDC -DnsName "dc01.lab.example.com" -IPAddress 192.168.200.10

Add-DhcpServerv4Scope -Name "Lab Scope" -StartRange 192.168.200.50 -EndRange 192.168.200.200 -SubnetMask 255.255.255.0 -LeaseDuration 8.00:00:00 -State Active

Set-DhcpServerv4OptionValue -ScopeId 192.168.200.0 -Router 192.168.200.1 -DnsServer 192.168.200.10 -DnsDomain "lab.example.com"

```

![install dhcp.JPG](Windows%20Domain%20setup/install_dhcp.jpg)

Now these have been run and no errors were returned we can validate out settings with PowerShell and the DHCP Manager

![dhcp scope.JPG](Windows%20Domain%20setup/dhcp_scope.jpg)

![DHCP Man.JPG](Windows%20Domain%20setup/DHCP_Man.jpg)

## Creating Users and Groups

To begin creating users and groups, first we need to creat the organisational units within Active Directory. Doing this through PowerShell allows us to streamline the task in one instance. 

![Creating users and groups OU.JPG](Windows%20Domain%20setup/Creating_users_and_groups_OU.jpg)

Now we have the OUs made, we can populate them with the users and groups required. I’ll start with the groups and then create the three test users.

![User Groups.JPG](Windows%20Domain%20setup/User_Groups.jpg)

Now we have three global security groups created: IT, HR and Finance.

Using PowerShell, i set the variable for the default user password to pass it to the below command for each user

```jsx
New-ADUser -Name "Alice Morgan" -GivenName "Alice" -Surname "Morgan" -SamAccountName "alice.morgan" -UserPrincipalName "alice.morgan@lab.example.com" -Path "OU=LabUsers,DC=lab,DC=example,DC=com" -AccountPassword $Password -Enabled $True

```

![User Accounts.JPG](Windows%20Domain%20setup/User_Accounts.jpg)

![image.png](Windows%20Domain%20setup/image.png)

Next they need adding to their correct user groups. Alice needs to be in the IT group, James in the Finance group and Sarah in the HR group. I did this within Active Directory since it was already open and to be sure im familiar with both CLI and GUI environments.

 

![image.png](Windows%20Domain%20setup/image%201.png)

I can then verify this in PowerShell to check my work using this command for each user, where [samaccount.name](http://samaccount.name) is the username.

```jsx
Get-ADPrincipalGroupMembership -Identity "samaccount.name" | Select-Object Name
```

![image.png](Windows%20Domain%20setup/image%202.png)

## Group Policy and final checks

Lastly, i’ll create a simple group policy to turn on logon auditing for successful and failed logon attempts. I’ll also create a password policy for users that adheres to industry standards. 

By opening group policy management and navigating to -  Computer Configuration > Policies > Windows Settings > Security Settings > Advanced Audit Policy Configuration → System Audit Policies → Logon/Logoff. I can configure the basic audit policy. 

![image.png](Windows%20Domain%20setup/image%203.png)

Next is the password and lockout policy that will enforce these settings for users:

| Setting | Value |
| --- | --- |
| Enforce password history | 24 |
| Maximum password age | 0 days |
| Minimum password age | 1 day |
| Minimum password length | 9 characters |
| Password complexity | Disabled |
| Reversible encryption | Disabled |
| Account lockout threshold | 5 attempts |
| Account lockout duration | 30 minutes |
| Lockout counter reset | 30 minutes |

This is following guidance from NCSC stating not to enforce regular password expiry to avoid predictable password variations and users writing complex passwords down. 

By creating a new GPO called “LAB - Password Policy” and navigating to Computer Configuration > Policies > Windows Settings > Security Settings > Account Policies > Password Policy. I can configure these options. 

 

![password pol.JPG](Windows%20Domain%20setup/password_pol.jpg)

![lockout pol.JPG](Windows%20Domain%20setup/lockout_pol.jpg)

Next is the final checks to be sure that all the services I installed are running correctly and that nothing was missed. 

I’ll do this in PowerShell running these commands

```jsx

Get-Service NTDS,DNS,DFSR,Netlogon,DHCPServer

Get-ADDomain

dcdiag
/test:dns

Get-DnsServerZone

Get-DhcpServerv4Scope

Get-ADGroupMember GG_IT
^^  ^^            GG_HR
^^  ^^            GG_Finance
```

Services

```jsx
PS C:\Users\Administrator> Get-Service NTDS,DNS,DFSR,Netlogon,DHCPServer

Status   Name               DisplayName
------   ----               -----------
Running  DFSR               DFS Replication
Running  DHCPServer         DHCP Server
Running  DNS                DNS Server
Running  Netlogon           Netlogon
Running  NTDS               Active Directory Domain Services
```

Domain

```jsx
PS C:\Users\Administrator> Get-ADDomain

AllowedDNSSuffixes                 : {}
ChildDomains                       : {}
ComputersContainer                 : CN=Computers,DC=lab,DC=example,DC=com
DeletedObjectsContainer            : CN=Deleted Objects,DC=lab,DC=example,DC=com
DistinguishedName                  : DC=lab,DC=example,DC=com
DNSRoot                            : lab.example.com
DomainControllersContainer         : OU=Domain Controllers,DC=lab,DC=example,DC=com
DomainMode                         : Windows2016Domain
DomainSID                          : S-1-5-21-2500431820-2974079669-3011775925
ForeignSecurityPrincipalsContainer : CN=ForeignSecurityPrincipals,DC=lab,DC=example,DC=com
Forest                             : lab.example.com
InfrastructureMaster               : DC-01.lab.example.com
LastLogonReplicationInterval       :
LinkedGroupPolicyObjects           : {CN={31B2F340-016D-11D2-945F-00C04FB984F9},CN=Policies,CN=System,DC=lab,DC=example
                                     ,DC=com}
LostAndFoundContainer              : CN=LostAndFound,DC=lab,DC=example,DC=com
ManagedBy                          :
Name                               : lab
NetBIOSName                        : LAB
ObjectClass                        : domainDNS
ObjectGUID                         : 4e7d6c37-9249-4e43-83f3-8a956a46de54
ParentDomain                       :
PDCEmulator                        : DC-01.lab.example.com
PublicKeyRequiredPasswordRolling   : True
QuotasContainer                    : CN=NTDS Quotas,DC=lab,DC=example,DC=com
ReadOnlyReplicaDirectoryServers    : {}
ReplicaDirectoryServers            : {DC-01.lab.example.com}
RIDMaster                          : DC-01.lab.example.com
SubordinateReferences              : {DC=ForestDnsZones,DC=lab,DC=example,DC=com,
                                     DC=DomainDnsZones,DC=lab,DC=example,DC=com,
                                     CN=Configuration,DC=lab,DC=example,DC=com}
SystemsContainer                   : CN=System,DC=lab,DC=example,DC=com
UsersContainer                     : CN=Users,DC=lab,DC=example,DC=com
```

dcdiag

```jsx
PS C:\Users\Administrator> dcdiag /test:dns

Directory Server Diagnosis

Performing initial setup:
   Trying to find home server...
   Home Server = DC-01
   * Identified AD Forest.
   Done gathering initial info.

Doing initial required tests

   Testing server: Default-First-Site-Name\DC-01
      Starting test: Connectivity
         ......................... DC-01 passed test Connectivity

Doing primary tests

   Testing server: Default-First-Site-Name\DC-01

      Starting test: DNS

         DNS Tests are running and not hung. Please wait a few minutes...
         ......................... DC-01 passed test DNS

   Running partition tests on : ForestDnsZones

   Running partition tests on : DomainDnsZones

   Running partition tests on : Schema

   Running partition tests on : Configuration

   Running partition tests on : lab

   Running enterprise tests on : lab.example.com
      Starting test: DNS
         ......................... lab.example.com passed test DNS
```

DnsServerZone

```jsx
PS C:\Users\Administrator> Get-DnsServerZone

ZoneName                            ZoneType        IsAutoCreated   IsDsIntegrated  IsReverseLookupZone  IsSigned
--------                            --------        -------------   --------------  -------------------  --------
_msdcs.lab.example.com              Primary         False           True            False                False
0.in-addr.arpa                      Primary         True            False           True                 False
127.in-addr.arpa                    Primary         True            False           True                 False
200.168.192.in-addr.arpa            Primary         False           True            True                 False
255.in-addr.arpa                    Primary         True            False           True                 False
lab.example.com                     Primary         False           True            False                False
TrustAnchors                        Primary         False           True            False                False
```

DHCP Scope

```jsx
PS C:\Users\Administrator> Get-DhcpServerV4Scope

ScopeId         SubnetMask      Name           State    StartRange      EndRange        LeaseDuration
-------         ----------      ----           -----    ----------      --------        -------------
192.168.200.0   255.255.255.0   Lab Scope      Active   192.168.200.50  192.168.200.200 8.00:00:00
```

Group Members

```jsx
PS C:\Users\Administrator> Get-ADGroupMember GG_IT

distinguishedName : CN=Alice Morgan,OU=LabUsers,DC=lab,DC=example,DC=com
name              : Alice Morgan
objectClass       : user
objectGUID        : 99f69bf6-7464-4db3-946f-d049bc17c15b
SamAccountName    : alice.morgan
SID               : S-1-5-21-2500431820-2974079669-3011775925-1108

PS C:\Users\Administrator> Get-ADGroupMember GG_HR

distinguishedName : CN=Sarah Thompson,OU=LabUsers,DC=lab,DC=example,DC=com
name              : Sarah Thompson
objectClass       : user
objectGUID        : 8f855ad8-02d0-458f-a13a-9363b1be63a2
SamAccountName    : sarah.thompson
SID               : S-1-5-21-2500431820-2974079669-3011775925-1110

PS C:\Users\Administrator> Get-ADGroupMember GG_Finance

distinguishedName : CN=James Wilson,OU=LabUsers,DC=lab,DC=example,DC=com
name              : James Wilson
objectClass       : user
objectGUID        : 6dc3456f-c3f0-4498-92d4-cebb121cc28f
SamAccountName    : james.wilson
SID               : S-1-5-21-2500431820-2974079669-3011775925-1109

```

All tests have passed and DC-01 is now running. Next I will be creating DC-02 and enabling replication with DC-01.

After this a Windows update caused the server to hang and become unresponsive. Troubleshooting steps can be found here ->  <a href="https://github.com/K3MESTRY/Security-Portfolio/blob/main/Writeups/DC-01%20Setup/DC-01%20Restart%20Hang/DC-01%20Troubelshooting%20430ad43863dc80b499f8f9b3984fa9f9.md">DC-01 Troubleshooting</a>
