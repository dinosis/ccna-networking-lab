# DHCP Troubleshooting

## Objective

Practice isolating DHCP problems and understanding how they affect network clients.

## Exercise 1: DHCP Pool Removed

### Problem

The router's DHCP pool was removed using:

```
no ip dhcp pool HQ-LAN
```

Employee-PC-1 was unable to obtain a valid IP address.

### Investigation

I ran `ipconfig /all` on Employee-PC-1. It showed the address `169.254.136.153`, indicating that the PC had assigned itself a link-local (APIPA) address after failing to obtain a DHCP address.

I checked another PC, which still displayed a valid `192.168.10.x` address. This did not prove that DHCP was working because the PC could still be using an unexpired lease.

I forced Employee-PC-1 to request another address by selecting Static and then DHCP. The request failed again.

To test connectivity without relying on DHCP, I configured Employee-PC-1 with a temporary unused static address:

| Setting | Value |
| --- | --- |
| IP address | 192.168.10.50 |
| Subnet mask | 255.255.255.0 |
| Default gateway | 192.168.10.1 |

I successfully pinged `192.168.10.1`. This confirmed that basic connectivity between the PC and router was working and helped isolate the problem to DHCP.

### Root Cause

On HQ-R1, I ran:

```
show ip interface brief
show ip dhcp binding
show ip dhcp pool
```

GigabitEthernet0/0 showed `up/up`, confirming that the router's LAN interface was operational.

No DHCP bindings appeared. I then checked the DHCP pools and found that no pool was configured. This confirmed the root cause.

### Solution

I recreated the DHCP pool using:

```
enable
configure terminal
ip dhcp pool HQ-LAN
network 192.168.10.0 255.255.255.0
default-router 192.168.10.1
end
```

### Verification

I changed Employee-PC-1 back to DHCP and ran `ipconfig /all`. The PC received the valid address `192.168.10.50`.

I pinged the router and another PC to confirm network connectivity. Finally, I ran `show ip dhcp binding` on HQ-R1 and confirmed that the new lease appeared.

### What I Learned

- Existing devices may continue working with unexpired leases when DHCP fails. New devices and devices that need to renew their leases may be affected first.
- On a client configured to use DHCP, a self-assigned `169.254.x.x` address can indicate that it failed to obtain an address from a DHCP server.
- Successful communication using a temporary static address helps isolate a DHCP problem.
- `show ip interface brief` checks interface status, not DHCP status.
- `show ip dhcp pool` displays configured DHCP pools and address availability.
- `show ip dhcp binding` displays addresses currently leased to clients.
