# IP Addressing

This document lists the IPv4 addressing used in my Packet Tracer network. I will update it as I review and add more configurations.

## Internal VLANs

| VLAN | Name | Subnet | Router interface / address | HQ-SW1 access ports |
| --- | --- | --- | --- | --- |
| 10 | EMPLOYEES | 192.168.10.0/24 | HQ-R1 Gi0/0.10: 192.168.10.1 | Fa0/1-2 |
| 20 | POS | 192.168.20.0/24 | HQ-R1 Gi0/0.20: 192.168.20.1 | Fa0/3 |
| 30 | GUESTS | 192.168.30.0/24 | HQ-R1 Gi0/0.30: 192.168.30.1 | Fa0/4-5 |
| 40 | IT | 192.168.40.0/24 | HQ-R1 Gi0/0.40: 192.168.40.1 | Fa0/6, Fa0/18 |
| 50 | Phyllo branch | 192.168.50.0/24 | PHYLLO-R1 Gi0/1: 192.168.50.1 | N/A |
| 60 | LGC branch | 192.168.60.0/24 | LGC-R1 Gi0/1: 192.168.60.1 | N/A |
| 70 | SERVERS | 192.168.70.0/24 | HQ-R1 Gi0/0.70: 192.168.70.1 | Fa0/8-9 |
| 80 | HSRP-LAB | 192.168.80.0/24 | HQ-R1 Gi0/0.80: 192.168.80.2 | Fa0/10 |
| 99 | EDGE-TRANSIT | 172.16.99.0/30 | HQ-R1 Gi0/0.99: 172.16.99.1 | Fa0/7 |

The router interface addresses are listed rather than assuming that every address is a client default gateway. The HSRP virtual IP and HQ-R2 address still need to be confirmed. VLAN 99 is used for transit between HQ-R1 and EDGE-R1.

Branch LAN interface details are from the earlier WAN and OSPF labs. The branch subnets and WAN next hops are still present in HQ-R1's routing table.

## WAN and Transit Networks

| Connection | Subnet | Device/interface | IP address |
| --- | --- | --- | --- |
| HQ - Phyllo | 10.0.0.0/30 | HQ-R1 Gi0/1 | 10.0.0.1 |
| HQ - Phyllo | 10.0.0.0/30 | PHYLLO-R1 Gi0/0 | 10.0.0.2 |
| HQ - LGC | 10.0.0.4/30 | HQ-R1 Gi0/2 | 10.0.0.5 |
| HQ - LGC | 10.0.0.4/30 | LGC-R1 Gi0/0 | 10.0.0.6 |
| HQ - EDGE | 172.16.99.0/30 | HQ-R1 Gi0/0.99 | 172.16.99.1 |
| HQ - EDGE | 172.16.99.0/30 | EDGE-R1 Gi0/0 | 172.16.99.2 |
| EDGE - ISP | 203.0.113.0/29 | EDGE-R1 Gi0/1 | 203.0.113.2 |
| EDGE - ISP | 203.0.113.0/29 | ISP-R1 Gi0/0 | 203.0.113.1 |
| ISP - Internet Server | 198.51.100.0/24 | ISP-R1 Gi0/1 | 198.51.100.1 |

## Server and NAT Addresses

| Device / purpose | Address | Notes |
| --- | --- | --- |
| Internet-Server | 198.51.100.10/24 | Confirmed gateway: 198.51.100.1 |
| Internal server (static NAT target) | 192.168.70.10 | Mapped to 203.0.113.3 |
| Management services | 192.168.70.20 | Configured NTP and syslog destination on EDGE-R1 |
| PAT external address | 203.0.113.2 | EDGE-R1 Gi0/1 |
| Static NAT external address | 203.0.113.3 | Published server address |

The internal server IP settings still need to be checked directly on the devices. The external networks are documentation address ranges used to simulate the internet.

## Still to Confirm

- HQ-R2 interface address and HSRP virtual gateway.
- Internal server IP settings and services.
- Switch management addresses.
- Wireless controller, access point and network controller addressing.
- Current DHCP pool settings and branch default routing.
