In this milestone we are going to  install powershell and powercli on xubuntu-wan and hand extract the base VMs from dc1, xubuntu and vyos

## Ansible and PowerCLI Dependencies
* Download, read, and run the Ansible bash script on xubuntu-wan
```
sudo apt install sshpass python3-paramiko git -y
sudo apt-add-repository ppa:ansible/ansible -y
sudo apt update -y
sudo apt install ansible -y
ansible --version
cat >> ~/.ansible.cfg << EOF                                                               
[defaults]
host_key_checking = false
EOF
```

![image](https://user-images.githubusercontent.com/59927935/216913518-2955ccb7-7239-4adc-a856-2560a731dab0.png)

![image](https://user-images.githubusercontent.com/59927935/216913581-7fcbc42f-6e6b-4ada-89b6-ae1021f711a7.png)

* Log out and back in

* Download, read, and run the PowerCLI bash script on xubuntu-wan
```
sudo snap install powershell --classic
pwsh
Write-Host $PSVersionTable
```

![image](https://user-images.githubusercontent.com/59927935/216913732-8f681df0-3ff9-4602-9b12-31b1f6c32e5e.png)

![image](https://user-images.githubusercontent.com/59927935/216913850-512a0d4d-86a1-47a3-a8e2-2f2f53e8f67e.png)

* Individually run the following commands in the spawned PS terminal
  * `Install-Module VMware.PowerCLI -Scope CurrentUser` Select A when prompted 

![image](https://user-images.githubusercontent.com/59927935/216913922-78f9ecac-c53e-4f47-83ba-afb47423d65d.png)

  * `Get-Module VMware.PowerCLI -ListAvailable`

![image](https://user-images.githubusercontent.com/59927935/216913985-0b88f7f8-ec45-461e-a9cc-5f534fa176a7.png)

  * `Set-PowerCLIConfiguration -InvalidCertificateAction Ignore` Select A when prompted 

![image](https://user-images.githubusercontent.com/59927935/216914105-04842e1b-d7e9-4393-8882-10e926f68c34.png)

  * `Set-PowerCLIConfiguration -Scope User -ParticipateInCEIP $false` Select A when prompted 

![image](https://user-images.githubusercontent.com/59927935/216914189-399d222d-e938-4f2b-8f91-9eef3e45c1f6.png)

## Interacting with PWSH
### Connect to vcenter
### Setting Variable
* DC1
`$vm = Get-VM -Name dc01`
* Snapshot
`$snapshot=Get-Snapshot -Vm $vm -Name "Base"`
* Vmhost
`$vmhost=Get-VMHost -Name "192.168.7.39"`
* Datastore
`$ds=Get-Datastore -Name "datastore1-super29"`
*Linked Clone
`$linkedClone= "{0}.linked" -f $vm.name`
* Linked VM
`$linkedVM = New-VM -LinkedClone -Name $linkedClone -VM $vm -ReferenceSnapshot $snapshot -VMHost $vmhost -Datastore $ds`
* New VM
`$newVM = New-VM -Name "server2019.core.base" -VM $linkedVM -VMHost $vmhost -Datastore $ds`
* Snapshot the new VM
`$newVM | New-Snapshot -Name "Base"`
* Clean-up
`$linkedVM | Remove-VM # Press Y when prompted`

## Automation
### Cloner.ps1