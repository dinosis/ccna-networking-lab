# OSPF Configuration

## Objective

Static routes were already configured so the routers knew how to reach the remote networks. I then configured OSPF so the routers could share their network information automatically.

## Configuration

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

At this point, the static routes were still installed in the routing tables. By default, static routes have an administrative distance of `1`, while OSPF routes have an administrative distance of `110`. Because the static routes were preferred, HQ-R1 continued to display the branch routes with the code `S`.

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

## What I Learned

Static routing and OSPF can both be useful depending on the network.

Static routes work well in a small network where there are only a few paths and the administrator wants to control exactly where traffic is sent. However, every route must be entered and updated manually.

OSPF allows routers to exchange link-state information and calculate routes to the advertised networks. This reduces the need to configure every route manually and makes it easier to manage a growing network.

OSPF can also react to a failed connection and choose another route when an alternate path exists. In this network, each branch currently has only one WAN connection, so a failed branch link would still make that branch unreachable until another path is added.

It is also common for a company to use both methods. OSPF may be used for routing inside the company, while a static default route points toward the company’s ISP.

I also learned that OSPF WAN interfaces must be able to exchange Hello messages and form neighbor relationships. LAN interfaces can remain passive while their networks are still advertised to the other routers.
