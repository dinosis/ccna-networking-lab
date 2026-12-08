# IPv6 Addressing and SLAAC

## Objective

Learn how IPv6 addressing works alongside IPv4, configure IPv6 on router interfaces and verify that clients can obtain an IPv6 address automatically using SLAAC.

## Router Configuration

I enabled IPv6 routing on HQ-R1, Phyllo-R1 and LGC-R1 using:

```text
ipv6 unicast-routing
```

I configured global and link-local IPv6 addresses on the LAN and WAN interfaces. For example, on HQ-R1:

```text
interface GigabitEthernet0/0.10
 ipv6 address FE80::1 link-local
 ipv6 address 2001:DB8:10::1/64
interface GigabitEthernet0/0.30
 ipv6 address FE80::1 link-local
 ipv6 address 2001:DB8:30::1/64
interface GigabitEthernet0/1
 ipv6 address FE80::1 link-local
 ipv6 address 2001:DB8:0:1::1/64
interface GigabitEthernet0/2
 ipv6 address FE80::5 link-local
 ipv6 address 2001:DB8:0:2::1/64
```

| Router | Interface | IPv6 address | Link-local address |
| --- | --- | --- | --- |
| HQ-R1 | Gi0/0.10 | 2001:DB8:10::1/64 | FE80::1 |
| HQ-R1 | Gi0/0.30 | 2001:DB8:30::1/64 | FE80::1 |
| HQ-R1 | Gi0/1 | 2001:DB8:0:1::1/64 | FE80::1 |
| HQ-R1 | Gi0/2 | 2001:DB8:0:2::1/64 | FE80::5 |
| Phyllo-R1 | Gi0/0 | 2001:DB8:0:1::2/64 | FE80::2 |
| Phyllo-R1 | Gi0/1 | 2001:DB8:50::1/64 | FE80::1 |
| LGC-R1 | Gi0/0 | 2001:DB8:0:2::2/64 | FE80::6 |
| LGC-R1 | Gi0/1 | 2001:DB8:60::1/64 | FE80::1 |

I ran `show ipv6 interface brief` and confirmed that these interfaces were up/up. The prefix 2001:DB8::/32 is reserved for documentation and is used here for the simulated network.

## Client Addressing and SLAAC

I ran `ipconfig /all` on the clients and reviewed their IPv4 and IPv6 configurations.

| Client | IPv4 address | IPv6 address | IPv6 gateway |
| --- | --- | --- | --- |
| Employee-PC-1 | 192.168.10.52 | 2001:DB8:10:0:260:47FF:FE14:8898 | FE80::1 |
| Phyllo-PC1 | 192.168.50.50 | 2001:DB8:50:0:20C:CFFF:FE86:80E | FE80::1 |
| Guest-PC | 192.168.30.50 | 2001:DB8:30:0:2E0:B0FF:FE19:3991 | FE80::1 |
| Guest-Laptop | 192.168.30.52 | 2001:DB8:30:0:201:C7FF:FE00:7257 | FE80::1 |

The IPv6 addresses match the local /64 prefixes and modified EUI-64 interface IDs, which is consistent with SLAAC. With SLAAC, a router advertises the network prefix through Router Advertisements and a client can form its own IPv6 address without a DHCPv6 server. The clients also show a link-local IPv6 default gateway. Their IPv4 addresses were assigned using DHCP.

## Testing

From Employee-PC-1, I tested:

```text
ping 2001:DB8:10::1
ping 2001:DB8:50::1
ping 2001:DB8:60::1
ping 2001:DB8:50:0:20C:CFFF:FE86:80E
```

The local gateway and LGC gateway responded with 0% packet loss. The Phyllo tests initially failed due to a missing IPv6 route on HQ-R1. After troubleshooting OSPFv3, both Phyllo tests succeeded with 0% packet loss. The troubleshooting steps are documented [here](../troubleshooting/08-ospfv3-routing.md).

## What I Learned

- IPv4 and IPv6 can operate on the same interface (dual stack).
- SLAAC allows clients to form IPv6 addresses using an advertised prefix.
- Link-local addresses only need to be unique on their own link, so separate router interfaces can use FE80::1.
- A valid IPv6 address and a reachable local gateway do not guarantee connectivity to a remote network.
- IPv6 internet connectivity was not tested in this lab.
