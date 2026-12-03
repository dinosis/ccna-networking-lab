# Spanning Tree, PortFast and BPDU Guard

## Objective

Add a redundant connection between the switches, see how STP prevents loops and test what happens when the main connection fails. I also wanted to learn how PortFast and BPDU Guard work on access ports.

## STP Configuration and Testing

`FastEthernet0/24` on HQ-SW1 was connected to `FastEthernet0/24` on HQ-SW2 and configured as a trunk. This created a second path between the switches in addition to the existing Gigabit Ethernet trunk.

I ran `show spanning-tree vlan 10` on both switches. HQ-SW1 displayed `This bridge is the root`. Its connected trunk ports were forwarding.

On HQ-SW2, `GigabitEthernet0/1` was the root port and was forwarding, while `FastEthernet0/24` showed `Altn BLK`. This proved that STP detected the redundant path and blocked one port to prevent both links from forwarding the same VLAN traffic and creating a loop.

From Employee-PC-3, I pinged an Employee PC at `192.168.10.53` and received successful replies.

I then shut down `GigabitEthernet0/2` on HQ-SW1 to simulate the primary switch connection failing. On HQ-SW2, `FastEthernet0/24` changed from `Altn BLK` to a forwarding state and became the new path toward the root bridge.

I pinged `192.168.10.53` again from Employee-PC-3. The ping was successful, proving that STP activated the alternate path when the primary connection failed.

I restored `GigabitEthernet0/2`. STP returned the primary connection to forwarding and placed `FastEthernet0/24` on HQ-SW2 back into the alternate blocking state.

I configured HQ-SW1 as the primary root bridge and HQ-SW2 as the secondary root bridge for VLANs 10, 20, 30, and 40. Without this configuration, STP automatically selects the root bridge using the bridge ID. Configuring primary and secondary roots makes the intended network design more predictable.

## PortFast and BPDU Guard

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

## What I Learned

Adding a second connection between two switches provides redundancy, but without STP it could create a Layer 2 loop. In this topology, STP prevents this by allowing one path to forward for a VLAN while keeping the redundant path blocked until it is needed.

PortFast allows a PC-facing access port to begin forwarding immediately instead of waiting through the normal STP transition. It does not disable STP and should normally be used only on ports connected to end devices.

BPDU Guard protects access ports that should not have switches connected to them. If a protected port receives a BPDU, the local switch places that port into an error-disabled state. In this lab, I removed the unexpected switch and manually reset the port before using it again.
