# Active Directory Installation on Server Core (DC1)
In this module we are going to install ADDS, DNS, and DHCP on Windows Server Core 2019, turning this into our Domain Controller (1)

## Sysprep
1. The first step is to sysprep the machine and create a baseline. **Download the run the following script**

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

2. Now is a good time to take a snapshot
    - Right click on DC1 in the Navigator bar > Snapshots > Take Snapshot

![image](https://user-images.githubusercontent.com/59927935/216863084-99dd85aa-c4f0-4233-bd9a-150ea0b261c5.png)
 
3. turn DC1 back on and set the Administrator password

## Networking
1. DC1 need to be changed to the 480-WAN segment
    - Right cick DC1 on the Navigator bar > Edit Settings 
![image](https://user-images.githubusercontent.com/59927935/216863556-46fc5684-2cd0-40aa-a86f-7d8da7a37ffb.png)

    - Change the Network Adapter to 480-WAN
![image](https://user-images.githubusercontent.com/59927935/216863684-a23379c9-0a83-4c95-86b4-6b01718387d9.png)

2. Within the console use sconfig 
![image](https://user-images.githubusercontent.com/59927935/216864618-c53fb2dc-7350-4eb5-b04b-06e2d0f4abeb.png)

    - Set IP, Gateway, and DNS
      - select option **8**, then

![image](https://user-images.githubusercontent.com/59927935/216864735-e3e038bc-3edf-47a3-b785-e236e0106fc5.png)
![image](https://user-images.githubusercontent.com/59927935/216864795-8fd14712-64c7-40a9-8e11-641e70d94082.png)

    - set the IP to 10.0.17.4/24
    - set DNS and DG to 10.0.17.2 (vyos)
![image](https://user-images.githubusercontent.com/59927935/216865179-7549cd2f-a33e-4e39-938d-0f048815e27a.png)
