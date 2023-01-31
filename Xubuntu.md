# Install Xubuntu
1) Assign 2 CPU, 3 GB RAM, 30 GB Storage
2) Set network adapter to 480-WAN
3) Set CD/DVD to xubuntu iso
4) Leave defaults for everything else
5) create a sudo user 

## Download and Install script
1) Open a terminal and wget the [script](https://raw.githubusercontent.com/gmcyber/RangeControl/main/src/scripts/base-vms/ubuntu-desktop.shase-vms/ubuntu-desktop.sh)
2) Confirm it has execute permissions
3) Run the script

## Networking
1) IP - 10.0.17.100/24
2) Gateway - 10.0.17.2
3) DNS - 10.0.17.2
4) Search Domain - 480.local

## Hostname
` hostnamectl set-hostname xubuntu-480`

# Snapshot
1) Take a snapshot after script is done running