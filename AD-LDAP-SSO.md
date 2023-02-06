In this milestone we are going to begin using an Active Directory login to vcenter.  We will also install powershell and powercli on xubuntu-wan and hand extract the base VMs from dc1, xubuntu and vyos

## OU & Service Accounts
* Within Server Manager > Tools > Users and Computers

![image](https://user-images.githubusercontent.com/59927935/216884039-c3bf32fd-b939-4d5e-84a0-4123dd95df8e.png)

* Right click quentin.local > New > Organizational Unit

![image](https://user-images.githubusercontent.com/59927935/216884085-69302e35-0bca-45d7-b215-347f68d2a61d.png)

* Name and Create

![image](https://user-images.githubusercontent.com/59927935/216884250-0d369109-28f3-4fe6-a2ce-71af450fe20b.png)

* Create OU structure to be the following

![image](https://user-images.githubusercontent.com/59927935/216884626-e89ef38b-5d8a-49d3-9998-a405aa7b82c9.png)

* Create a service account with a strong, non-expiring password 

![image](https://user-images.githubusercontent.com/59927935/216884686-8c3cd36d-bef9-42a1-ba2e-fc7930ac4380.png)

* Create vcenter-admins group and add q-adm as a member

* Add q-adm to Accounts OU

## LDAPs - Enterprise Certificate Authority
* Install Active Directory Certificate Authority by running the following commands
`Get-WindowsFeature -Name AD-Certificate | Install-WindowsFeature`
`Install-AdcsCertificationAuthority`

![image](https://user-images.githubusercontent.com/59927935/216883486-6d3a975c-1b49-4e2c-b7d5-cff788ab5375.png)

* Export cert to ca.cert
  * Run `openssl s_client -connect 10.0.17.4:636 -showcerts` to get the certificate 
  * save the cert to ca.cert 

## SSO 
* GO to the Administration tab in vCenter

![image](https://user-images.githubusercontent.com/59927935/216885820-2965199b-b2b9-4ad6-b283-613dd589463b.png)

* Under Single Sign on > Configuration

![image](https://user-images.githubusercontent.com/59927935/216886025-ab7ddaf7-3f2a-4393-ae97-ce17d9fb5082.png)

* Select Active Directory Domain under Type and click **Join AD**

![image](https://user-images.githubusercontent.com/59927935/216899094-e2da12dc-32f4-46a9-b3f2-c99daee45ed1.png)

* Assign domain and provide Domain Admin credentials 

![image](https://user-images.githubusercontent.com/59927935/216899389-df9505d7-6af5-436f-8a68-669edc1cf02d.png)

### Reboot vCenter 
* Within ESXi Navigate to Virtual Machines

![image](https://user-images.githubusercontent.com/59927935/216899554-e9449508-3bd7-4742-9d37-a969db789ee9.png)

* Select vcenter

![image](https://user-images.githubusercontent.com/59927935/216899612-a8fb9636-b347-41ee-b13f-dad6b3bac6b8.png)

* Open the console and press F12

![image](https://user-images.githubusercontent.com/59927935/216900014-1fd8d323-b498-46b9-b0c9-144645c9672b.png)

* Provide root password

![image](https://user-images.githubusercontent.com/59927935/216900096-41347b66-adf8-4152-9e84-b136d63bb37b.png)
 
* Press F11 to restart
![image](https://user-images.githubusercontent.com/59927935/216900199-e7e53823-10ef-4183-a498-377c49760531.png)

### Identity Provider
* Within vCenter go to Administration > SSO > Configuration > Identity Provider > Identity Sources > Add

![image](https://user-images.githubusercontent.com/59927935/216906365-e41ac089-61c9-466b-bd77-3fac6e64836f.png)

* Edit the config to match the following (upload ca.cert)

![image](https://user-images.githubusercontent.com/59927935/216907636-801324d2-db96-44b5-8858-c11d88058ee5.png)

### Administrators
* Within * Within vCenter go to Administration > SSO > Users and Groups> Groups, select **Edit Administrators**

![image](https://user-images.githubusercontent.com/59927935/216908204-3f20dbc0-5058-4848-b860-9fadc92a93fd.png)

* Search within quentin.local for vcenter-admins and add it to the Admins group 

![image](https://user-images.githubusercontent.com/59927935/216908519-6942faf6-ded4-4270-af97-3dea077dcf58.png)

## Test Login 
* Log out and log back in with q-adm@quentin.local

![image](https://user-images.githubusercontent.com/59927935/216909044-95dd3d9c-44a4-41da-875e-450a58402c04.png)
