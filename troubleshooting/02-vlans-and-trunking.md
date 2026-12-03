# VLAN and Trunk Troubleshooting

## Objective

Practice identifying and resolving network connectivity issues caused by incorrect VLAN and switch-port configurations.

## Exercise 1: Incorrect Access VLAN

### Problem

The switch port connected to Employee-PC-2 was reassigned to VLAN 20 instead of VLAN 10. The PC was unable to communicate with the other Employee devices.

### Investigation and Root Cause

I ran `ipconfig` on Employee-PC-2 and it still showed an IP address of `192.168.10.50`, which belonged to the correct Employee subnet.

I then ran:

```
ping 192.168.10.1
ping 192.168.10.51
```

Both pings failed with `Request timed out`. The PC could not reach its intended gateway or another Employee device.

On HQ-SW1, I ran:

```
show vlan brief
show interfaces fastEthernet0/2 switchport
```

The output showed that FastEthernet0/2 was assigned to VLAN 20 (POS) instead of VLAN 10 (Employees). This confirmed that the PC's traffic was being placed in the wrong VLAN despite having a valid IP address for the Employee subnet.

### Solution and Verification

I reassigned the switch port to VLAN 10:

```
enable
configure terminal
interface fastEthernet0/2
switchport access vlan 10
end
```

I ran `show vlan brief` and `show interfaces fastEthernet0/2 switchport` again. Both commands confirmed that FastEthernet0/2 was now assigned to VLAN 10.

From Employee-PC-2, I ran:

```
ping 192.168.10.1
ping 192.168.10.51
```

Both pings were successful, confirming that communication with the Employee network had been restored.

### What I Learned

- A PC can retain a valid IP address from an unexpired DHCP lease even when its switch port is assigned to the wrong VLAN.
- An IP address does not reveal which VLAN a switch port belongs to.
- `show vlan brief` and `show interfaces switchport` help verify the VLAN assignment of a switch port.
- Reassigning the port to the correct VLAN restored connectivity without needing to change the PC's IP configuration.

## Exercise 2: Guest VLAN Missing from Trunk

### Problem

The trunk's allowed VLAN list was changed to include only VLANs 10 and 20. Guest-PC and Guest-Laptop could still communicate with each other, but neither could reach their default gateway at `192.168.30.1`.

### Investigation

POS-PC and the Employee PCs could reach their own gateways. This helped me isolate the issue to VLAN 30.

On HQ-SW1, I ran:

```
show vlan brief
show interfaces gigabitEthernet0/1 switchport
```

The Guest access ports were still assigned to VLAN 30, but only VLANs 10 and 20 were allowed across the trunk.

### Root Cause

VLAN 30 existed on the switch but was missing from the trunk's allowed VLAN list. Guest traffic could be switched locally but could not reach the router.

### Solution

I restored the allowed VLAN list on HQ-SW1:

```
enable
configure terminal
interface gigabitEthernet0/1
switchport trunk allowed vlan 10,20,30
end
```

### Verification

I ran `show interfaces gigabitEthernet0/1 switchport` again and confirmed that VLANs 10, 20 and 30 were allowed. I also ran `show vlan brief` to confirm that the Guest access ports were still assigned correctly.

From Guest-PC and Guest-Laptop, I ran `ping 192.168.30.1`. Both devices received successful replies.

### What I Learned

- Devices in the same VLAN and subnet can communicate locally even if their VLAN is not allowed across the router trunk.
- Removing VLAN 30 from the trunk prevented Guest devices from reaching their gateway and would also prevent them from obtaining new leases from the router's DHCP server.
- `show vlan brief` checks VLANs and access-port assignments, while `show interfaces switchport` can show the trunk's allowed VLANs.
- Testing devices in other VLANs helped me narrow down the problem.

## Exercise 3: Incorrect Router Encapsulation

### Problem

The router subinterface for VLAN 20 was configured with an encapsulation VLAN ID of 25 instead of 20. POS-PC could not reach its default gateway at `192.168.20.1`.

### Investigation

Employee and Guest devices could still reach their own gateways, so the problem appeared to be isolated to VLAN 20.

On HQ-R1, I ran:

```
show ip interface brief
show interfaces gigabitEthernet0/0.20
show running-config
```

GigabitEthernet0/0.20 showed `up/up`, but the detailed interface output and running configuration showed `encapsulation dot1Q 25` instead of 20.

On HQ-SW1, I ran:

```
show vlan brief
show interfaces trunk
```

FastEthernet0/3 was correctly assigned to VLAN 20, and the trunk allowed VLANs 10, 20 and 30.

### Root Cause

The switch was sending traffic with VLAN tag 20, but the router subinterface was configured to accept VLAN tag 25.

### Solution

On HQ-R1, I corrected the encapsulation:

```
enable
configure terminal
interface gigabitEthernet0/0.20
encapsulation dot1Q 20
end
```

### Verification

I ran `show interfaces gigabitEthernet0/0.20` and `show running-config` again. Both showed the correct VLAN ID of 20.

I then ran `ping 192.168.20.1` from POS-PC and received successful replies.

### What I Learned

POS-PC sends untagged traffic to FastEthernet0/3. The switch associates the traffic with VLAN 20 because the port is assigned to that VLAN. When the traffic crosses the trunk, HQ-SW1 adds VLAN tag 20. HQ-R1 uses that tag to identify the correct subinterface.

An interface showing `up/up` does not prove that the encapsulation is correct. Comparing the switch's access-port and trunk configuration with the router's encapsulation helped me identify the mismatch.
