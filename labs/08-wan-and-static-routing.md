# Branch WAN and Static Routing

## Objective

I added two branch locations to the network: Phyllo and LGC. Each branch has its own router, switch, PC, LAN, and direct WAN connection to HQ-R1. I wanted to connect the branch networks using static and default routes.

## Network Plan

| **Site** | **WAN Network** | **HQ Interface**        | **Branch WAN Interface**    | **Branch LAN**             | **Gateway**    |
| -------- | --------------- | ----------------------- | --------------------------- | -------------------------- | -------------- |
| Phyllo   | `10.0.0.0/30`   | HQ-R1 Gi0/1: `10.0.0.1` | PHYLLO-R1 Gi0/0: `10.0.0.2` | VLAN 50: `192.168.50.0/24` | `192.168.50.1` |
| LGC      | `10.0.0.4/30`   | HQ-R1 Gi0/2: `10.0.0.5` | LGC-R1 Gi0/0: `10.0.0.6`    | VLAN 60: `192.168.60.0/24` | `192.168.60.1` |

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

```
configure terminal
ip route 192.168.50.0 255.255.255.0 10.0.0.2
ip route 192.168.60.0 255.255.255.0 10.0.0.6
end
```

These routes tell HQ-R1 which branch router should receive traffic for each branch LAN.

I configured a default route on PHYLLO-R1 pointing toward HQ-R1:

```
configure terminal
ip route 0.0.0.0 0.0.0.0 10.0.0.1
end
```

I configured the same type of default route on LGC-R1:

```
configure terminal
ip route 0.0.0.0 0.0.0.0 10.0.0.5
end
```

The branch routers use HQ-R1 as their path to any network that is not directly connected.

For example, traffic between the branches follows this path:

`PHYLLO-PC1 → PHYLLO-R1 → HQ-R1 → LGC-R1 → LGC-PC1`

## Verification

On HQ-R1, `show ip route` displayed:

```
S 192.168.50.0/24 [1/0] via 10.0.0.2
S 192.168.60.0/24 [1/0] via 10.0.0.6
```

The `S` code shows that these are static routes.

On PHYLLO-R1, the routing table displayed:

```
S* 0.0.0.0/0 [1/0] via 10.0.0.1
```

On LGC-R1, it displayed:

```
S* 0.0.0.0/0 [1/0] via 10.0.0.5
```

The `S*` code identifies a static default route.

I tested communication from both branch PCs to HQ devices and between the two branches. All pings were successful, proving that the static routes allowed traffic to travel between every location.

## What I Learned

Simply connecting routers and assigning interface addresses does not automatically teach them about remote LANs. Without additional routing information, the routers in this lab only knew about their directly connected networks.

HQ-R1 needed specific routes pointing toward each branch LAN. The branch routers used default routes because HQ-R1 is their single path to all other networks.

Routing must also work in both directions. The branch default routes send traffic toward HQ, while the specific routes on HQ-R1 provide the return paths back to the correct branches.

I also learned that a `/30` subnet works well for a point-to-point WAN connection because it provides exactly two usable addresses—one for each router.
