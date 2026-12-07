# Internet Connectivity and Default Routing

## Objective

Extend the existing network to a simulated internet connection using an edge router and an ISP router. Practice default routes and static route summarization.

## Network Plan

I added EDGE-R1, ISP-R1 and an Internet-Server to the network.

| Connection | Subnet | Interface addresses |
| --- | --- | --- |
| HQ-R1 to EDGE-R1 | 172.16.99.0/30 | HQ-R1 Gi0/0.99: 172.16.99.1, EDGE-R1 Gi0/0: 172.16.99.2 |
| EDGE-R1 to ISP-R1 | 203.0.113.0/29 | EDGE-R1 Gi0/1: 203.0.113.2, ISP-R1 Gi0/0: 203.0.113.1 |
| ISP-R1 to Internet-Server | 198.51.100.0/24 | ISP-R1 Gi0/1: 198.51.100.1, Internet-Server: 198.51.100.10 |

The HQ and edge routers communicate through VLAN 99 on HQ-SW1. The edge router connects to the switch on Fa0/7, which is assigned to VLAN 99 (EDGE-TRANSIT).

The external networks use addresses reserved for documentation and examples to represent the internet in this simulation.

## Static Routing

HQ-R1 has a default route pointing toward EDGE-R1:

```
ip route 0.0.0.0 0.0.0.0 172.16.99.2
```

EDGE-R1 has a default route pointing toward ISP-R1:

```
ip route 0.0.0.0 0.0.0.0 203.0.113.1
```

EDGE-R1 also has a summary route pointing back toward HQ-R1:

```
ip route 192.168.0.0 255.255.0.0 172.16.99.1
```

This allows the edge router to reach the internal 192.168.x.x networks without needing a separate static route for each subnet.

HQ-R1 still learns the Phyllo and LGC networks through OSPF. EDGE-R1 uses static routing.

## Internet Server Configuration

| Setting | Value |
| --- | --- |
| IP address | 198.51.100.10 |
| Subnet mask | 255.255.255.0 |
| Default gateway | 198.51.100.1 |

ISP-R1 has directly connected routes to the external transit network and the Internet-Server network. It does not have a route back to the internal private networks. NAT on EDGE-R1 is covered in [Lab 11](11-nat-and-pat.md).

## Verification

I reviewed the router interfaces and routing tables using:

```
show ip interface brief
show ip route
```

The relevant interfaces were up/up. HQ-R1 and EDGE-R1 both had their static default routes installed, and EDGE-R1 had the summary route back toward the internal networks.

I generated traffic from the Employee and POS networks by pinging the simulated Internet-Server:

```
ping 198.51.100.10
```

On EDGE-R1, the NAT translation table showed ICMP translations from 192.168.10.52 and 192.168.20.50 to the Internet-Server. Both internal addresses were translated to 203.0.113.2.

From Internet-Server, I also opened http://203.0.113.3 in the web browser and successfully reached the internal web server through static NAT. This confirmed connectivity for the HTTP test between the external and internal networks.

The outbound ping reply results and the branch routers' default routes still need to be confirmed. See [Lab 11](11-nat-and-pat.md) for the NAT and ACL verification.

## What I Learned

- How a default route is used when there is no more specific route to a destination.
- How static routing can be used alongside OSPF.
- How a summary route can cover multiple internal networks.
- How an edge router connects an internal network to an external network.
- Why routing and NAT both matter for connectivity to the simulated internet.
