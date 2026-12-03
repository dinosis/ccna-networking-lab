# DHCP and Access Control Lists

## Objective

After dividing the network into VLANs, I wanted devices to receive the correct IP settings automatically. I also wanted to prevent Guest devices from accessing the Employee and POS networks.

## DHCP Configuration

I configured a DHCP pool for each of the three VLANs on HQ-R1. I excluded addresses .1 to .49 in each subnet to reserve them for static assignments.

```
configure terminal
ip dhcp excluded-address 192.168.10.1 192.168.10.49
ip dhcp excluded-address 192.168.20.1 192.168.20.49
ip dhcp excluded-address 192.168.30.1 192.168.30.49

ip dhcp pool HQ-LAN
network 192.168.10.0 255.255.255.0
default-router 192.168.10.1
exit

ip dhcp pool POS-LAN
network 192.168.20.0 255.255.255.0
default-router 192.168.20.1
exit

ip dhcp pool GUEST-LAN
network 192.168.30.0 255.255.255.0
default-router 192.168.30.1
end
```

I verified the pools using `show ip dhcp pool` and confirmed the assigned addresses using `show ip dhcp binding`.

## Guest Access Control

I created an extended ACL to prevent Guest devices from accessing the Employee and POS networks while still allowing DHCP and other permitted traffic.

```
configure terminal
ip access-list extended GUEST_FILTER
permit udp any eq 68 any eq 67
deny ip 192.168.30.0 0.0.0.255 192.168.10.0 0.0.0.255
deny ip 192.168.30.0 0.0.0.255 192.168.20.0 0.0.0.255
permit ip 192.168.30.0 0.0.0.255 any
exit

interface gigabitEthernet0/0.30
ip access-group GUEST_FILTER in
end
```

I applied the ACL inbound on the Guest subinterface so traffic coming from VLAN 30 would be checked as it entered the router. The first rule allows DHCP requests, including requests from clients that do not yet have an IP address.

I verified that the ACL was attached using `show ip interface gigabitEthernet0/0.30` and checked its rules using `show access-lists GUEST_FILTER`.

## Verification

- Employee devices received 192.168.10.x addresses.
- The POS device received a 192.168.20.x address.
- The Guest device received a 192.168.30.x address.
- Every device successfully reached its own default gateway.
- Employee and POS devices communicated through inter-VLAN routing.
- Guest-PC-1 could not reach the Employee or POS networks but could still reach 192.168.30.1.
- ACL match counters confirmed that the denied traffic reached GUEST_FILTER.

## Adding VLAN 40

When I later added the IT VLAN, I configured a DHCP pool for the `192.168.40.0/24` network and confirmed that IT-PC received a valid address with the gateway `192.168.40.1`.

I also needed to update `GUEST_FILTER` to prevent Guest devices from accessing the new IT network. Because the general permit rule used sequence number 40, I placed the new deny rule before it:

```
configure terminal
ip access-list extended GUEST_FILTER
35 deny ip 192.168.30.0 0.0.0.255 192.168.40.0 0.0.0.255
end
```

I attempted to ping IT-PC from a Guest device, but the ping failed. Guest devices could still reach their own gateway, confirming that the ACL had not blocked all Guest traffic.

## What I Learned

- Each subnet in this lab needs its own DHCP pool so clients receive the correct network settings.
- ACL rules are checked in order, so a specific deny rule must come before a general permit rule that would otherwise match the traffic.
- The interface and direction of an ACL determine which traffic it checks.
- ACL match counters help confirm that traffic is reaching the correct rule.
- An inbound ACL on the Guest gateway filters traffic entering the router from that VLAN. It does not filter traffic switched directly between devices in the same VLAN.
