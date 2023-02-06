In this module we are going to begin using an Active Directory login to vcenter.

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


## LDAPs - Enterprise Certificate Authority
* Install Active Directory Certificate Authority by running the following commands
`Get-WindowsFeature -Name AD-Certificate | Install-WindowsFeature`
`Install-AdcsCertificationAuthority`

![image](https://user-images.githubusercontent.com/59927935/216883486-6d3a975c-1b49-4e2c-b7d5-cff788ab5375.png)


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


### Identity Provider
### Administrators
