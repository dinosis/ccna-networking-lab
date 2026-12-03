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
