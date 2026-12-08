# OSPFv3

## Objective

Configure OSPFv3 to exchange IPv6 routing information between HQ-R1 and the two branch routers. Verify neighbor relationships, learned routes and connectivity between networks.

## OSPFv3 Configuration

IPv6 routing was already enabled and the interfaces had IPv6 addresses configured as shown in [Lab 17](17-ipv6-and-slaac.md).

I used OSPFv3 process 10 and area 0 on all three routers. The following are the relevant parts of the running configurations.

### HQ-R1

```text
ipv6 router ospf 10
 router-id 1.1.1.1
 log-adjacency-changes
 passive-interface GigabitEthernet0/0.10
exit
interface GigabitEthernet0/0.10
 ipv6 ospf 10 area 0
interface GigabitEthernet0/1
 ipv6 ospf 10 area 0
interface GigabitEthernet0/2
 ipv6 ospf 10 area 0
```

### Phyllo-R1

```text
ipv6 router ospf 10
 router-id 2.2.2.2
 log-adjacency-changes
 passive-interface GigabitEthernet0/1
exit
interface GigabitEthernet0/0
 ipv6 ospf 10 area 0
interface GigabitEthernet0/1
 ipv6 ospf 10 area 0
```

### LGC-R1

```text
ipv6 router ospf 10
 router-id 3.3.3.3
 log-adjacency-changes
 passive-interface GigabitEthernet0/1
exit
interface GigabitEthernet0/0
 ipv6 ospf 10 area 0
interface GigabitEthernet0/1
 ipv6 ospf 10 area 0
```

The LAN interfaces participating in OSPFv3 are passive so they can advertise their prefixes without forming neighbor relationships with clients. The Guest VLAN is configured with IPv6 but is not enabled for OSPFv3 in this configuration.

Both branch routers also have existing IPv6 static default routes toward HQ-R1:

```text
! Phyllo-R1
ipv6 route ::/0 GigabitEthernet0/0 FE80::1
! LGC-R1
ipv6 route ::/0 GigabitEthernet0/0 FE80::5
```

These routes were left in place. HQ-R1 has no IPv6 default route in the reviewed routing table.

## Verification

I used the following commands:

```text
show ipv6 ospf neighbor
show ipv6 route
show ipv6 ospf database
```

HQ-R1 formed FULL/DR neighbor relationships with Phyllo-R1 (2.2.2.2) on Gi0/1 and LGC-R1 (3.3.3.3) on Gi0/2. Both branches showed HQ-R1 as FULL/BDR.

During testing, I found that Phyllo-R1 was not learning any OSPFv3 routes and HQ-R1 was missing the Phyllo LAN route. I compared the link-state databases and found several Phyllo LSAs at MaxAge (3600 seconds). I restarted the OSPFv3 process on Phyllo-R1 using `clear ipv6 ospf process` and verified that the routes returned. See [the troubleshooting exercise](../troubleshooting/08-ospfv3-routing.md) for the full process.

HQ-R1's routing table after the repair showed:

```text
O 2001:DB8:50::/64 [110/2]
  via FE80::2, GigabitEthernet0/1
O 2001:DB8:60::/64 [110/2]
  via FE80::6, GigabitEthernet0/2
```

Phyllo-R1 learned the following routes via FE80::1 on Gi0/0:

| Prefix | Administrative distance / metric |
| --- | --- |
| 2001:DB8:0:2::/64 | 110/3 |
| 2001:DB8:10::/64 | 110/2 |
| 2001:DB8:60::/64 | 110/3 |

## Connectivity Testing

From Employee-PC-1, I confirmed that the HQ gateway and LGC LAN gateway were reachable. After the OSPFv3 reset, I retested the Phyllo gateway and Phyllo-PC1. Both returned four replies with 0% packet loss.

I also checked LGC-R1's routing table after the reset. It contained 9 entries, including the following OSPFv3 route:

```text
O 2001:DB8:50::/64 [110/3]
  via FE80::5, GigabitEthernet0/0
```

This confirmed that LGC-R1 learned the Phyllo LAN prefix through HQ-R1. Direct branch-to-branch connectivity was not tested.

## What I Learned

- OSPFv3 can exchange IPv6 prefixes using an interface-based configuration.
- OSPFv3 still uses 32-bit router IDs, even when routing IPv6.
- The next hop of an OSPFv3 route can be a link-local address.
- Passive interfaces can advertise prefixes without forming adjacencies.
- A FULL neighbor state does not guarantee that every expected route is installed.
- The neighbor table, link-state database and routing table each provide different troubleshooting information.
