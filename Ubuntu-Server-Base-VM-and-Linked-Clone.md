In this milestone we are going to begin using an Active Directory login to vcenter.  We will also install powershell and powercli on xubuntu-wan and hand extract the base VMs from dc1, xubuntu and vyos

## Creating folders on vCenter
* Right click the host and select New Folder > New VM and Template Folder

![image](https://user-images.githubusercontent.com/59927935/216931814-2239d209-3509-40ec-9cd1-88f4ff39e203.png)

## Ubuntu VM
* Crate an ubuntu server base vm with the following settings 

![image](https://user-images.githubusercontent.com/59927935/216935163-c5617676-1b84-4eb0-bea3-bca94b4e2049.png)

* Leave defaults except for:
  * Update to newest installer
  * Create a named sudo user
  * Install OpenSSH Server
  * No Server Snaps 
  * Disable IPv6 with the following
    * ```
         sudo sysctl -w net.ipv6.conf.all.disable_ipv6=1
         sudo sysctl -w net.ipv6.conf.default.disable_ipv6=1
         sudo sysctl -w net.ipv6.conf.lo.disable_ipv6=1
         ```

![image](https://user-images.githubusercontent.com/59927935/216937141-c94c802a-255a-45b1-ad42-77007907c0cd.png)

  * Pull, read, and run the following
    * ```
      #!/bin/sh
      #script to prepare ubuntu desktop vm for cloning
      apt-get update
      apt-get upgrade -y
      
      #open ssh
      apt-get install -y open-vm-tools openssh-server
      cat /dev/null > /var/log/wtmp 
      cat /dev/null > /var/log/lastlog 
      rm -rf /tmp/*
      rm -rf /var/tmp/*
      rm -f /etc/ssh/ssh_host*
      rm -f /etc/udev/rules.d/70-persistent-net.rules
      cat <<EOL | sudo tee /etc/rc.local
      #!/bin/sh -e
      test -f /etc/ssh/ssh_host_dsa_key || dpkg-reconfigure openssh-server
      exit 0
      EOL
      # assumption is that the host is already named
      #echo ubuntu > /etc/hostname
      apt-get clean
      history -c
      history -w
      chmod +x /etc/rc.local
      systemctl stop apt-daily-upgrade.timer
      systemctl disable apt-daily-upgrade.timer
      systemctl stop apt-daily.timer
      systemctl disable apt-daily.timer
      sudo apt autoremove -y
      #truncate the machine id to avoid duplicate dhcp
      echo > /etc/machine-id

      echo "remove git repo and then issue a shutdown - h now"
      ```

![image](https://user-images.githubusercontent.com/59927935/216937538-66e1585f-778c-445c-9962-c1acd47a20d5.png)

![image](https://user-images.githubusercontent.com/59927935/216937663-6abd4869-7ce2-497d-8cc9-5dc217322a66.png)

  * Shutdown 

![image](https://user-images.githubusercontent.com/59927935/216940972-60a16839-b818-4669-b435-f2a3bbc58eec.png)
  
  * Remove CD 

![image](https://user-images.githubusercontent.com/59927935/216941271-2036a61e-e3fe-4512-8853-0642f7fc7802.png)

  * Take a Snapshot called "Base"

![image](https://user-images.githubusercontent.com/59927935/216941455-cedf7003-ba73-41c1-b2d1-4eeb5e76430f.png)

![image](https://user-images.githubusercontent.com/59927935/216941547-4ea8c004-f890-40cb-80bd-ee2662db002a.png)

## Create AWX via Script
* Connect to ESXi

![image](https://user-images.githubusercontent.com/59927935/216942743-0a5f0a78-77c8-41dc-b8dd-acae9ddff51b.png)

* Run the [cloner](https://github.com/QuentinD901/SYS-480-DevOps/blob/main/src/scripts/PowerShell/cloner.ps1) script on xubuntu-wan via pwsh

![image](https://user-images.githubusercontent.com/59927935/216942626-c8477de1-4116-4440-8e08-9f46b658f40b.png)

* Enter the following when prompted
  * Clone VM: : `ubuntu.22.04.1.base`
  * Snapshot Name: `Base` 
  * Network Adapter: `480-WAN`
  * New Clone Name: `awx` 
 
![image](https://user-images.githubusercontent.com/59927935/216945577-f5cd62d8-78b5-4987-83bb-ce2b6f31bc12.png)

* Confirm Creation

![image](https://user-images.githubusercontent.com/59927935/216943697-70d2621f-2cb2-4e81-83bf-1d42bbc84459.png)

* Confirm DHCP 
![image](https://user-images.githubusercontent.com/59927935/216946787-f5395735-0433-4ff1-93d3-0f93f2bd880e.png)
