# Exercise 2: Guest VLAN Trunk Malfunction

The trunk’s allowed VLAN list was altered to include only VLANs 10 and 20, excluding VLAN 30.

Guest-PC and Guest-Laptop could still communicate with each other because both devices were in VLAN 30 and the `192.168.30.0/24` subnet. Their traffic was switched locally and did not need to pass through the router. However, they could not reach their default gateway, `192.168.30.1`.

POS-PC could reach its default gateway, and the Employee PCs could also reach their default gateway. This indicated that VLANs 10 and 20 were still operating correctly and that the problem was isolated to VLAN 30.

On HQ-SW1, I ran:

```text
show vlan brief
```

This confirmed that the Guest ports were still assigned to VLAN 30.

I then ran:

```text
show interfaces gigabitEthernet0/1 switchport
```

The output showed that only VLANs 10 and 20 were allowed across the trunk. This confirmed that VLAN 30 still existed on HQ-SW1 but was missing from the trunk’s allowed VLAN list.

I restored VLAN 30 to the trunk using:

```text
enable
configure terminal
interface gigabitEthernet0/1
switchport trunk allowed vlan 10,20,30
end
```

I ran `show interfaces gigabitEthernet0/1 switchport` again and confirmed that VLANs 10, 20, and 30 were now allowed across the trunk.

I also ran `show vlan brief` and confirmed that the Guest access ports remained correctly assigned to VLAN 30.

Finally, I ran `ping 192.168.30.1` from Guest-PC and Guest-Laptop. Both devices received successful replies, confirming that their connection to the router had been restored.

## Lessons Learned

Devices in the same VLAN and subnet can communicate locally through a switch even when their VLAN is not allowed across the router trunk.

When VLAN 30 was removed from the trunk, Guest devices could still communicate with each other but could not reach their default gateway or obtain new DHCP leases.

VLANs 10 and 20 continued operating because they remained allowed across the trunk. This helped isolate the problem specifically to VLAN 30.

`show vlan brief` verifies that VLANs exist and that access ports are assigned correctly. `show interfaces gigabitEthernet0/1 switchport` displays detailed information about the trunk, including which VLANs are allowed.

Restoring VLAN 30 to the trunk re-established communication between the Guest network and its router gateway.

## Exercise 3: Encapsulation misconfiguration


VLAN 20 was misconfigured with a VLAN ID of 25 instead of 20 on the router subinterface. POS-PC was unable to reach its default gateway at `192.168.20.1`.

However, Employee-PCs on VLAN 10 and Guest devices on VLAN 30 were able to reach their default gateways.

In HQ-R1’s CLI, I ran `show ip interface brief`, which showed that `GigabitEthernet0/0.20` was `up/up`. This indicated that the subinterface was operational, but it did not confirm that the encapsulation VLAN ID was correct.

I then ran `show interfaces gigabitEthernet0/0.20`. A few lines down, the encapsulation VLAN ID was 25 when it should have displayed 20.

I ran `show running-config`, which showed the following configuration under `GigabitEthernet0/0.20`:

```
encapsulation dot1Q 25
```

This also indicated that VLAN 20’s encapsulation was misconfigured.

On HQ-SW1, I ran `show vlan brief`, which showed that `FastEthernet0/3` was correctly assigned to VLAN 20.

I then ran `show interfaces trunk`, which showed that the allowed VLANs were 10, 20, and 30. This indicated that VLAN 20 was allowed across the trunk and that the trunk configuration was not causing the problem.

I reconfigured `GigabitEthernet0/0.20` on HQ-R1:

```
enable
configure terminal
interface gigabitEthernet0/0.20
encapsulation dot1Q 20
end
```

To verify that the encapsulation was the issue, I ran `show interfaces gigabitEthernet0/0.20`, which now displayed an encapsulation VLAN ID of 20.

I then ran `show running-config`, which showed the following correct configuration:

```
interface gigabitEthernet0/0.20
encapsulation dot1Q 20
```

Finally, I ran `ping 192.168.20.1` from POS-PC and received successful replies. This indicated that VLAN 20 was functioning again.

HQ-SW1 could now send POS traffic across the trunk with VLAN tag 20. HQ-R1 received that traffic on `GigabitEthernet0/0.20`, which was configured to accept VLAN tag 20, and the gateway could reply.

## Lessons Learned

I learned how data is transmitted from a PC on a VLAN through its switch port and then to the router.

POS-PC sends untagged traffic to `FastEthernet0/3`. HQ-SW1 associates the traffic with VLAN 20 because `FastEthernet0/3` is configured as a VLAN 20 access port.

When the traffic crosses the trunk, HQ-SW1 adds VLAN tag 20. The router checks that tag and passes the traffic to the subinterface configured with `encapsulation dot1Q 20`. The gateway can then process the traffic and reply.

By testing pings from devices on each VLAN, I could isolate which VLAN was affected. Once I narrowed the problem down to VLAN 20, I investigated its switch and router configuration.

`show ip interface brief` showed that the subinterface was `up/up`, but this did not prove that its encapsulation was correct. `show interfaces gigabitEthernet0/0.20` and `show running-config` revealed that the router expected VLAN tag 25 while the switch was sending VLAN tag 20.

I checked the switch’s access-port and trunk configurations and confirmed that VLAN 20 was assigned to the correct port and allowed across the trunk. Comparing this with the router’s encapsulation configuration revealed the mismatch and provided the clearest clue to the cause of the problem.

## Exercise 4: incorrect DHCP default router

The default router configuration for VLAN 20 was changed to 192.168.20.254.

POS-PC was still able to reach 192.168.20.1. However, it is unable to reach Employee-PCs at 192.168.10.50 and 192.168.10.51 and results in a failed transmission. 

I ran `ipconfig /all` and the default router was 192.168.20.254 instead of 192.168.20.1. As a final check I ran `show running-config` confirming the default gateway was set to 192.168.20.254.

On HQ-R1 I ran:

```
enable
configure terminal
ip dhcp pool POS-LAN
no default-router 192.168.20.254
default-router 192.168.20.1
end
```
I renewed DHCP by selecting static and then again to DHCP in POS-PCs config settings to get the updated default gateway.

To confirm that the default gateway is now correctly configured I once again ran `ipconfig /all` from POS-PC showing that the default gateway is 192.168.20.1. I then ran `ping 192.168.20.1` and `ping 192.168.10.50 which resulted in successful replies. 

The Guest-PCs are still unable to reach POS-PC and Employee-PCs since the GUEST-FILTER ACL is still configured to block traffic.

## Lessons Learned


I learned that even when a default gateway is incorrectly configured, a PC can still send traffic to devices on the same subnet. This traffic is forwarded by the switch and does not need to be routed through the default gateway.

In this exercise, POS-PC could still ping `192.168.20.1` because that address was in the same subnet. Although `192.168.20.1` belongs to the router, POS-PC reached it as a local destination rather than using its configured default gateway.

When a PC is trying to reach a device on a different subnet, it must have the correct default gateway. The traffic is sent to the router, which forwards it to the intended subnet. Since POS-PC had the incorrect gateway of `192.168.20.254`, it could not reach the Employee-PCs until the gateway was corrected.

## Exercise 5: Missing ACL Permit Rule

The `GUEST_FILTER` ACL for the Guest VLAN was altered, and the permit rule for any remaining destinations was removed. Because of this, the Guest devices could not reach the router or other routed destinations unless the traffic was permitted by an earlier rule, such as DHCP.

Guest-PC was still able to reach Guest-Laptop because they are in the same subnet. However, Guest-PC and Guest-Laptop could not reach HQ-R1 at `192.168.30.1`.

I ran:

```
show ip interface gigabitEthernet0/0.30
```

The output showed:

```
Inbound access list is GUEST_FILTER
```

This confirmed that the ACL was still attached to the Guest subinterface.

I then ran:

```
show access-lists GUEST_FILTER
```

I could see the DHCP permit rule and two rules denying traffic from `192.168.30.0/24` to the Employee and POS subnets. These deny rules were correct because the Guest subnet should remain separated from the other two subnets.

However, there was no final rule permitting Guest traffic to other destinations. Since no permit rule matched traffic going to `192.168.30.1`, it reached the implicit deny at the end of the ACL and was blocked.

I added the missing ACL rule on HQ-R1:

```
enable
configure terminal
ip access-list extended GUEST_FILTER
40 permit ip 192.168.30.0 0.0.0.255 any
end
```

To confirm the rule was added, I ran:

```
show access-lists GUEST_FILTER
```

The new permit rule appeared at the bottom of the written list, after the two deny rules. This meant that Guest traffic not blocked by an earlier rule would be permitted before reaching the implicit deny.

I ran `ping 192.168.30.1` from Guest-PC and Guest-Laptop. Both devices successfully reached the router.

I also confirmed that Guest devices still could not reach the Employee or POS devices. This showed that the two deny rules were still working correctly.

## Lessons Learned

Although devices on the same subnet can communicate with each other, that does not mean they can reach the router or the rest of the network. Guest-PC and Guest-Laptop could communicate through the switch without their traffic being checked by the router’s ACL.

When Guest traffic needed to reach the router, it entered `GigabitEthernet0/0.30` and was checked by `GUEST_FILTER`.

I learned that every ACL has an implicit deny rule at the end, even though it does not appear under `show access-lists`. If traffic does not match any of the written permit or deny rules, the implicit deny blocks it.

ACL rules are processed from top to bottom, and the first matching rule decides what happens to the traffic. Guest traffic going to the Employee or POS subnet matches one of the deny rules and is blocked. Traffic going to `192.168.30.1` does not match those deny rules, so it continues to sequence 40 and is permitted.

The general permit rule must be placed after the two deny rules. If it were placed before them, Guest traffic would match the permit first and would be allowed to reach the Employee and POS subnets.

## Exercise 6: ACL Rules in the Wrong Order

The ACL rules were configured in the wrong order. The permit rule allowing traffic from `192.168.30.0/24` to any destination was placed above the two deny rules that prevent Guest traffic from reaching the Employee and POS subnets.

I was able to ping PCs on the Employee and POS VLANs from the Guest devices. I could also reach the default gateways for those VLANs at `192.168.10.1` and `192.168.20.1`.

The Guest subnet should not be able to reach the Employee or POS subnets, so this showed that the ACL was not filtering the traffic correctly.

I ran:

```
show access-lists GUEST_FILTER
```

The output showed that this permit rule was above the two deny rules:

```
15 permit ip 192.168.30.0 0.0.0.255 any
```

The deny rules below it were supposed to block traffic from `192.168.30.0/24` to `192.168.10.0/24` and `192.168.20.0/24`.

Since ACLs are processed from top to bottom, Guest traffic matched the permit rule first. Once the traffic matched this rule, the router stopped checking the ACL and never reached the two deny rules. This allowed the Guest devices to reach the other subnets.

I reconfigured the ACL on HQ-R1:

```
enable
configure terminal
ip access-list extended GUEST_FILTER
no 15
40 permit ip 192.168.30.0 0.0.0.255 any
end
```

I then ran:

```
show access-lists GUEST_FILTER
```

The permit rule now appeared as the fourth rule. The DHCP permit was first, followed by the two deny rules, and then the general permit rule.

The order was now:

```
10 permit DHCP traffic
20 deny Guest traffic to the Employee subnet
30 deny Guest traffic to the POS subnet
40 permit remaining Guest traffic
```

I tested the configuration from Guest-PC and Guest-Laptop by pinging:

```
ping 192.168.10.50
ping 192.168.10.1
ping 192.168.20.50
ping 192.168.20.1
ping 192.168.30.1
```

I also tested communication between Guest-PC and Guest-Laptop.

The Guest devices could no longer reach devices or gateways in the Employee and POS subnets. However, they could still reach each other and their own default gateway at `192.168.30.1`.

This confirmed that the ACL was working correctly again.

## Lessons Learned

I learned that ACL rules are processed from top to bottom. The first rule that matches the traffic is used, and the router skips every rule that follows it.

In this exercise, Guest traffic was permitted to reach the Employee and POS subnets even though deny rules were in place. This happened because the general permit rule appeared before the two deny rules. The traffic matched the permit rule first, so the deny rules were never checked.

After moving the permit rule below the two deny rules, traffic going to the Employee or POS subnet matched the correct deny rule and was dropped by the router.

Guest traffic going to other allowed destinations did not match the two deny rules, so it continued to the general permit rule and was allowed. This is why the Guest devices could still reach their own gateway while remaining separated from the Employee and POS subnets.

## Passive WAN Interface

The WAN interface on Phyllo-R1 was accidentally made passive.

Phyllo-PC was able to reach its default gateway at `192.168.50.1`.

Phyllo-R1 was also able to ping HQ-R1’s WAN interface at `10.0.0.1` from its own directly connected WAN interface at `10.0.0.2`.

However, Phyllo-PC was unable to successfully ping the HQ VLAN 10 gateway at `192.168.10.1`.

Since the static routes were removed and the network now uses OSPF, these ping results suggested an issue with OSPF. The local gateway and directly connected WAN interface were still reachable, showing that the LAN, WAN connection, and interface IP addresses were working.

I ran `show ip interface brief` and confirmed that `GigabitEthernet0/0` was still `up/up`.

I then ran:

```
show ip ospf interface gigabitEthernet0/0
```

The output displayed `No Hellos (Passive interface)`, showing that the WAN interface was configured as passive.

I also ran `show ip ospf neighbor`, which returned no results. This confirmed that Phyllo-R1 had no OSPF neighbor relationship with HQ-R1.

I ran `show ip route ospf`, which also returned no results, confirming that Phyllo-R1 had not learned any remote routes through OSPF.

On Phyllo-R1, I restored OSPF communication using:

```
configure terminal
router ospf 1
no passive-interface gigabitEthernet0/0
end
```

I reran the verification commands. `show ip ospf neighbor` now displayed HQ-R1’s router ID of `1.1.1.1` in the `FULL` state.

`show ip route ospf` displayed the remote networks learned through OSPF.

The interface output no longer displayed `No Hellos`. It instead showed a Hello interval of 10 seconds, indicating that OSPF Hello messages were active on the WAN interface again.

Lastly, I repeated the original ping tests. Phyllo-PC could still reach its local gateway, Phyllo-R1 could reach `10.0.0.1`, and Phyllo-PC could now successfully reach the VLAN 10 gateway at `192.168.10.1`.

## Lessons Learned

A directly connected WAN interface can still send regular IP traffic even when it is configured as passive in OSPF. Making an interface passive does not shut down the interface or block normal traffic.

However, a passive interface does not send OSPF Hello messages. When the WAN interface was made passive, Phyllo-R1 and HQ-R1 could no longer maintain their OSPF neighbor relationship. As a result, Phyllo-R1 stopped learning routes to the remote networks.

A passive setting is useful on LAN interfaces where we want to advertise the LAN but do not want to form OSPF neighbor relationships with devices inside it. The WAN interface between two OSPF routers must remain non-passive so the routers can exchange Hello messages and routing information.

## Missing LAN Advertisement

Phyllo-R1 was configured to stop advertising its `192.168.50.0/24` LAN through OSPF.

Phyllo-PC was unable to reach PCs on VLAN 10, with the ping results returning `Request timed out`.

The timeout did not prove exactly where the traffic failed, but Phyllo-R1 still had OSPF routes toward the other VLANs. This suggested that the request could be sent toward HQ but there might be no return route back to Phyllo-PC.

On Phyllo-R1, I ran:

```
show ip ospf neighbor
show ip route ospf
```

`show ip ospf neighbor` showed HQ-R1’s router ID of `1.1.1.1` in the `FULL` state. This confirmed that the OSPF neighbor relationship across the WAN was still working.

`show ip route ospf` showed that Phyllo-R1 had learned routes to the other networks. This meant Phyllo-R1 still knew where to send traffic toward HQ and LGC.

Next, I ran `show ip route ospf` on HQ-R1. It showed the `192.168.60.0/24` LGC network, but it did not show the `192.168.50.0/24` Phyllo network.

This confirmed that HQ-R1 did not have a route back to Phyllo-PC. The ping request could travel toward VLAN 10, but HQ-R1 could not route the reply back to `192.168.50.0/24`.

As a final check, I ran:

```
show ip ospf interface brief
```

On Phyllo-R1, it showed the WAN interface with the address `10.0.0.2`, but the LAN interface with `192.168.50.1` was missing. This indicated that the Phyllo LAN interface was not participating in OSPF.

I restored the LAN advertisement using:

```
configure terminal
router ospf 1
network 192.168.50.0 0.0.0.255 area 0
end
```

I reran `show ip ospf interface brief`, which now displayed the LAN interface with the address `192.168.50.1`.

I also ran `show ip protocols`. Under `Routing for Networks`, it now displayed:

```
192.168.50.0 0.0.0.255 area 0
```

On HQ-R1, `show ip route ospf` now displayed both the `192.168.50.0/24` Phyllo network and the `192.168.60.0/24` LGC network.

Finally, I successfully pinged the VLAN 10 default gateway from Phyllo-PC, confirming that the configuration was repaired.

## Lessons Learned

Removing a LAN from OSPF does not necessarily break the WAN neighbor relationship. Phyllo-R1 and HQ-R1 remained in the `FULL` state because their OSPF relationship was formed through the WAN interfaces.

A `FULL` neighbor state does not prove that every LAN is being advertised. Phyllo-R1 still learned routes to the other networks, but HQ-R1 did not know how to return traffic to `192.168.50.0/24`.

For devices on different LANs to communicate, routes must exist in both directions. The router must include its LAN interface in OSPF so that the connected LAN can be advertised to the other routers.

The LAN interface can remain passive because it does not need to form OSPF neighbor relationships with PCs. As long as it is included in OSPF, its network can still be advertised through the WAN neighbor.
