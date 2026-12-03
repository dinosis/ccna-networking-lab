# Adding a Second Switch and Using CDP and LLDP

## Objective

Expand the network by adding a second switch, extend the existing VLANs across both switches and use CDP and LLDP to identify connected devices.

## Configuration

HQ-SW2 was added to expand the number of available switch ports. `GigabitEthernet0/1` on HQ-SW2 was connected to `GigabitEthernet0/2` on HQ-SW1.

I used CDP to confirm that both switches could identify each other and to verify the local and remote ports used by the connection.

Next, I extended VLANs 10, 20, 30, and 40 to HQ-SW2. I created the four VLANs on HQ-SW2 and gave them the same names used on HQ-SW1.

I configured `GigabitEthernet0/2` on HQ-SW1 and `GigabitEthernet0/1` on HQ-SW2 as trunk ports. I allowed VLANs 10, 20, 30, and 40 because each required VLAN must be allowed on both ends of the trunk for its traffic to cross between the switches.

## Verification

I verified the trunk by running `show interfaces trunk` on both switches. The output showed that VLANs 10, 20, 30, and 40 were allowed and active. I also used `show vlan brief` to confirm that all four VLANs existed and were active on both switches.

Next, I connected Employee-PC-3 to `FastEthernet0/1` on HQ-SW2. I configured the port as an access port in VLAN 10 and changed Employee-PC-3 to DHCP.

After Employee-PC-3 received a valid `192.168.10.x` address, I ran:

```
ping 192.168.10.1
ping 192.168.10.53
ping 192.168.10.54
```

The pings were successful, proving that VLAN 10 traffic could cross the trunk between HQ-SW2 and HQ-SW1.

Finally, I enabled LLDP on both switches and ran `show lldp neighbors`. The output identified the neighboring switches and the same local and remote ports found using CDP.

## What I Learned

VLANs must exist on every switch that needs to carry them, and the required VLANs must also be allowed across the trunk connecting the switches.

CDP and LLDP can both identify directly connected networking devices and their local and remote ports. CDP is Cisco-proprietary, while LLDP is an open standard that can work with devices from different manufacturers.
