# DHCP and DNS Troubleshooting

## Exercise 1: Incorrect Guest DHCP Pool

### Problem

During a review of HQ-R1's running configuration, I found that the Guest DHCP pool did not include a DNS server.

### Investigation

The pool named GUESTS-LAN contained the correct network and default gateway. Another pool named GUEST-LAN contained the DNS server address but did not have a network statement.

### Root Cause

The DNS setting had been placed in a separate pool with a similar name instead of the pool for VLAN 30.

### Solution

The intended correction was to configure the DNS server in the correct pool and remove the incomplete pool:

```
configure terminal
ip dhcp pool GUESTS-LAN
 dns-server 198.51.100.10
exit
no ip dhcp pool GUEST-LAN
end
```

### Verification

After renewing the Guest-PC's DHCP settings, I ran `ipconfig /all` and confirmed:

- IP address: 192.168.30.50
- Subnet mask: 255.255.255.0
- Default gateway: 192.168.30.1
- DHCP server: 192.168.30.1
- DNS server: 198.51.100.10

The client now had the correct DNS settings. I still need to recheck the router configuration to confirm the incomplete pool was removed.

### What I Learned

A small difference in a DHCP pool name can create a separate pool. Checking the client's settings after renewing its lease helps verify that it is receiving the intended configuration.

## Exercise 2: CNAME Lookup Fails

### Problem

Guest-PC could resolve www.internet.test but could not consistently resolve cafe.internet.test.

### Investigation

I checked the DNS service on Internet-Server. DNS was enabled and the A record for www.internet.test pointed to 198.51.100.10. The CNAME record for cafe.internet.test pointed to www.internet.test.

I ran:

```
nslookup www.internet.test
nslookup cafe.internet.test
```

The first lookup returned 198.51.100.10 from the configured DNS server. The second reported a non-existent domain, followed by inconsistent output that included the address for www.internet.test. The browser also reported that cafe.internet.test could not be resolved.

### Root Cause

Not confirmed. The A record lookup shows that the client can reach the DNS service, but the CNAME resolution is still not working reliably. A Packet Tracer limitation is possible but has not been established.

### Next Steps

Compare both lookups from another VLAN and test the alias again without changing the working A record.

### What I Learned

A working DNS lookup does not prove that every record resolves correctly. Testing individual hostnames helps narrow down DNS problems.
