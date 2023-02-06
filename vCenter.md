# vCenter
In this module we are going to install vCenter and adding our ESXi hosts to it. 

## Install vCenter
### Add the vcsa iso to the CD/DVD Drive on **xubuntu-wan**
* Right click **xubuntu-wan** and select **Edit Settings**

![image](https://user-images.githubusercontent.com/59927935/216874276-6a5a335f-42c7-4a8d-b006-ee6b3c6d3a56.png)

* Expand the CD Drive and change the Media to VMware-VCSA-all-8.0.0-20519528.iso

![image](https://user-images.githubusercontent.com/59927935/216874473-882a696a-d7c3-40df-837c-9b4be029c0c2.png)

### Install - Part One
* Open a terminal and go to the `/media/q/VMware\ VCSA/vcsa-ui-installer/lin64`
  * run `./installer`
* Select Install

![image](https://user-images.githubusercontent.com/59927935/216874945-1a0640d1-cd51-4c96-82cf-8a406169dcec.png)

* Assign ESXi host and provide root credentials 

![image](https://user-images.githubusercontent.com/59927935/216875080-d7afca0b-3e36-46c9-91c8-ec3e7f3be722.png)

* Name vcenter and assign root password

![image](https://user-images.githubusercontent.com/59927935/216875255-1fbfe401-07da-4663-90d7-87f7da5a5094.png)

* Select tiny

![image](https://user-images.githubusercontent.com/59927935/216875516-2fbeff44-7bd5-4392-a76e-2209ad560518.png)

* Leave default datastore

![image](https://user-images.githubusercontent.com/59927935/216875753-05b300c4-75ed-486e-b868-abef7a90e29f.png)

* Configure Network

![image](https://user-images.githubusercontent.com/59927935/216875839-ebe2cc5b-ea74-46a4-a796-b7b209e42baf.png)

* Confirm and deploy

![image](https://user-images.githubusercontent.com/59927935/216875914-1e37d499-239f-4dee-9adb-ddc6dbce75ad.png)

### Install - Part Two

* Select Setup 

![image](https://user-images.githubusercontent.com/59927935/216876130-0d1ca7d9-5977-4e93-a64f-f77d58f17e4f.png)

* Assign Server Config
![image]

* Set SSO Domain to vsphere.local and admin password same as root

![image](https://user-images.githubusercontent.com/59927935/216876376-b8ea01ee-5ec3-4a35-acd3-6129ec5e0cf2.png)

* Confirm and deploy

![image]

## Datacenters and Hosts
* To create a datacenter right click **vcenter.quentin.local** and select **New Datacenter**

![image](https://user-images.githubusercontent.com/59927935/216876687-e47faec4-c32c-45c6-812a-b91cf9f40aca.png)

* Name and press **OK**

![image](https://user-images.githubusercontent.com/59927935/216876768-1c1eb5b9-f105-41fc-94dc-6fa0348e9f60.png)

* To add a host right click **480-BooeyOps** and select **Add Host** 

![image](https://user-images.githubusercontent.com/59927935/216876889-dbf1cdd2-2799-43c3-9aa3-dbdba30f5da9.png)

* Provide ESXi IP 

![image](https://user-images.githubusercontent.com/59927935/216876952-48675a8b-9e14-4d18-96a2-0b481a520b93.png)

* Provide root credentials

![image](https://user-images.githubusercontent.com/59927935/216877008-5d17b039-f4dd-4e67-941d-a107c301407e.png)

* Confirm hosts and continue

![image](https://user-images.githubusercontent.com/59927935/216877070-12dc6678-8280-4104-9927-442aa1903c68.png)

* Skip License Page (for now)
![image](https://user-images.githubusercontent.com/59927935/216877121-3ba8a993-08f7-45ef-b71e-8dc53bcd17c4.png)

* Disable Lockdown mode

![image](https://user-images.githubusercontent.com/59927935/216877157-3ddf2d1e-02c4-4b4f-a113-6faf6eef49c6.png)

* Confirm Datastore (if more than one)

![image](https://user-images.githubusercontent.com/59927935/216877216-67a8d016-58d3-409c-a491-d9830ef4a891.png)

* Review and Finish

![image](https://user-images.githubusercontent.com/59927935/216877252-ce2b5947-d943-45ea-b965-4db6e2eb43c2.png)

* Added Hosts 

![image](https://user-images.githubusercontent.com/59927935/216877308-8e00da54-2551-4d5a-9e8a-670c2491c9ed.png)
