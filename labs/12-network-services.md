# Network Services

## Objective

Add dedicated servers to the network and learn how devices access services such as HTTP and DNS.

## Server VLAN

I added HQ-WEB-SERVER and HQ-MGMT-SERVER to VLAN 70 (SERVERS). Both servers use static IP addresses so their addresses remain consistent when clients or network devices need to reach them.

| Device | IP address | Subnet mask | Default gateway |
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

DHCP can provide a client with a DNS server address in addition to its IP address, subnet mask and default gateway. DNS resolves names into IP addresses. DNS is enabled on Internet-Server. I checked the following records:

| Name | Type | Value |
| --- | --- | --- |
| www.internet.test | A | 198.51.100.10 |
| cafe.internet.test | CNAME | www.internet.test |

An A record maps a hostname to an IPv4 address. A CNAME record points a hostname to another hostname.

After reviewing the Guest DHCP configuration, I renewed the client's DHCP settings. Guest-PC received the DNS server address 198.51.100.10. The intended correction was to add the DNS setting to GUESTS-LAN and remove the incomplete GUEST-LAN pool. The current client settings are confirmed, but I have not rechecked the router's pool list.

## Configuration Issues Found During Review

- HQ-WEB-SERVER had a default gateway of 198.168.70.1 instead of 192.168.70.1. The correct gateway is the HQ-R1 subinterface for VLAN 70. I corrected the gateway and repeated the external HTTP test successfully. The external ping was still blocked as expected.
- The Guest DHCP network is configured under GUESTS-LAN, but its DNS setting was placed in a separate pool named GUEST-LAN. The client now receives the correct DNS address. See the [DHCP and DNS troubleshooting notes](../troubleshooting/06-dns-and-dhcp.md).

## Verification

- Confirmed both servers have static IPv4 addresses in VLAN 70.
- Confirmed the VLAN 70 router subinterface and OSPF network statement in the running configuration.
- Verified external HTTP access through static NAT after correcting the web server gateway.
- Confirmed Guest-PC received 192.168.30.50/24, gateway 192.168.30.1 and DNS server 198.51.100.10 through DHCP.
- Ran `nslookup www.internet.test` from Guest-PC and received 198.51.100.10 from the DNS server.
- Ran `nslookup cafe.internet.test`. The output was inconsistent and the browser reported that the hostname could not be resolved. The CNAME record is configured but successful resolution is not confirmed.
- Internal HTTP access has not been separately verified.

## What I Learned

- Why servers normally need consistent IP addresses.
- How a separate VLAN can be used to group servers.
- How DHCP can distribute DNS server information to clients.
- How HTTP and DNS serve different purposes.
- Why checking the default gateway and the exact DHCP pool name is important when troubleshooting.
