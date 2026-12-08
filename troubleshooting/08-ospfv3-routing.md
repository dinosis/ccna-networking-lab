# OSPFv3 Routing Troubleshooting

## Problem

While reviewing my IPv6 configuration, I found that Employee-PC-1 could reach its default gateway and the LGC branch gateway but could not reach the Phyllo branch gateway or Phyllo-PC1.

| Destination | IPv6 address | Initial result |
| --- | --- | --- |
| HQ gateway | 2001:DB8:10::1 | 4/4 replies |
| LGC gateway | 2001:DB8:60::1 | 4/4 replies |
| Phyllo gateway | 2001:DB8:50::1 | 0/4 replies |
| Phyllo-PC1 | 2001:DB8:50:0:20C:CFFF:FE86:80E | 0/4 replies |

The destination host unreachable messages came from HQ-R1 (2001:DB8:10::1). This helped narrow the issue to routing toward the Phyllo branch.

## Troubleshooting

I reviewed the IPv6 interfaces and OSPFv3 neighbors on the routers:

```text
show ipv6 interface brief
show ipv6 ospf neighbor
```

The relevant interfaces were up/up and the neighbor relationships between HQ-R1 and both branch routers were FULL. I also pinged Phyllo-R1's WAN address from HQ-R1:

```text
ping 2001:DB8:0:1::2
```

The ping returned 5/5 replies, confirming that the directly connected WAN link was working.

I then checked the routing tables using `show ipv6 route`. HQ-R1 had learned the LGC LAN prefix but did not have a route for 2001:DB8:50::/64. Phyllo-R1 had no OSPF-learned routes, although its directly connected routes and static default route were still present.

I reviewed the running configurations and confirmed that OSPFv3 was enabled on the WAN and LAN interfaces of both branches. The LAN interfaces were configured as passive interfaces, which is expected.

I compared the OSPFv3 databases on HQ-R1 and Phyllo-R1:

```text
show ipv6 ospf database
```

On Phyllo-R1, several LSAs had reached an age of 3600 seconds (MaxAge), including its Network LSA, WAN Link LSA and two Intra-Area Prefix LSAs. HQ-R1 did not have any Intra-Area Prefix LSAs originated by Phyllo-R1 (router ID 2.2.2.2).

This suggested a problem with LSA refresh or database synchronization. I could not confirm why the LSAs reached MaxAge, but the expired or missing advertisements explained why the expected routes were not installed.

## Resolution

I restarted OSPFv3 on Phyllo-R1. The command with the process ID was not accepted in Packet Tracer, so I used:

```text
clear ipv6 ospf process
```

The OSPFv3 adjacency with HQ-R1 returned to FULL. Restarting the process temporarily interrupts dynamic routing, but does not require removing the existing OSPFv3 configuration.

## Verification

I ran `show ipv6 route` again. The routing table on Phyllo-R1 increased from 6 to 9 entries and now included the Employee LAN, LGC LAN and HQ-LGC WAN prefixes learned through OSPFv3.

HQ-R1's routing table increased from 10 to 11 entries and now included:

```text
O 2001:DB8:50::/64 [110/2]
  via FE80::2, GigabitEthernet0/1
```

I also checked `show ipv6 ospf database` on Phyllo-R1. Its Network LSA and both Intra-Area Prefix LSAs now showed an age of 241 seconds, and its WAN Link LSA showed an age of 221 seconds.

Finally, I retested from Employee-PC-1:

```text
ping 2001:DB8:50::1
ping 2001:DB8:50:0:20C:CFFF:FE86:80E
```

Both tests succeeded with 4/4 replies and 0% packet loss. No extra static routes or permanent configuration changes were needed.

I later checked LGC-R1 using `show ipv6 route`. Its routing table contained 9 entries and the Phyllo LAN route was present as an OSPF route with metric 3 via FE80::5 on Gi0/0. This confirmed route propagation to the other branch. Direct branch-to-branch connectivity was not tested.

## Lessons Learned

- If one remote network is unreachable, test another remote network and the local gateway to help isolate the problem.
- A FULL OSPF neighbor relationship does not guarantee that all routes have been learned.
- `show ipv6 ospf database` helps investigate link-state advertisements when routes are missing.
- MaxAge LSAs are not used for calculating routes.
- After a repair, verify the routing table and test actual connectivity, not just the neighbor state.
- Restarting the routing process restored connectivity in this lab, but the underlying reason for the expired LSAs was not confirmed.
