# Network Services Troubleshooting

## Exercise 1: Incorrect Web Server Gateway

### Problem

While reviewing HQ-WEB-SERVER, I noticed that the static default gateway was set to 198.168.70.1.

### Investigation

The server's IP address was 192.168.70.10/24. I compared its IP configuration with the VLAN 70 subinterface on HQ-R1, which uses 192.168.70.1.

### Root Cause

The first octet of the default gateway was incorrect. The configured gateway was outside the server's local subnet. I did not establish that this typo had caused an actual connectivity failure before correcting it.

### Solution

I changed the server's default gateway to 192.168.70.1.

### Verification

From Internet-Server, I opened `http://203.0.113.3` and confirmed that the web page still loaded. I also pinged the same address and confirmed that ICMP traffic was still blocked by the inbound ACL as expected.

### What I Learned

A static IP configuration should be checked against the actual subnet and router interface. Even when a service appears to work in a simulation, a configuration error should be corrected and retested.

## Exercise 2: NTP Clock Initially Unsynchronized

### Problem

HQ-R1 was configured to use HQ-MGMT-SERVER for NTP, but its clock initially showed stratum 16 and an unsynchronized status.

### Investigation

I checked the NTP configuration and ran:

```
ping 192.168.70.20
show ntp associations
show ntp status
show clock
```

Initially the NTP association showed .INIT. and reach 0. The ping to the management server later succeeded (5/5). On the management server, NTP was enabled and authentication was disabled.

A later association output showed the server as the selected system peer (*) with server stratum 1 and reach 16. However, `show ntp status` was still reporting an unsynchronized clock.

### Root Cause

The results suggest an initial synchronization delay. I did not identify a configuration fault or prove why the delay occurred.

### Solution and Verification

After allowing more simulated time, I checked `show ntp status` twice. Both outputs showed:

```
Clock is synchronized, stratum 2, reference is 192.168.70.20
```

The loopfilter state was CTRL and the clock offset was 0.00 msec. The last update was recent. No NTP configuration change was needed for the observed recovery.

### What I Learned

A successful ping confirms IP connectivity, not NTP synchronization. A selected NTP peer is also not enough by itself to confirm that the local clock is synchronized. Checking the association and clock status together gives a clearer picture of what is happening.
