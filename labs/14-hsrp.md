# HSRP – Gateway Redundancy

## Objective

Learn how Hot Standby Router Protocol (HSRP) allows two routers to share a virtual default gateway and test what happens when the active router becomes unavailable.

## Network Plan

I used VLAN 80 (HSRP-LAB) on HQ-SW1 for this exercise. HSRP-PC is connected to Fa0/10 on the switch. Both routers have a subinterface for VLAN 80.

| Device / purpose | Interface | IPv4 address | HSRP priority |
| --- | --- | --- | --- |
| HQ-R1 | Gi0/0.80 | 192.168.80.2/24 | 110 |
| HQ-R2 | Gi0/0.80 | 192.168.80.3/24 | 100 (default) |
| Virtual gateway | Group 80 | 192.168.80.1 | N/A |

## Router Configuration

On HQ-R1:

```
configure terminal
interface gigabitEthernet0/0.80
encapsulation dot1Q 80
ip address 192.168.80.2 255.255.255.0
standby 80 ip 192.168.80.1
standby 80 priority 110
standby 80 preempt
end
```

On HQ-R2:

```
configure terminal
interface gigabitEthernet0/0.80
encapsulation dot1Q 80
ip address 192.168.80.3 255.255.255.0
standby 80 ip 192.168.80.1
standby 80 preempt
end
```

Both routers use HSRP group 80 and the same virtual IP address. HQ-R1 has a higher priority so it is preferred as the active router. Preemption allows a router with a higher priority to take over when it becomes available again.

## Initial Verification

I checked the HSRP configuration using:

```
show standby brief
show standby
```

HQ-R1 was Active with priority 110, and HQ-R2 was Standby with priority 100. The virtual IP was 192.168.80.1. HQ-R1 also showed the HSRP version 1 virtual MAC address `0000.0C07.AC50`, a Hello interval of 3 seconds and a hold time of 10 seconds.

Initially, HSRP-PC had no IPv4 address or default gateway. After addressing the PC, I repeated the ping tests and received successful replies from all three addresses.

```
ping 192.168.80.1
ping 192.168.80.2
ping 192.168.80.3
```

## Failover Test

I disabled only the VLAN 80 subinterface on HQ-R1 to simulate a gateway failure without shutting down its other interfaces.

```
configure terminal
interface gigabitEthernet0/0.80
shutdown
end
```

On HQ-R2, I used `show standby brief` and confirmed that its state changed to Active. After failover, I repeated the ping tests from HSRP-PC.

| Destination | Before failure | After failover |
| --- | --- | --- |
| 192.168.80.1 (virtual IP) | 4/4 replies | 4/4 replies |
| 192.168.80.2 (HQ-R1) | 4/4 replies | 0/4 replies |
| 192.168.80.3 (HQ-R2) | 4/4 replies | 4/4 replies |

The virtual IP was still reachable even though HQ-R1's VLAN 80 interface was unavailable. HQ-R2 had taken over the virtual gateway. These tests were performed after failover; they do not measure packet loss during the transition.

## Recovery

To restore HQ-R1's subinterface:

```
configure terminal
interface gigabitEthernet0/0.80
no shutdown
end
```

With preemption enabled and a higher priority, HQ-R1 should reclaim the Active role. The final recovery state still needs to be verified using `show standby brief` on both routers after the latest test.

## What I Learned

- HSRP lets two routers share a virtual IP and MAC address so clients do not need to change their default gateway when the active router fails.
- The active router handles traffic sent to the virtual gateway while the standby router is ready to take over.
- HSRP priority and preemption determine which router is preferred as active.
- `show standby brief` and `show standby` help verify the router roles, priorities and virtual gateway.
- An HSRP group can be working even when a client has an incorrect or missing IP configuration.
- Reaching the virtual IP after failover only confirms local gateway availability. HQ-R2 currently has no routes to the other networks, so this lab does not demonstrate full end-to-end routing redundancy.
