# Basic LAN Configuration

## Objective

Build a basic local area network in Cisco Packet Tracer, configure a router to assign IP addresses through DHCP and test connectivity between devices.

## Network Devices

- Employee-PC-1
- Employee-PC-2
- POS-PC-1
- Guest-PC-1
- HQ-R1
- HQ-SW1

## Initial Connection and Configuration

Once I added a router, switch and multiple PCs to Packet Tracer, I used copper straight-through cables to connect each device to the network switch.

Next, I configured the router using the following commands:

```
enable
configure terminal
hostname HQ-R1

interface gigabitEthernet0/0
description Connection to HQ-SW1
ip address 192.168.10.1 255.255.255.0
no shutdown
exit
end
```

I verified the router interface configuration and status using:

```
show ip interface brief
```

## DHCP Configuration

I configured the router to automatically assign IP addresses to the clients. I excluded addresses .1 to .49 from the DHCP pool to reserve them for static IP assignments.

```
configure terminal
ip dhcp excluded-address 192.168.10.1 192.168.10.49

ip dhcp pool HQ-LAN
network 192.168.10.0 255.255.255.0
default-router 192.168.10.1
dns-server 8.8.8.8
exit
end

copy running-config startup-config
```

## Client Configuration and Testing

I selected each PC and changed its IP configuration from Static to DHCP.

I confirmed that the router had assigned IP addresses to the clients using the following command on the router:

```
show ip dhcp binding
```

I then tested connectivity to the default gateway from the PCs:

```
ping 192.168.10.1
```

## What I Learned

- How to connect and configure devices in a basic LAN.
- How to assign an IP address to a router interface.
- How DHCP automatically assigns IP addresses and other network settings to clients.
- The purpose of a default gateway.
- How to verify network configurations and test connectivity.
- How to save a router's configuration.

