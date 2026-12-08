# IPv6 Access Control Lists

## Objective

Use an IPv6 ACL to restrict Guest VLAN traffic from reaching the other internal IPv6 networks while allowing access to its own gateway.

## Configuration

On HQ-R1, I configured the following extended IPv6 ACL:

```text
ipv6 access-list GUEST6_FILTER
 permit ipv6 2001:DB8:30::/64 2001:DB8:30::/64
 deny ipv6 2001:DB8:30::/64 2001:DB8::/32
 permit icmp any any
 permit ipv6 2001:DB8:30::/64 any
exit
interface GigabitEthernet0/0.30
 ipv6 traffic-filter GUEST6_FILTER in
```

The first rule permits traffic from the Guest subnet to its own subnet, including the router's global IPv6 gateway address. The second rule blocks guest traffic to the other IPv6 networks in the lab. The third rule permits ICMPv6 traffic that has not already matched an earlier rule, including Neighbor Discovery traffic. The last rule permits remaining traffic sourced from the Guest subnet.

The 2001:DB8::/32 prefix is reserved for documentation and is used here to represent internal networks in the lab.

## Verification

On HQ-R1, I ran:

```text
show ipv6 access-list
show ipv6 interface gigabitEthernet0/0.30
```

The interface was up/up and showed GUEST6_FILTER as the inbound access list. The interface also showed that hosts use stateless autoconfiguration for addresses.

From Guest-PC-1, I tested the following destinations:

```text
ping 2001:DB8:30::1
ping 2001:DB8:10::1
ping 2001:DB8:50::1
ping 2001:DB8:60::1
```

| Destination | Expected | Observed |
| --- | --- | --- |
| Guest gateway | Permit | 4/4 replies |
| Employee gateway | Deny | Destination host unreachable |
| Phyllo gateway | Deny | Destination host unreachable |
| LGC gateway | Deny | Destination host unreachable |

The Guest PC could reach its own gateway but could not reach the other tested internal IPv6 gateways. These results were consistent with the ACL configuration.

I also confirmed that the Phyllo LAN route was present on HQ-R1 and LGC-R1 after the OSPFv3 repair. The lab does not currently have an external IPv6 network or an IPv6 default route on HQ-R1, so external IPv6 access was not tested. The ACL was not tested against every protocol or destination.

## What I Learned

- IPv6 ACLs are applied to an interface using `ipv6 traffic-filter`.
- ACL rules are processed from top to bottom. The first matching rule determines whether a packet is permitted or denied.
- The order of rules matters because the deny rule takes precedence over the later ICMP permit for matching internal traffic.
- ICMPv6 is important for functions such as Neighbor Discovery.
- A failed ping does not always indicate a routing problem. Traffic can be intentionally blocked by an ACL.
