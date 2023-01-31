# VyOS
## Create VM
1) Assign 16 GB of storage
2) Add a network adapter and assign 480-WAN
3) Assign VyOS ISO to cd/dvd drive
3) Leave rest as default

## Install Image
1) Accept defaults 
2) Set root passwd

## Networking Interfaces
`
set interface ethernet 0 address 192.168.7.69/24
set interface ethernet 0 descr CYBERLAB
set interface ethernet 1 address 10.0.17.2/24
set interface ethernet 1 descr 480-WAN
`

## SSH
`
set service ssh listen-address 0.0.0.0
`

## Routes
`
set protocols static route 0.0.0.0 next-hop 192.138.7.250
`

## DNS
`
set system name-server 192.168.4.4
set system name-server 192.168.4.5
set service dns forwarding allow-from 10.0.17.0/24
set service dns forwarding listen address 10.0.17.2
set service dns forwarding system
`

## NAT
`
set nat source rule 10 outbound-interface eth0
set nat source rule 10 source address 10.0.17.0/24
set nat source rule 10 translation address masquerade
`

## Hostname
`
set system host-name 480-fw
`

# Snapshots
1) Take a snapshot after installing image 
