# VLAN Segmentation and Inter-VLAN Routing

## Objective

The original network placed the Employee, POS, and Guest devices on the same LAN. I divided the network into three VLANs to separate the devices by their purpose.

I configured router-on-a-stick to give each VLAN its own gateway and allow routing between VLANs.

## VLAN Plan

| **VLAN** | **Name**  | **Subnet**      | **Gateway**  | **Switch Ports** |
| -------- | --------- | --------------- | ------------ | ---------------- |
| 10       | Employees | 192.168.10.0/24 | 192.168.10.1 | Fa0/1–Fa0/2      |
| 20       | POS       | 192.168.20.0/24 | 192.168.20.1 | Fa0/3            |
| 30       | Guests    | 192.168.30.0/24 | 192.168.30.1 | Fa0/4            |

## Switch Configuration

I created and named three VLANs on HQ-SW1:

```
configure terminal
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

```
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

```
interface gigabitEthernet0/1
switchport mode trunk
switchport trunk allowed vlan 10,20,30
no shutdown
end
```

I verified the configuration using `show vlan brief` and `show interfaces trunk`.

## Router Configuration

I removed the IP address from the physical router interface because the VLAN gateways would be assigned to subinterfaces:

```
configure terminal
interface gigabitEthernet0/0
no ip address
no shutdown
exit
```

I created one subinterface and gateway for each VLAN:

```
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
end
```

I verified the subinterfaces using `show ip interface brief` and `show ip route`.

## Verification

After configuring the DHCP pools in [Lab 03](03-dhcp-and-acls.md), each device received an address in its own subnet and successfully reached its default gateway. Employee and POS devices were also able to communicate through inter-VLAN routing.

## Creating VLAN 40 and IT-PC

IT-PC was added and connected to `Fa0/6` on HQ-SW1.

I created VLAN 40 and named it IT. I then configured `Fa0/6` as an access port and assigned it to VLAN 40. I also updated the `GigabitEthernet0/1` trunk to allow VLAN 40 traffic between HQ-SW1 and HQ-R1, while keeping VLANs 10, 20, and 30 allowed.

Next, I created the router subinterface for VLAN 40. I configured it with `encapsulation dot1Q 40` and assigned it the IP address `192.168.40.1/24`. This address acts as the default gateway for devices in VLAN 40.

Finally, I configured a DHCP pool for the `192.168.40.0/24` network and changed IT-PC from a static address to DHCP.

I verified the configuration using `show vlan brief` and `show interfaces trunk`. VLAN 40 was active, `Fa0/6` was assigned to it, and VLAN 40 was allowed across the trunk.

I used `ipconfig` on IT-PC and confirmed that it received a valid `192.168.40.x` address with the default gateway `192.168.40.1`. I then pinged the default gateway and the Employee PCs, and both tests were successful.

This was a later addition to the original three-VLAN network. The Guest ACL also needed to be updated (see [Lab 03](03-dhcp-and-acls.md)).

## What I Learned

- VLANs divide a switched network into separate Layer 2 broadcast domains.
- An access port carries traffic for one data VLAN in this lab, while a trunk can carry multiple VLANs.
- Router subinterfaces provide each VLAN with its own default gateway.
- Devices in different VLANs can communicate when inter-VLAN routing is configured and traffic is permitted.
- When adding a new VLAN, I need to check the access port, trunk, gateway and DHCP configuration.
