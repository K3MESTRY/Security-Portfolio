# DC-01 Troubelshooting

During a planned restart after windows updates, DC-01 hung after a restart. the following steps are what I took to bring the server back online. 

To be sure that processes werent still running I gave the server 30 minutes and then checked Hyper-V to see if I was able to connect. This failed so I checked the status in PowerShell:

```jsx
PS C:\Users\Connor> Get-VM -Name "DC-01" | Select-Object Name, State, Status, CPUUsage, MemoryAssigned, Uptime                                                                                                                                                                                                                                                          Name           : DC-01
State          : Running
Status         : Operating normally
CPUUsage       : 0
MemoryAssigned : 2671771648
Uptime         : 02:26:16.4380000

PS C:\Users\Connor> Get-VMIntegrationService -VMName "DC-01"

VMName Name                    Enabled PrimaryStatusDescription SecondaryStatusDescription
------ ----                    ------- ------------------------ --------------------------
DC-01  Guest Service Interface False   OK
DC-01  Heartbeat               True    OK
DC-01  Key-Value Pair Exchange True    OK
DC-01  Shutdown                True    OK
DC-01  Time Synchronization    True    OK
DC-01  VSS                     True    OK
```

As it was showing 0 CPU usage and there was just a black screen. I went forward with trying to shut the server down gracefully and received this error even when trying to force the command:

```jsx
PS C:\Users\Connor> stop-vm -Name "DC-01"
stop-vm : Failed to stop.
'DC-01' failed to stop: A system shutdown is in progress. (0x8007045B). (Virtual machine ID
BA4EC80C-8BC3-4C87-973E-ADBC182B2936)
At line:1 char:1
+ stop-vm -Name "DC-01"
+ ~~~~~~~~~~~~~~~~~~~~~
    + CategoryInfo          : NotSpecified: (:) [Stop-VM], VirtualizationException
    + FullyQualifiedErrorId : OperationFailed,Microsoft.HyperV.PowerShell.Commands.StopVM

PS C:\Users\Connor> stop-vm -Name "DC-01" -force
stop-vm : Failed to stop.
'DC-01' failed to stop: A system shutdown is in progress. (0x8007045B). (Virtual machine ID
BA4EC80C-8BC3-4C87-973E-ADBC182B2936)
At line:1 char:1
+ stop-vm -Name "DC-01" -force
+ ~~~~~~~~~~~~~~~~~~~~~~~~~~~~
    + CategoryInfo          : NotSpecified: (:) [Stop-VM], VirtualizationException
    + FullyQualifiedErrorId : OperationFailed,Microsoft.HyperV.PowerShell.Commands.StopVM
```

to get around this I used the following:

```jsx
stop-vm -Name "DC-01" -turnoff
```

This stopped the VM and allowed me to restart the server. After it went through the usual cleanup steps after an unexpected restart, I logged in and checked the following:

```jsx
PS C:\Users\Administrator> Get-Service NTDS,DNS,Netlogon,KDC,DFSR

Status   Name               DisplayName
------   ----               -----------
Running  DFSR               DFS Replication
Running  DNS                DNS Server
Running  KDC                Kerberos Key Distribution Center
Running  Netlogon           Netlogon
Running  NTDS               Active Directory Domain Services
```

```jsx
dcdiag /v
```

This returned no errors and all checks were passed

```jsx
PS C:\Users\Administrator> nslookup lab.example.com
Server:  localhost
Address:  ::1

Name:    lab.example.com
Address:  192.168.200.10

PS C:\Users\Administrator> nslookup -type=SRV _ldap._tcp.dc._msdcs.lab.example.com
Server:  localhost
Address:  ::1

_ldap._tcp.dc._msdcs.lab.example.com    SRV service location:
          priority       = 0
          weight         = 100
          port           = 389
          svr hostname   = dc-01.lab.example.com
dc-01.lab.example.com   internet address = 192.168.200.10
PS C:\Users\Administrator> Get-SmbShare -Name SYSVOL,NETLOGON

Name     ScopeName Path                                             Description
----     --------- ----                                             -----------
NETLOGON *         C:\Windows\SYSVOL\sysvol\lab.example.com\SCRIPTS Logon server share
SYSVOL   *         C:\Windows\SYSVOL\sysvol                         Logon server share

```

I’m confident the server is running as it should. I’ll now create a backup and checkpoint of DC-01 as I would do in a real world scenario in case a similar event occurs and the server is not able to be brought back online. This will allow me to recover an earlier version to limit downtime. 

![image.png](DC-01%20Troubelshooting/image.png)