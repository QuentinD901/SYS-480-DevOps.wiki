# Active Directory Installation on Server Core (DC1)
In this module we are going to install ADDS, DNS, and DHCP on Windows Server Core 2019, turning this into our Domain Controller (1)

## Sysprep
* The first step is to sysprep the machine and create a baseline. **Download the run the following PowerShell script**

``` 
Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
Start-Service sshd
# a good time to complete via remote ssh
Set-Service -Name sshd -StartupType 'Automatic'
Set-ItemProperty "HKLM:\Software\Microsoft\Powershell\1\ShellIds" -Name ConsolePrompting -Value $true
New-ItemProperty -Path HKLM:\SOFTWARE\OpenSSH -Name DefaultShell -Value "C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe" -PropertyType String -Force
#Write-Host "Create a deployer user: Enter Password"
#$pw = Read-Host -AsSecureString
#New-LocalUser -Name deployer -Password $pw -AccountNeverExpires -PasswordNeverExpires:$true
#Add-LocalGroupMember -Group Administrators -Member deployer
Write-Host "Pull down unattend.xml and then sysprep the box"
wget https://raw.githubusercontent.com/gmcyber/RangeControl/main/src/scripts/base-vms/windows/unattend.xml -Outfile C:\Unattend.xml
C:\Windows\System32\Sysprep\sysprep.exe /oobe /generalize /unattend:C:\unattend.xml
Write-Host "Set Power to High Performance"
powercfg -setactive 8c5e7fda-e8bf-4a96-9a85-a6e23a8c635c
```

* **Now is a good time to take a snapshot**
    - Right click on DC1 in the Navigator bar > Snapshots > Take Snapshot

![image](https://user-images.githubusercontent.com/59927935/216863084-99dd85aa-c4f0-4233-bd9a-150ea0b261c5.png)
 
* Turn DC1 back on and set the Administrator password

## Networking

### Networking Adapter

DC1 need to be changed to the 480-WAN segment

* Right cick DC1 on the Navigator bar > Edit Settings
 
![image](https://user-images.githubusercontent.com/59927935/216863556-46fc5684-2cd0-40aa-a86f-7d8da7a37ffb.png)

* Change the Network Adapter to 480-WAN

![image](https://user-images.githubusercontent.com/59927935/216863684-a23379c9-0a83-4c95-86b4-6b01718387d9.png)

### IP, Gateway, and DNS

* Within the console use sconfig 

![image](https://user-images.githubusercontent.com/59927935/216864618-c53fb2dc-7350-4eb5-b04b-06e2d0f4abeb.png)

* Select option **8**

![image](https://user-images.githubusercontent.com/59927935/216864735-e3e038bc-3edf-47a3-b785-e236e0106fc5.png)

* Select option **1**

![image](https://user-images.githubusercontent.com/59927935/216864795-8fd14712-64c7-40a9-8e11-641e70d94082.png)

* Configure the following
  * IP: 10.0.17.4/24
  * DNS/DG: 10.0.17.2

![image](https://user-images.githubusercontent.com/59927935/216866298-b99d369f-80c4-4eb4-a189-77ea0af26699.png)

## ADDS/DNS
* Within Windows, open PowerShell

![image](https://user-images.githubusercontent.com/59927935/216867326-fb4fb2a3-3330-484e-8a78-335677502c0c.png)

* Download, read and the following PowerShell 
```
# Install Active Directory Domain Services
Add-WindowsFeature AD-Domain-Services

# Create a new forest and domain name.local
# After this command run you will need to set the DSRM password - REMEMBER THIS PASSWORD!!!!!
# Press [A] when prompted to continue operation
Install-ADDSForest -DomainName quentin.local -InstallDNS # Change this to yourname.local
```

* Wait for the system to reboot

### Reverse lookup zones & A/PTR Records
* First we need to create a reverse look-up zone for our DNS. You can do this with the following command
  * `Add-DnsServerPrimaryZone -NetworkID “10.0.17.0/24” -ReplicationScope “quentin.local”`

* To create DNS A-records with PowerShell we are going to utilize the `Add-DnsServerResourceRecordA` command. To create DNS PTR-records we are going to utilize the `Add-DnsServerResourceRecordPTR` command

* To create the A and PTR records for **vcenter** use the following commands
```
Add-DnsServerResourceRecordA -Name "vcenter.quentin.local" -ZoneName "quentin.local" -AllowUpdateAny -IPv4Address "10.0.17.3" 
Add-DnsServerResourceRecordPtr -Name "vcenter" -ZoneName "17.0.10.in-addr.arpa" -AllowUpdateAny -AgeRecord -PtrDomainName "quentin.local"
```

* To create the A and PTR records for **480-fw** use the following commands
```
Add-DnsServerResourceRecordA -Name "480-fw" -ZoneName "quentin.local" -AllowUpdateAny -IPv4Address "10.0.17.2" 
Add-DnsServerResourceRecordPtr -Name "480-fw" -ZoneName "17.0.10.in-addr.arpa" -AllowUpdateAny -AgeRecord -PtrDomainName "quentin.local"
```

* To create the A and PTR records for **xubuntu-wan** use the following commands
```
Add-DnsServerResourceRecordA -Name "xubuntu-wan" -ZoneName "quentin.local" -AllowUpdateAny -IPv4Address "10.0.17.100" 
Add-DnsServerResourceRecordPtr -Name "xubuntu-wan" -ZoneName "17.0.10.in-addr.arpa" -AllowUpdateAny -AgeRecord -PtrDomainName "quentin.local"
```

* **dc1** only needs a ptr record, use the following command to add it
```
Add-DnsServerResourceRecordPtr -Name "dc1" -ZoneName "17.0.10.in-addr.arpa" -AllowUpdateAny -AgeRecord -PtrDomainName "quentin.local"
```

### Enable RDP
* To enable RDP via PowerShell, run the following command
  * `Set-ItemProperty -Path 'HKLM:\System\CurrentControlSet\Control\Terminal Server' -name "fDenyTSConnections" -value 0` and (optionally) `Enable-NetFirewallRule -DisplayGroup "Remote Desktop"`

## DHCP
* Install the DHCP role
  * `Install-WindowsFeature DHCP -IncludeManagementTools`

* Create a security group using netsh. When the following command is run, the DHCP Administrators and DHCP Users security groups are created in Local Users and Groups on the DHCP server.
  * `netsh dhcp add securitygroups`

* Configure the Scope
  * `Add-DHCPServerv4Scope -Name “quentin.local” -StartRange 10.0.17.101 -EndRange 10.0.17.150 -SubnetMask 255.255.255.0 -State Active` 

* Authorize DHCP to run in Domain
  * `Set-DHCPServerv4OptionValue -ScopeID 10.0.17.0 -DnsDomain quentin.local -DnsServer 10.0.17.2 -Router 10.0.17.2`

* Add DHCP to DC (If not on DC already)
  * `Add-DhcpServerInDC -DnsName quentin.local -IpAddress 10.0.17.4`

* Restart DHCP
  * `Restart-service dhcpserver`

## Named Domain Admin
* Import AD Module (if needed)
  * `Import-Module ActiveDirectory`
* Create user and add to Domain Admins
```
$pw = Read-Host -Prompt 'Enter a Password for this user' -AsSecureString 
New-ADUser -Name q-adm -AccountPassword $pw -Passwordneverexpires $true -Enabled $true
Add-ADGroupMember -Identity "Domain Admins" -Members q-adm
```