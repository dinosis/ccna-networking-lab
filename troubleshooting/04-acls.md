# ACL Troubleshooting

## Objective

Practice identifying ACL problems and understand how rule order affects network traffic.

## Exercise 1: Missing ACL Permit Rule

### Problem

The final permit rule in `GUEST_FILTER` was removed. Guest-PC and Guest-Laptop could still communicate with each other, but neither could reach HQ-R1 at `192.168.30.1`.

### Investigation

On HQ-R1, I ran:

```
show ip interface gigabitEthernet0/0.30
show access-lists GUEST_FILTER
```

The interface output showed `Inbound access list is GUEST_FILTER`, confirming that the ACL was still attached.

The ACL contained the DHCP permit rule and the two deny rules blocking access to the Employee and POS networks. However, the general permit rule was missing.

### Root Cause

Traffic destined for `192.168.30.1` did not match any of the remaining written rules. It was blocked by the implicit deny at the end of the ACL.

### Solution

I added the missing permit rule on HQ-R1:

```
enable
configure terminal
ip access-list extended GUEST_FILTER
40 permit ip 192.168.30.0 0.0.0.255 any
end
```

### Verification

I ran `show access-lists GUEST_FILTER` and confirmed that sequence 40 appeared after the two deny rules.

Guest-PC and Guest-Laptop could now successfully ping `192.168.30.1`. I also confirmed that they still could not reach the Employee or POS devices.

### What I Learned

- Devices in the same VLAN and subnet can communicate through the switch without their traffic passing through this router ACL.
- Traffic entering GigabitEthernet0/0.30 is checked by the inbound ACL.
- An IP ACL has an implicit deny at the end. Traffic that does not match a written rule is blocked.
- The general permit rule needs to come after the specific deny rules so that Guest devices can reach allowed destinations without accessing restricted networks.

## Exercise 2: ACL Rules in the Wrong Order

### Problem

The general permit rule was placed above the two deny rules in `GUEST_FILTER`.

From the Guest devices, I could ping Employee and POS devices as well as their gateways at `192.168.10.1` and `192.168.20.1`. This traffic should have been blocked.

### Investigation

On HQ-R1, I ran:

```
show access-lists GUEST_FILTER
```

The output showed the following permit rule above both deny rules:

```
15 permit ip 192.168.30.0 0.0.0.255 any
```

### Root Cause

ACL rules are processed from top to bottom. Guest traffic matched sequence 15 before reaching the deny rules, so the router permitted the traffic.

### Solution

I removed sequence 15 and added the permit rule back at sequence 40:

```
enable
configure terminal
ip access-list extended GUEST_FILTER
no 15
40 permit ip 192.168.30.0 0.0.0.255 any
end
```

### Verification

I ran `show access-lists GUEST_FILTER` again. The order was now:

| Sequence | Purpose |
| --- | --- |
| 10 | Permit DHCP traffic |
| 20 | Deny Guest traffic to the Employee subnet |
| 30 | Deny Guest traffic to the POS subnet |
| 40 | Permit remaining Guest traffic |

From Guest-PC and Guest-Laptop, I tested:

```
ping 192.168.10.50
ping 192.168.10.1
ping 192.168.20.50
ping 192.168.20.1
ping 192.168.30.1
```

The Guest devices could no longer reach the Employee and POS devices or gateways. They could still reach their own gateway and each other.

### What I Learned

- The first matching ACL rule determines what happens to the traffic. The router does not continue checking the remaining rules.
- Having the correct deny rules is not enough if a more general permit rule appears before them.
- Sequence numbers help control rule order without recreating the entire ACL.
- Testing both blocked and permitted traffic helps confirm that an ACL is working as intended.
