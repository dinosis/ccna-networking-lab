# OSPF Troubleshooting

## Objective

Practice troubleshooting OSPF neighbor relationships and missing routes between HQ and the branch networks.

## Exercise 1: Passive WAN Interface

### Problem

The WAN interface on PHYLLO-R1 was made passive in OSPF. Phyllo-PC could no longer reach the HQ VLAN 10 gateway at `192.168.10.1`.

### Investigation

Phyllo-PC could still reach its local gateway at `192.168.50.1`, and PHYLLO-R1 could still ping HQ-R1's directly connected WAN address at `10.0.0.1`.

Since the static routes had already been removed, these results suggested an issue with OSPF rather than basic LAN or WAN connectivity.

On PHYLLO-R1, I ran:

```
show ip interface brief
show ip ospf interface gigabitEthernet0/0
show ip ospf neighbor
show ip route ospf
```

GigabitEthernet0/0 was `up/up`, but the OSPF interface output showed `No Hellos (Passive interface)`. There were no OSPF neighbors or learned OSPF routes.

### Root Cause

The WAN interface was passive, so PHYLLO-R1 was not exchanging OSPF Hello messages with HQ-R1. The routers could no longer maintain their OSPF adjacency and PHYLLO-R1 stopped learning remote routes.

### Solution

On PHYLLO-R1, I ran:

```
configure terminal
router ospf 1
no passive-interface gigabitEthernet0/0
end
```

### Verification

I reran the OSPF verification commands. `show ip ospf neighbor` now displayed HQ-R1's router ID `1.1.1.1` in the `FULL` state, and `show ip route ospf` displayed the learned remote networks.

The OSPF interface output no longer showed `No Hellos`. It showed a Hello interval of 10 seconds.

I repeated the original ping tests. Phyllo-PC could still reach its local gateway, PHYLLO-R1 could still reach `10.0.0.1`, and Phyllo-PC could now reach `192.168.10.1`.

### What I Learned

- Making an OSPF interface passive does not shut down the interface or block normal IP traffic.
- A passive OSPF interface does not send Hello messages or form OSPF neighbor relationships.
- An interface can be `up/up` even when its routing protocol is not working correctly.
- LAN interfaces can remain passive while their networks are advertised. The WAN interfaces used to form OSPF adjacencies must be non-passive.

## Exercise 2: Missing LAN Advertisement

### Problem

PHYLLO-R1 was configured to stop advertising the `192.168.50.0/24` LAN through OSPF. Pings from Phyllo-PC to VLAN 10 devices timed out.

### Investigation

The timeout did not prove exactly where the traffic failed. Since PHYLLO-R1 still had routes toward HQ, I suspected there might be no return route back to Phyllo-PC.

On PHYLLO-R1, I ran:

```
show ip ospf neighbor
show ip route ospf
```

HQ-R1's router ID `1.1.1.1` was still in the `FULL` state, and PHYLLO-R1 had learned routes to the other networks.

Next, I ran `show ip route ospf` on HQ-R1. The routing table showed the LGC network at `192.168.60.0/24` but not the Phyllo network at `192.168.50.0/24`.

On PHYLLO-R1, I then ran:

```
show ip ospf interface brief
```

The WAN interface with address `10.0.0.2` appeared, but the LAN interface with address `192.168.50.1` was missing.

### Root Cause

The Phyllo LAN was no longer included in OSPF. HQ-R1 had no route back to the Phyllo LAN in this lab, even though the OSPF neighbor relationship was still working.

### Solution

On PHYLLO-R1, I restored the LAN network statement:

```
configure terminal
router ospf 1
network 192.168.50.0 0.0.0.255 area 0
end
```

### Verification

I ran `show ip ospf interface brief` again and confirmed that the LAN interface with address `192.168.50.1` appeared.

I also ran `show ip protocols` and confirmed that the network `192.168.50.0 0.0.0.255 area 0` was listed under `Routing for Networks`.

On HQ-R1, `show ip route ospf` now displayed both the Phyllo and LGC LANs. Finally, I successfully pinged `192.168.10.1` from Phyllo-PC.

### What I Learned

- Removing a LAN from OSPF does not necessarily break the neighbor relationship between routers.
- A `FULL` neighbor state does not prove that every LAN is being advertised.
- Successful communication between remote LANs requires a route in both directions. Checking routing tables on both routers helped me identify the missing return route.
- The LAN interface can remain passive and still be advertised as long as it is included in OSPF.
