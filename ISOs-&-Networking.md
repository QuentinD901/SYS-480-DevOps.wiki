# Datastores
1) Rename the original datastore to datastore1-super29
2) If server has additional storage add a secondary datastore called datastore2-super29
3) Create an ISOs folder on either datastore

# SSH
1) Enable SSH
2) Connect to ESXi via SSH

# ISOs
1) Confirm the ISOs are accessible 192.168.3.120:8000
2) Using the SSH session cd into the ISO folder wget the ISOs.

# Networking
1) Create a Virtual Switch named 480-WAN (leave defaults)
2) Create a Port Group named 480-WAN and assign 480-WAN vswitch