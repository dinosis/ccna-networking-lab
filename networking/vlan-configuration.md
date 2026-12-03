# VLAN Segmentation and Inter-VLAN Routing

## Objective

The original network placed the Employee, POS, and Guest devices on the same LAN. I divided the network into three VLANs to separate the devices by their purpose.

Router-on-a-stick was configured to provide each VLAN with a gateway and inter-VLAN routing. Separate DHCP pools were configured, and an access control list was added to prevent the Guest VLAN from accessing the Employee and POS networks.

## VLAN Plan

| VLAN | Name | Subnet | Gateway | Switch Ports |
|---|---|---|---|---|
| 10 | Employees | 192.168.10.0/24 | 192.168.10.1 | Fa0/1–Fa0/2 |
| 20 | POS | 192.168.20.0/24 | 192.168.20.1 | Fa0/3 |
| 30 | Guests | 192.168.30.0/24 | 192.168.30.1 | Fa0/4 |

## Switch Configuration

I created and named three VLANs on HQ-SW1:

```text
vlan 10
name EMPLOYEES
exit

vlan 20
name POS
exit

vlan 30
name GUESTS
exit
```

I assigned each PC-facing port to the appropriate VLAN:

```text
interface range fastEthernet0/1 - 2
switchport mode access
switchport access vlan 10
exit

interface fastEthernet0/3
switchport mode access
switchport access vlan 20
exit

interface fastEthernet0/4
switchport mode access
switchport access vlan 30
exit
```

I configured the connection between HQ-SW1 and HQ-R1 as a trunk:

```text
interface gigabitEthernet0/1
switchport mode trunk
switchport trunk allowed vlan 10,20,30
no shutdown
```

I verified the configuration using `show vlan brief` and `show interfaces trunk`.

## Router Configuration

I removed the IP address from the physical router interface because the VLAN gateways would be assigned to subinterfaces:

```text
interface gigabitEthernet0/0
no ip address
no shutdown
exit
```

I created one subinterface and gateway for each VLAN:

```text
interface gigabitEthernet0/0.10
encapsulation dot1Q 10
ip address 192.168.10.1 255.255.255.0
exit

interface gigabitEthernet0/0.20
encapsulation dot1Q 20
ip address 192.168.20.1 255.255.255.0
exit

interface gigabitEthernet0/0.30
encapsulation dot1Q 30
ip address 192.168.30.1 255.255.255.0
exit
```

I verified the subinterfaces using `show ip interface brief` and `show ip route`.

## DHCP Configuration

```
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
exit```

I verified the pools using show ip dhcp pool and confirmed the assigned addresses using show ip dhcp binding.

## Guest access control

I created an extended ACL to prevent Guest devices from accessing the Employee and POS networks while still allowing DHCP and other permitted traffic.

```
ip access-list extended GUEST_FILTER
permit udp any eq 68 any eq 67
deny ip 192.168.30.0 0.0.0.255 192.168.10.0 0.0.0.255
deny ip 192.168.30.0 0.0.0.255 192.168.20.0 0.0.0.255
permit ip 192.168.30.0 0.0.0.255 any
exit

interface gigabitEthernet0/0.30
ip access-group GUEST_FILTER in
exit```

I verified that the ACL was attached using `show ip interface gigabitEthernet0/0.30` and checked its rules using `show access-lists GUEST_FILTER`.

## Verification

Employee devices received 192.168.10.x addresses.
The POS device received a 192.168.20.x address.
The Guest device received a 192.168.30.x address.
Every device successfully reached its own default gateway.
Employee and POS devices communicated through inter-VLAN routing.
Guest-PC-1 successfully reached 192.168.30.1.
Guest-PC-1 could not reach the Employee or POS networks.
ACL match counters confirmed that the denied traffic reached GUEST_FILTER.

## Lessons Learned

- VLANs divide one physical switch into separate logical networks.
- Access ports carry traffic for one VLAN, while a trunk carries multiple VLANs.
- Router subinterfaces provide each VLAN with its own default gateway.
- Each subnet requires a matching DHCP pool.
- Devices in different VLANs can communicate when inter-VLAN routing is configured.
- ACL rule order and placement determine which traffic is permitted or denied.
- ACL match counters help confirm that traffic is reaching the correct rule.

## Wireless Guest Network

I connected an AccessPoint-PT to HQ-SW1 using FastEthernet0/5. The switch port was configured as an access port in VLAN 30:

```
interface fastEthernet0/5
switchport mode access
switchport access vlan 30
no shutdown
```

The access point was configured with the SSID HQ-GUEST using WPA2-PSK authentication and AES encryption. The password was intentionally excluded from this documentation.

A WPC300N wireless adapter was installed in Guest-Laptop. After connecting to HQ-GUEST, the laptop received 192.168.30.51 through DHCP.

Guest-Laptop could reach its gateway and other Guest devices but could not reach the Employee or POS networks.

Guest-Laptop initially received an APIPA address because its DHCP request failed.

The laptop showed that it was successfully associated with the access point. I then ran show vlan brief on HQ-SW1 and discovered that FastEthernet0/5 was still assigned to default VLAN 1.

After assigning FastEthernet0/5 to VLAN 30, the laptop successfully received a valid 192.168.30.x DHCP address. This demonstrated that a successful Wi-Fi connection does not necessarily mean the device has access to the correct VLAN or DHCP server.

## Creating VLAN 40 and IT-PC

IT-PC was added and connected to `Fa0/6` on HQ-SW1.

I created VLAN 40 and named it IT. I then configured `Fa0/6` as an access port and assigned it to VLAN 40. I also updated the `GigabitEthernet0/1` trunk to allow VLAN 40 traffic between HQ-SW1 and HQ-R1.

Next, I created the router subinterface for VLAN 40. I configured it with `encapsulation dot1Q 40` and assigned it the IP address `192.168.40.1/24`. This address acts as the default gateway for devices in VLAN 40.

Finally, I configured a DHCP pool for the `192.168.40.0/24` network and changed IT-PC from a static address to DHCP.

I verified the configuration using `show vlan brief` and `show interfaces trunk`. VLAN 40 was active, `Fa0/6` was assigned to it, and VLAN 40 was allowed across the trunk.

I used `ipconfig` on IT-PC and confirmed that it received a valid `192.168.40.x` address with the default gateway `192.168.40.1`. I then pinged the default gateway and the Employee PCs, and both tests were successful.

Lastly, I needed to update `GUEST_FILTER` to prevent Guest devices from accessing the new IT network. Because the general permit rule uses sequence number 40, the new deny rule needed to be placed before it:

```
35 deny ip 192.168.30.0 0.0.0.255 192.168.40.0 0.0.0.255
```

I attempted to ping IT-PC from a Guest device, but the ping failed, showing that the new deny rule was working correctly. Guest devices could still reach their own gateway, confirming that the ACL had not blocked all Guest traffic.

## Creating HQ-SW2

HQ-SW2 was added to expand the number of available switch ports. `GigabitEthernet0/1` on HQ-SW2 was connected to `GigabitEthernet0/2` on HQ-SW1.

I used CDP to confirm that both switches could identify each other and to verify the local and remote ports used by the connection.

Next, I extended VLANs 10, 20, 30, and 40 to HQ-SW2. I created the four VLANs on HQ-SW2 and gave them the same names used on HQ-SW1.

I configured `GigabitEthernet0/2` on HQ-SW1 and `GigabitEthernet0/1` on HQ-SW2 as trunk ports. I allowed VLANs 10, 20, 30, and 40 because each required VLAN must be allowed on both ends of the trunk for its traffic to cross between the switches.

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

### Lessons Learned

VLANs must exist on every switch that needs to carry them, and the required VLANs must also be allowed across the trunk connecting the switches.

CDP and LLDP can both identify directly connected networking devices and their local and remote ports. CDP is Cisco-proprietary, while LLDP is an open standard that can work with devices from different manufacturers.

## STP and Access-Port Protection

`FastEthernet0/24` on HQ-SW1 was connected to `FastEthernet0/24` on HQ-SW2 and configured as a trunk. This created a second path between the switches in addition to the existing Gigabit Ethernet trunk.

I ran `show spanning-tree vlan 10` on both switches. HQ-SW1 displayed `This bridge is the root`. Its connected trunk ports were forwarding.

On HQ-SW2, `GigabitEthernet0/1` was the root port and was forwarding, while `FastEthernet0/24` showed `Altn BLK`. This proved that STP detected the redundant path and blocked one port to prevent both links from forwarding the same VLAN traffic and creating a loop.

From Employee-PC-3, I pinged an Employee PC at `192.168.10.53` and received successful replies.

I then shut down `GigabitEthernet0/2` on HQ-SW1 to simulate the primary switch connection failing. On HQ-SW2, `FastEthernet0/24` changed from `Altn BLK` to a forwarding state and became the new path toward the root bridge.

I pinged `192.168.10.53` again from Employee-PC-3. The ping was successful, proving that STP activated the alternate path when the primary connection failed.

I restored `GigabitEthernet0/2`. STP returned the primary connection to forwarding and placed `FastEthernet0/24` on HQ-SW2 back into the alternate blocking state.

I configured HQ-SW1 as the primary root bridge and HQ-SW2 as the secondary root bridge for VLANs 10, 20, 30, and 40. Without this configuration, STP automatically selects the root bridge using the bridge ID. Configuring primary and secondary roots makes the intended network design more predictable.

Once STP was working, I configured PortFast and BPDU Guard on the Employee-PC-3 access port:

```
configure terminal
interface fastEthernet0/1
spanning-tree portfast
spanning-tree bpduguard enable
end
```

I verified the configuration using `show running-config` and confirmed that both commands appeared under `FastEthernet0/1`.

To test BPDU Guard without disconnecting Employee-PC-3, I configured `FastEthernet0/2` with the same access-port, PortFast, and BPDU Guard settings. I then connected another switch named TEST-SW to that port.

Because TEST-SW sent BPDUs, BPDU Guard disabled `FastEthernet0/2`. Running `show interfaces fastEthernet0/2` showed that the interface was down and disabled. BPDU Guard disabled the protected port on HQ-SW2, not the entire TEST-SW.

To recover the port, I disconnected TEST-SW and ran:

```
configure terminal
interface fastEthernet0/2
shutdown
no shutdown
end
```

I used `show interfaces fastEthernet0/2` to confirm that the port no longer showed `(disabled)`. Because no device was connected afterward, the port could still show `down/down` or `notconnect`, which is different from being disabled by BPDU Guard.

## Lessons Learned

Adding a second connection between two switches provides redundancy, but without STP it could create a Layer 2 loop. STP prevents this by allowing one path to forward while keeping another path blocked and ready to take over.

PortFast allows a PC-facing access port to begin forwarding immediately instead of waiting through the normal STP transition. It does not disable STP and should normally be used only on ports connected to end devices.

BPDU Guard protects access ports that should not have switches connected to them. If a protected port receives a BPDU, the local switch places that port into an error-disabled state. The unexpected device must be removed and the port reset before it can be used again.

## EtherChannel with LACP

On both HQ-SW1 and HQ-SW2, I configured `FastEthernet0/23` and `FastEthernet0/24` as trunk ports and added them to LACP channel group 1:

```
configure terminal
interface range fastEthernet0/23 - 24
switchport mode trunk
switchport trunk allowed vlan 10,20,30,40
channel-group 1 mode active
no shutdown
exit

interface port-channel 1
switchport mode trunk
switchport trunk allowed vlan 10,20,30,40
end
```

I connected `FastEthernet0/23` on HQ-SW1 to `FastEthernet0/23` on HQ-SW2. I also connected `FastEthernet0/24` on HQ-SW1 to `FastEthernet0/24` on HQ-SW2. These two physical connections became one logical connection called `Port-channel1`.

While only one switch was configured, I received a message stating that LACP was not enabled on the remote port. `show etherchannel summary` also displayed `Po1(SD)` with the physical ports marked `(s)`. This showed that the port channel was down and the member ports were suspended because the configuration was not yet complete on both switches.

After both switches had matching configurations, I ran:

```
show etherchannel summary
```

Both switches displayed:

```
Po1(SU)  Fa0/23(P)  Fa0/24(P)
```

- `S` means it is a Layer 2 EtherChannel.
- `U` means the port channel is in use.
- `P` means the physical interface is successfully bundled into the port channel.

From Employee-PC-3, I ran:

```
ping 192.168.10.1
ping 192.168.10.53
```

Both pings received successful replies.

I then shut down `GigabitEthernet0/2` on HQ-SW1 so the older single trunk connection would no longer be used. Running `show spanning-tree vlan 10` showed `Port-channel1` as `Desg FWD` on HQ-SW1 and `Root FWD` on HQ-SW2. The pings remained successful, proving that traffic was crossing the two-link EtherChannel.

Next, I shut down `FastEthernet0/23` on HQ-SW1 to test whether the EtherChannel would remain operational using only `FastEthernet0/24`.

The ping was still successful. This proved that `Port-channel1` remained active through the remaining member link. STP did not need to activate a different logical path because the port channel itself never went down.

I restored `FastEthernet0/23` using `no shutdown` and verified both switches again with:

```
show etherchannel summary
show spanning-tree vlan 10
```

The output showed `Po1(SU)` with both `FastEthernet0/23` and `FastEthernet0/24` marked `(P)`. HQ-SW1 showed `Po1 Desg FWD`, while HQ-SW2 showed `Po1 Root FWD`.

I ran one final ping and confirmed that traffic was still passing successfully between the switches.

## Lessons Learned

EtherChannel combines multiple physical links into one logical switch connection. This provides more available bandwidth and allows the connection to remain active if one member link fails.

LACP helps both switches negotiate the EtherChannel. The port configurations must match on both ends, or the interfaces may become suspended and fail to join the bundle.

STP views the entire EtherChannel as one logical connection instead of treating each member as a separate path. If one physical member fails but the port channel remains active, STP does not need to find and activate another path.

## Branch WAN and Static Routing

I added two branch locations to the network: Phyllo and LGC. Each branch has its own router, switch, PC, LAN, and direct WAN connection to HQ-R1.

## Network Plan

| Site | WAN Network | HQ Interface | Branch WAN Interface | Branch LAN | Gateway |
|---|---|---|---|---|---|
| Phyllo | `10.0.0.0/30` | HQ-R1 Gi0/1: `10.0.0.1` | PHYLLO-R1 Gi0/0: `10.0.0.2` | VLAN 50: `192.168.50.0/24` | `192.168.50.1` |
| LGC | `10.0.0.4/30` | HQ-R1 Gi0/2: `10.0.0.5` | LGC-R1 Gi0/0: `10.0.0.6` | VLAN 60: `192.168.60.0/24` | `192.168.60.1` |

## WAN Configuration

I configured the interfaces connecting HQ-R1 to both branch routers and enabled them using `no shutdown`.

I ran `show ip interface brief` on all three routers and confirmed that the WAN interfaces were `up/up`.

I then tested each WAN connection:

- HQ-R1 successfully pinged `10.0.0.2` and `10.0.0.6`.
- PHYLLO-R1 successfully pinged `10.0.0.1`.
- LGC-R1 successfully pinged `10.0.0.5`.

These tests proved that each branch router could communicate with HQ-R1 across its directly connected WAN link.

During the LGC configuration, I accidentally configured both WAN addresses on LGC-R1. The router reported that the `10.0.0.4/30` network overlapped with another interface.

I corrected this by assigning `10.0.0.5` to HQ-R1 and `10.0.0.6` to LGC-R1. The two usable addresses in the `/30` network belong on opposite ends of the WAN connection.

## Branch LAN Configuration

I used the same basic configuration process for both branch LANs:

- Created VLAN 50 on PHYLLO-SW1 and named it `PHYLLO-LAN`.
- Created VLAN 60 on LGC-SW1 and named it `LGC-LAN`.
- Assigned each switch’s router-facing `Fa0/1` port and PC-facing `Fa0/2` port to its local VLAN.
- Enabled PortFast and BPDU Guard on the PC-facing ports.
- Configured `Gi0/1` on each branch router as the local default gateway.
- Created a DHCP pool for each branch LAN.
- Excluded addresses `.1` through `.49` from DHCP.

PHYLLO-R1 used `192.168.50.1` as its LAN interface and default gateway. LGC-R1 used `192.168.60.1`.

I changed PHYLLO-PC1 and LGC-PC1 to DHCP. Both PCs received valid addresses from their local subnets and successfully pinged their default gateways.

At this point, each branch LAN worked locally. However, the routers still only knew about their directly connected networks and did not yet know how to reach the remote LANs.

## Static Routing

I configured HQ-R1 with a specific static route to each branch LAN:

```text
configure terminal
ip route 192.168.50.0 255.255.255.0 10.0.0.2
ip route 192.168.60.0 255.255.255.0 10.0.0.6
end
```

These routes tell HQ-R1 which branch router should receive traffic for each branch LAN.

I configured a default route on PHYLLO-R1 pointing toward HQ-R1:

```text
configure terminal
ip route 0.0.0.0 0.0.0.0 10.0.0.1
end
```

I configured the same type of default route on LGC-R1:

```text
configure terminal
ip route 0.0.0.0 0.0.0.0 10.0.0.5
end
```

The branch routers use HQ-R1 as their path to any network that is not directly connected.

For example, traffic between the branches follows this path:

`PHYLLO-PC1 → PHYLLO-R1 → HQ-R1 → LGC-R1 → LGC-PC1`

## Verification

On HQ-R1, `show ip route` displayed:

```text
S 192.168.50.0/24 [1/0] via 10.0.0.2
S 192.168.60.0/24 [1/0] via 10.0.0.6
```

The `S` code shows that these are static routes.

On PHYLLO-R1, the routing table displayed:

```text
S* 0.0.0.0/0 [1/0] via 10.0.0.1
```

On LGC-R1, it displayed:

```text
S* 0.0.0.0/0 [1/0] via 10.0.0.5
```

The `S*` code identifies a static default route.

I tested communication from both branch PCs to HQ devices and between the two branches. All pings were successful, proving that the static routes allowed traffic to travel between every location.

## Lessons Learned

Simply connecting routers and assigning interface addresses does not automatically teach them about remote LANs. A router automatically knows only the networks directly connected to its own interfaces.

HQ-R1 needed specific routes pointing toward each branch LAN. The branch routers used default routes because HQ-R1 is their single path to all other networks.

Routing must also work in both directions. The branch default routes send traffic toward HQ, while the specific routes on HQ-R1 provide the return paths back to the correct branches.

I also learned that a `/30` subnet works well for a point-to-point WAN connection because it provides exactly two usable addresses—one for each router.

## OSPF Configuration

Static routes were already configured so the routers knew how to reach the remote networks. I then configured OSPF so the routers could share their network information automatically.

### HQ-R1 Configuration

```
configure terminal
router ospf 1
router-id 1.1.1.1
passive-interface default
no passive-interface gigabitEthernet0/1
no passive-interface gigabitEthernet0/2
network 10.0.0.0 0.0.0.3 area 0
network 10.0.0.4 0.0.0.3 area 0
network 192.168.10.0 0.0.0.255 area 0
network 192.168.20.0 0.0.0.255 area 0
network 192.168.30.0 0.0.0.255 area 0
network 192.168.40.0 0.0.0.255 area 0
end
```

### PHYLLO-R1 Configuration

```
configure terminal
router ospf 1
router-id 2.2.2.2
passive-interface default
no passive-interface gigabitEthernet0/0
network 10.0.0.0 0.0.0.3 area 0
network 192.168.50.0 0.0.0.255 area 0
end
```

### LGC-R1 Configuration

```
configure terminal
router ospf 1
router-id 3.3.3.3
passive-interface default
no passive-interface gigabitEthernet0/0
network 10.0.0.4 0.0.0.3 area 0
network 192.168.60.0 0.0.0.255 area 0
end
```

The OSPF process ID was set to `1` on each router. This number is locally significant, which means it does not have to match between routers, although I used the same number to keep the configuration organized.

Each router was given a unique router ID so it could be identified by its OSPF neighbors.

I used `passive-interface default` to stop OSPF from sending Hello messages through every interface. I then used `no passive-interface` on the WAN interfaces so the routers could discover each other and form OSPF neighbor relationships.

The LAN networks are still advertised through OSPF even though their interfaces are passive. This allows other routers to learn the LAN routes without OSPF trying to form neighbor relationships with PCs.

All networks were placed in OSPF area 0.

## Verifying OSPF Neighbors

I ran:

```
show ip ospf neighbor
```

HQ-R1 displayed router ID `2.2.2.2` through `GigabitEthernet0/1` and router ID `3.3.3.3` through `GigabitEthernet0/2`. Both neighbors were in the `FULL` state.

PHYLLO-R1 and LGC-R1 each displayed HQ-R1’s router ID, `1.1.1.1`, in the `FULL` state.

The `FULL` state confirmed that the routers successfully formed OSPF adjacencies and exchanged their link-state information.

I also used `show ip protocols` to confirm the router ID, advertised networks, passive interfaces, and OSPF process.

At this point, the static routes were still installed in the routing tables. Static routes have an administrative distance of `1`, while OSPF routes have an administrative distance of `110`. Because the static routes were preferred, HQ-R1 continued to display the branch routes with the code `S`.

## Removing the Static Routes

Once I confirmed that OSPF was working, I removed the static routes from HQ-R1:

```
configure terminal
no ip route 192.168.50.0 255.255.255.0 10.0.0.2
no ip route 192.168.60.0 255.255.255.0 10.0.0.6
end
```

I removed the default route from PHYLLO-R1:

```
configure terminal
no ip route 0.0.0.0 0.0.0.0 10.0.0.1
end
```

I removed the default route from LGC-R1:

```
configure terminal
no ip route 0.0.0.0 0.0.0.0 10.0.0.5
end
```

## Verifying OSPF Routes

I ran `show ip route ospf` on all three routers.

On HQ-R1, the routes for `192.168.50.0/24` and `192.168.60.0/24` now began with `O` instead of `S`. This showed that HQ-R1 was learning both branch networks through OSPF.

On PHYLLO-R1, the HQ networks and the LGC network appeared as OSPF routes. On LGC-R1, the HQ networks and the Phyllo network appeared as OSPF routes.

The static default routes on the branch routers did not change into OSPF default routes. They disappeared after being removed and were replaced by specific OSPF routes for each remote internal network.

I tested communication from HQ to both branches, from each branch to HQ, and between the two branches. Every PC was able to successfully send and receive traffic.

## Lessons Learned

Static routing and OSPF can both be useful depending on the network.

Static routes work well in a small network where there are only a few paths and the administrator wants to control exactly where traffic is sent. However, every route must be entered and updated manually.

OSPF allows routers to automatically share their connected networks. This reduces the need to configure every route manually and makes it easier to manage a growing network.

OSPF can also react to a failed connection and choose another route when an alternate path exists. In this network, each branch currently has only one WAN connection, so a failed branch link would still make that branch unreachable until another path is added.

It is also common for a company to use both methods. OSPF may be used for routing inside the company, while a static default route points toward the company’s ISP.

I also learned that OSPF WAN interfaces must be able to exchange Hello messages and form neighbor relationships. LAN interfaces can remain passive while their networks are still advertised to the other routers.
