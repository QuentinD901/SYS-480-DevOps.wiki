# Connect to the IPMI Port
1) Plug in an ethernet cable to the IPMI port
2) Log into the remote console
3) Open a remote control view

# Boot into ESXi Install USB
1) PLug ESXi install USB into open usb port
2) Restart and boot into USB

# Install ESXi
1) Keep defaults
2) Set root account password
3) Plug in an ethernet cable to eth1

# Post Install
## Network Adapter
1) Set the network adapter to eth1
## Static IP
1) set a static IPv4 address
  * IP - 192.168.7.39
## DNS
1) set the DNS servers 
  * DNS IP - 192.168.4.4, 192.168.4.5
2) Set the DNS Prefix to cyber.local

# Log into ESXi
1) Connect to the ESXi console [192.168.7.39]