In this milestone we are going to begin using an Active Directory login to vcenter.  We will also install powershell and powercli on xubuntu-wan and hand extract the base VMs from dc1, xubuntu and vyos

## Creating folders on vCenter
* Right click the host and select New Folder > New VM and Template Folder

![image](https://user-images.githubusercontent.com/59927935/216931814-2239d209-3509-40ec-9cd1-88f4ff39e203.png)

# Ubuntu VM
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

  * Shutdown, Remove CD and take a Snapshot called "Base"