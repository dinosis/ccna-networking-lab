# IP Addressing

This document lists the IPv4 and currently reviewed IPv6 addressing used in my Packet Tracer network. I will update it as I review and add more configurations.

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
| 80 | HSRP-LAB | 192.168.80.0/24 | HQ-R1 Gi0/0.80: 192.168.80.2; HQ-R2 Gi0/0.80: 192.168.80.3 | Fa0/10 |
| 99 | EDGE-TRANSIT | 172.16.99.0/30 | HQ-R1 Gi0/0.99: 172.16.99.1 | Fa0/7 |

The router interface addresses are listed rather than assuming that every address is a client default gateway. The HSRP virtual gateway is 192.168.80.1 (group 80). Both routers are configured with this virtual address. VLAN 99 is used for transit between HQ-R1 and EDGE-R1.

Branch LAN interface details are from the earlier WAN and OSPF labs. The branch subnets and WAN next hops are still present in HQ-R1's routing table.

## HSRP Addressing (VLAN 80)

| Device / purpose | IP address | Notes |
| --- | --- | --- |
| Virtual default gateway | 192.168.80.1 | HSRP group 80 |
| HQ-R1 Gi0/0.80 | 192.168.80.2/24 | Preferred active router, priority 110, preempt enabled |
| HQ-R2 Gi0/0.80 | 192.168.80.3/24 | Standby router under normal operation, priority 100, preempt enabled |

The virtual gateway remained reachable after HQ-R1's VLAN 80 subinterface was disabled and HQ-R2 took over. The exact final client IP configuration and the router roles after the latest recovery still need to be confirmed. HQ-R2 has no configured routes to remote networks.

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
| Internet-Server | 198.51.100.10/24 | Confirmed gateway: 198.51.100.1; DNS enabled |
| HQ-WEB-SERVER | 192.168.70.10/24 | Static NAT to 203.0.113.3; gateway corrected to 192.168.70.1; external HTTP retested successfully. |
| HQ-MGMT-SERVER | 192.168.70.20/24 | Gateway 192.168.70.1; NTP and Syslog destination on HQ-R1 and EDGE-R1; NTP, Syslog and TFTP backup verified on HQ-R1 |
| PAT external address | 203.0.113.2 | EDGE-R1 Gi0/1 |
| Static NAT external address | 203.0.113.3 | Published server address |

The external networks are documentation address ranges used to simulate the internet.

## DHCP Configuration on HQ-R1

| VLAN | Pool | Available address range | Default gateway | DNS address |
| --- | --- | --- | --- | --- |
| 10 | HQ-LAN | 192.168.10.50-254 | 192.168.10.1 | 198.51.100.10 |
| 20 | POS-LAN | 192.168.20.50-254 | 192.168.20.1 | 198.51.100.10 |
| 30 | GUESTS-LAN | 192.168.30.50-254 | 192.168.30.1 | 198.51.100.10 (confirmed on Guest-PC) |
| 40 | IT-LAN | 192.168.40.50-254 | 192.168.40.1 | 198.51.100.10 |

Addresses .1 through .49 are excluded in each of these subnets. The ranges show addresses eligible for DHCP allocation, not necessarily currently available leases. Guest-PC received 192.168.30.50/24 with gateway 192.168.30.1 and DNS server 198.51.100.10. The original configuration contained a separate incomplete GUEST-LAN pool; its removal has not been independently confirmed. DNS is enabled on Internet-Server. The A record resolves correctly; CNAME resolution remains unconfirmed.

## Wireless Infrastructure and Client Addresses

| Device | IPv4 address | Default gateway | VLAN | Assignment |
| --- | --- | --- | --- | --- |
| HQ-WLC | 192.168.40.4/24 | 192.168.40.1 | 40 | Static |
| HQ-LAP | 192.168.40.51/24 | 192.168.40.1 | 40 | DHCP (observed lease) |
| Guest-Laptop (Wireless0) | 192.168.30.52/24 | 192.168.30.1 | 30 | DHCP (observed lease) |

HQ-WLC has a WLAN named CAFE-WLC-TEST mapped to VLAN 30. HQ-SW1 ports Fa0/20 and Fa0/21 are 802.1Q trunks with native VLAN 40 and allowed VLANs 30 and 40. Guest-Laptop was confirmed to be connected to CAFE-WLC-TEST using WPA2-Personal. The device-to-port mapping and AP registration still need to be confirmed. HTTPS access to the WLC returned Server Reset Connection. The laptop uses DNS server 198.51.100.10.

Guest-Laptop also showed IPv6 address `2001:DB8:30:0:201:C7FF:FE00:7257`, link-local address `FE80::201:C7FF:FE00:7257`, and IPv6 default gateway `FE80::1`. This address is consistent with SLAAC; see the IPv6 Client Addressing section below.

## Network Management Devices

| Device | IPv4 address | Default gateway | Assignment / notes |
| --- | --- | --- | --- |
| HQ-NC1 Gi0/0 | 192.168.40.52/24 | 192.168.40.1 | DHCP (observed lease); DNS 198.51.100.10 |
| HQ-SW1 | 192.168.40.2 | Not rechecked | Hostname and IP confirmed in controller inventory; mask and interface not independently checked |

HQ-NC1 Gi0/1 has no configured IPv4 address. The controller inventory also lists 192.168.40.55, but the device identity has not been confirmed. Dynamic addresses can change when leases are renewed.

## IPv6 Router Addressing

| Router | Connection | Interface | IPv6 prefix | Interface address | Link-local address |
| --- | --- | --- | --- | --- | --- |
| HQ-R1 | Employees | Gi0/0.10 | 2001:DB8:10::/64 | 2001:DB8:10::1/64 | FE80::1 |
| HQ-R1 | Guests | Gi0/0.30 | 2001:DB8:30::/64 | 2001:DB8:30::1/64 | FE80::1 |
| HQ-R1 | HQ - Phyllo | Gi0/1 | 2001:DB8:0:1::/64 | 2001:DB8:0:1::1/64 | FE80::1 |
| HQ-R1 | HQ - LGC | Gi0/2 | 2001:DB8:0:2::/64 | 2001:DB8:0:2::1/64 | FE80::5 |
| Phyllo-R1 | HQ - Phyllo | Gi0/0 | 2001:DB8:0:1::/64 | 2001:DB8:0:1::2/64 | FE80::2 |
| Phyllo-R1 | Phyllo LAN | Gi0/1 | 2001:DB8:50::/64 | 2001:DB8:50::1/64 | FE80::1 |
| LGC-R1 | HQ - LGC | Gi0/0 | 2001:DB8:0:2::/64 | 2001:DB8:0:2::2/64 | FE80::6 |
| LGC-R1 | LGC LAN | Gi0/1 | 2001:DB8:60::/64 | 2001:DB8:60::1/64 | FE80::1 |

IPv6 unicast routing is enabled on all three routers. The 2001:DB8::/32 prefix is reserved for documentation.

## IPv6 Client Addressing

| Client | IPv6 address | Link-local address | IPv6 default gateway |
| --- | --- | --- | --- |
| Employee-PC-1 | 2001:DB8:10:0:260:47FF:FE14:8898 | FE80::260:47FF:FE14:8898 | FE80::1 |
| Phyllo-PC1 | 2001:DB8:50:0:20C:CFFF:FE86:80E | FE80::20C:CFFF:FE86:80E | FE80::1 |
| Guest-PC | 2001:DB8:30:0:2E0:B0FF:FE19:3991 | FE80::2E0:B0FF:FE19:3991 | FE80::1 |
| Guest-Laptop | 2001:DB8:30:0:201:C7FF:FE00:7257 | FE80::201:C7FF:FE00:7257 | FE80::1 |

These observed addresses are consistent with SLAAC and modified EUI-64. They are not static reservations. The final IPv6 settings of LGC-PC1 have not been reviewed.

## IPv6 Routing

| Router | Existing IPv6 static default route |
| --- | --- |
| Phyllo-R1 | ::/0 via FE80::1, Gi0/0 |
| LGC-R1 | ::/0 via FE80::5, Gi0/0 |
| HQ-R1 | None shown |

OSPFv3 process 10, area 0, is configured on both WAN links and the Employee, Phyllo and LGC LAN interfaces. The Guest IPv6 LAN is directly connected to HQ-R1 but is not enabled for OSPFv3. Following the OSPFv3 process reset on Phyllo-R1, HQ-R1 learned both branch LAN prefixes dynamically. Employee-PC-1 successfully reached the Phyllo gateway and Phyllo-PC1 after the reset.

## Still to Confirm

- HSRP-PC final IP settings and router roles after the latest failover test.
- Remaining switch management addresses and HQ-SW1 management interface details.
- Wireless AP registration and exact switch-port mapping; identity of 192.168.40.55.
- Branch DHCP operation (including LGC DHCP relay), LGC-PC1 IPv6 settings and final LGC-R1 OSPFv3 routing table.
- Confirm the duplicate Guest DHCP pool was removed.
- Resolve the remaining CNAME lookup issue.
