# NAT and PAT

## Objective

Configure NAT on EDGE-R1 to allow internal devices to share an external IP address and make an internal web server accessible from the simulated internet.

## NAT Interface Configuration

The interface facing HQ-R1 is configured as the NAT inside interface. The interface facing ISP-R1 is configured as the NAT outside interface.

```
interface GigabitEthernet0/0
 ip address 172.16.99.2 255.255.255.252
 ip nat inside
exit

interface GigabitEthernet0/1
 ip address 203.0.113.2 255.255.255.248
 ip nat outside
exit
```

## PAT Configuration

I used a standard ACL to identify the internal source addresses eligible for translation.

```
access-list 1 permit 192.168.0.0 0.0.255.255

ip nat inside source list 1 interface GigabitEthernet0/1 overload
```

The overload keyword allows multiple internal devices to share the external IP address of EDGE-R1, 203.0.113.2. PAT can use transport-layer port numbers (or ICMP identifiers) to distinguish translations.

## Static NAT Configuration

I configured a one-to-one mapping between the internal server address and a dedicated external address.

```
ip nat inside source static 192.168.70.10 203.0.113.3
```

This gives the server a consistent external address for incoming connections.

## Inbound Access Control

I configured an extended ACL to allow HTTP traffic to the published server while denying other IP traffic to that external address.

```
ip access-list extended INTERNET_IN
 permit tcp any host 203.0.113.3 eq www
 deny ip any host 203.0.113.3
 permit ip any any
exit

interface GigabitEthernet0/1
 ip access-group INTERNET_IN in
exit
```

The ACL is applied inbound on the outside interface. The HTTP permit comes before the deny rule so that TCP traffic to port 80 is allowed. The final permit allows traffic to other destinations.

This ACL filters traffic destined for the published server address. It is not a general-purpose stateful firewall.

## Verification

I confirmed the NAT interface roles, overload rule, static mapping and inbound ACL in the running configuration.

### PAT Testing

I generated ICMP traffic from two internal PCs by pinging Internet-Server:

```
ping 198.51.100.10
```

On EDGE-R1, I ran:

```
show ip nat translations
show ip nat statistics
```

The translation table showed the following address mappings:

| Inside local | Inside global | Type |
| --- | --- | --- |
| 192.168.20.50 | 203.0.113.2 | PAT (ICMP) |
| 192.168.10.52 | 203.0.113.2 | PAT (ICMP) |
| 192.168.70.10 | 203.0.113.3 | Static NAT |

Both internal PCs were translated to the same external IP address. The ICMP entries had different identifiers, which allowed the router to distinguish the translations.

The NAT statistics showed one static translation, four active dynamic translations and four expired translations. Dynamic entries can expire, which explains why the statistics showed fewer active entries than the earlier translation table.

The translation table confirmed that outgoing ICMP traffic was being translated. The ping reply results still need to be confirmed.

### Static NAT and Inbound ACL Testing

From Internet-Server, I opened the web browser and entered:

```
http://203.0.113.3
```

The internal web page loaded successfully through the static NAT mapping. I then ran:

```
ping 203.0.113.3
```

The ping failed as expected. The inbound ACL permits HTTP traffic to the published address but denies other IP traffic to that address.

These tests showed that the web server could be accessed over HTTP from the simulated internet while ICMP traffic to its published address was blocked. The ACL match counters can also be checked using `show access-lists INTERNET_IN`, but they have not yet been recorded.

## What I Learned

- The difference between NAT inside and NAT outside interfaces.
- How PAT allows multiple devices to share one external IP address.
- How static NAT maps an internal address to a consistent external address.
- How an ACL can restrict which traffic reaches a published server.
- Why the order of ACL rules matters.
