In this milestone we are going to begin using an Active Directory login to vcenter.  We will also install powershell and powercli on xubuntu-wan and hand extract the base VMs from dc1, xubuntu and vyos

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
* Use the `pwsh` command to spawn a PS shell

![image](https://user-images.githubusercontent.com/59927935/216919651-5afad18e-b82f-43f0-befa-8e369c975ae1.png)

### Connect to vcenter
* Assign vcenter instance as a variable and login

![image](https://user-images.githubusercontent.com/59927935/216919760-e1e9b1c7-784c-4500-836b-793cb3d2f01d.png)

### Setting Variable
* First list all VMs to know names :)

![image](https://user-images.githubusercontent.com/59927935/216919937-ed5f9a81-575e-4ab0-aa30-28e5cf72ee70.png)

* DC1
  * `$vm = Get-VM -Name dc01`

![image](https://user-images.githubusercontent.com/59927935/216919993-5a16dc7a-1bce-461b-af64-468ff9418c4d.png)

* Snapshot
  * `$snapshot=Get-Snapshot -Vm $vm -Name "Base"`

![image](https://user-images.githubusercontent.com/59927935/216920085-1adc79c7-3212-4f4b-bfbd-b3c83c3f9d07.png)

* Vmhost
  * `$vmhost=Get-VMHost -Name "192.168.7.39"`

![image](https://user-images.githubusercontent.com/59927935/216920143-694dede0-1586-49bc-9272-4976e54d7c04.png)

* Datastore
  * `$ds=Get-Datastore -Name "datastore1-super29"`

![image](https://user-images.githubusercontent.com/59927935/216920205-35f22b38-7c3e-415f-9e19-3ec442cd3053.png)

*Linked Clone
  * `$linkedClone= "{0}.linked" -f $vm.name`

![image](https://user-images.githubusercontent.com/59927935/216920253-e5212a26-afe1-4bc0-a0d3-c0761e2c06ab.png)

* Linked VM
  * `$linkedVM = New-VM -LinkedClone -Name $linkedClone -VM $vm -ReferenceSnapshot $snapshot -VMHost $vmhost -Datastore $ds`

![image](https://user-images.githubusercontent.com/59927935/216920282-ade52361-c85c-4254-adc1-a8327cfee443.png)

* New VM
  * `$newVM = New-VM -Name "server2019.core.base" -VM $linkedVM -VMHost $vmhost -Datastore $ds`

![image](https://user-images.githubusercontent.com/59927935/216920321-fbb93be1-7c66-4548-b835-d918c0dcae68.png)

* Snapshot the new VM
  * `$newVM | New-Snapshot -Name "Base"`

![image](https://user-images.githubusercontent.com/59927935/216920360-3f55a9fa-ce66-4527-87ae-e859719c1af2.png)

* Clean-up and Confirm
  * `$linkedVM | Remove-VM # Press Y when prompted`

![image](https://user-images.githubusercontent.com/59927935/216920409-7d22f35f-d7fd-4b58-8285-eedb86a2e95c.png)

![image](https://user-images.githubusercontent.com/59927935/216920479-dc92b6a2-8253-401f-8b04-6b312874af6a.png)

## Automation
Now it is time to automate everything we just did above. Future me and others you are welcome here it is done for you (Will be updated in the future to DUMB it down with menus - keep it simple)
### Cloner.ps1
```
# Lists options to clone from
Get-VM
echo ""
# Prompts user for VM to clone
$vmInput = Read-Host -Prompt "Enter the VM you would like to clone: "

# Assign VM variable
$vm = Get-VM -Name $vmInput

# Prompts user for VM to clone
$ssInput = Read-Host -Prompt "Enter the Snapshot name for $vmInput here: "
# Snapshot
$snapshot=Get-Snapshot -Vm $vm -Name $ssInput

# Assigns Vmhost variable
$vmhost=Get-VMHost -Name "192.168.7.39"

# Assigns Datastore variable
$ds=Get-Datastore -Name "datastore1-super29"

# Assigns Linked Clone variable
$linkedClone= "{0}.linked" -f $vm.name

# Assigns Linked VM variable
$linkedVM = New-VM -LinkedClone -Name $linkedClone -VM $vm -ReferenceSnapshot $snapshot -VMHost $vmhost -Datastore $ds


# Prompts user for Network Adapter
$netInput = Read-Host -Prompt "Enter the Network Adapter you want to assign: "

# Assigns Network Adapter
$net = $linkedVM | Get-NetworkAdapter | Set-NetworkAdpater -NetworkName $netInput

# Prompts user for New VM to name
$nvmInput = Read-Host -Prompt "Enter a name for your New Clone: "

# Assigns New VM variable 
$newVM = New-VM -Name $nvmInput -VM $linkedVM -VMHost $vmhost -Datastore $ds

# Snapshot the new VM
$newVM | New-Snapshot -Name "Base"

# Clean-up - Press 'Y' when prompted 
$linkedVM | Remove-VM

# Confirm 
Get-VM
```