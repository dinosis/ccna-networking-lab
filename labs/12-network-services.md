# Network Services

## Objective

Add dedicated servers to the network and learn how devices access services such as HTTP and DNS.

## Server VLAN

I added HQ-WEB-SERVER and HQ-MGMT-SERVER to VLAN 70 (SERVERS). Both servers use static IP addresses so their addresses remain consistent when clients or network devices need to reach them.

| Device | IP address | Subnet mask | Intended gateway |
| --- | --- | --- | --- |
| HQ-WEB-SERVER | 192.168.70.10 | 255.255.255.0 | 192.168.70.1 |
| HQ-MGMT-SERVER | 192.168.70.20 | 255.255.255.0 | 192.168.70.1 |

The server VLAN uses Fa0/8 and Fa0/9 on HQ-SW1. On HQ-R1, the gateway is configured on the VLAN 70 subinterface:

```
interface GigabitEthernet0/0.70
 encapsulation dot1Q 70
 ip address 192.168.70.1 255.255.255.0
exit
```

VLAN 70 is also included in OSPF so the branch routers can learn the server network:

```
router ospf 1
 network 192.168.70.0 0.0.0.255 area 0
exit
```

## HTTP Service

HTTP is enabled on HQ-WEB-SERVER. The server has a private IP address of 192.168.70.10 and is mapped to 203.0.113.3 through static NAT on EDGE-R1.

From Internet-Server, I opened the web browser and entered `http://203.0.113.3`. The web page loaded. I also attempted to ping the same address, but the ping failed as expected because of the inbound ACL.

The NAT configuration and external access tests are documented in [Lab 11 - NAT and PAT](11-nat-and-pat.md).

## DNS and DHCP

HQ-R1 is configured to distribute the simulated Internet-Server address, 198.51.100.10, as the DNS server for the Employee, POS and IT DHCP pools.

```
ip dhcp pool HQ-LAN
 dns-server 198.51.100.10
exit
ip dhcp pool POS-LAN
 dns-server 198.51.100.10
exit
ip dhcp pool IT-LAN
 dns-server 198.51.100.10
exit
```

DHCP can provide a client with a DNS server address in addition to its IP address, subnet mask and default gateway. DNS resolves names into IP addresses. The DNS service and records on Internet-Server still need to be checked and tested.

## Configuration Issues Found During Review

- HQ-WEB-SERVER had a default gateway of 198.168.70.1 instead of 192.168.70.1. The correct gateway is the HQ-R1 subinterface for VLAN 70. The correction and retest are pending.
- The Guest DHCP network is configured under GUESTS-LAN, but its DNS setting was placed in a separate pool named GUEST-LAN. The DNS setting needs to be moved into GUESTS-LAN after confirming the DNS service on Internet-Server.

## Verification

- Confirmed both servers have static IPv4 addresses in VLAN 70.
- Confirmed the VLAN 70 router subinterface and OSPF network statement in the running configuration.
- Previously verified external HTTP access through static NAT.
- Internal HTTP access, DNS name resolution and the configuration corrections still need to be tested.

## What I Learned

- Why servers normally need consistent IP addresses.
- How a separate VLAN can be used to group servers.
- How DHCP can distribute DNS server information to clients.
- How HTTP and DNS serve different purposes.
- Why checking the default gateway and the exact DHCP pool name is important when troubleshooting.
