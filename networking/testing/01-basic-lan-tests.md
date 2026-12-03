# Basic LAN COnfiguration

Diagram created on Packet Tracer connecting a router, switch, POS PC, Employee PCs and a guest PC using copper straight through connection. 

- Employee-PC-1
- Employee-PC-2
- POS-PC-1
- Guest-PC-1
- HQ-R1
- HQ-SW1

## Initial Connection and Configuration

Once i added a router, switch and multiple PCs to the Packet Tracer map, I used the copper Straight-through cable to connect each device to the network switch.

Next it was time to configure the router. 
To start the configuration i used the following commands.

```
enable
configure terminal
hostname HQ-R1


interface gigabitEthernet0/0
description Connection to HQ-SW1
ip address 192.168.10.1 255.255.255.0
no shutdown
exit
```

i double checked the configuration was successful using: show ip interface brief

## DHCP Configuration

```
configure terminal
ip dhcp excluded-address 192.168.10.1 192.168.10.49
ip dhcp pool HQ-LAN
network 192.168.10.0 255.255.255.0
default-router 192.168.10.1
dns-server 8.8.8.8
exit

copy running-config startup-config
```

## Client Configuration and Testing

I selected each device and changed its IP configuration from Static to DHCP.
I confirmed that the router had assigned IP addresses to the clients using:

```
show ip dhcp binding

ping 192.168.10.1
```
