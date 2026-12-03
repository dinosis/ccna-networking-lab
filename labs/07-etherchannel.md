# EtherChannel with LACP

## Objective

Combine two physical links between HQ-SW1 and HQ-SW2 into a single logical connection and test whether the connection stays active when one member link fails.

## Configuration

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

## Verification and Troubleshooting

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

## Link Failure Test

I then shut down `GigabitEthernet0/2` on HQ-SW1 so the older single trunk connection would no longer be used. Running `show spanning-tree vlan 10` showed `Port-channel1` as `Desg FWD` on HQ-SW1 and `Root FWD` on HQ-SW2. The pings remained successful, confirming that the port channel was carrying traffic. A single ping does not show whether both physical links were carrying traffic.

Next, I shut down `FastEthernet0/23` on HQ-SW1 to test whether the EtherChannel would remain operational using only `FastEthernet0/24`.

The ping was still successful. This proved that `Port-channel1` remained active through the remaining member link. STP did not need to activate a different logical path because the port channel itself never went down.

I restored `FastEthernet0/23` using `no shutdown` and verified both switches again with:

```
show etherchannel summary
show spanning-tree vlan 10
```

The output showed `Po1(SU)` with both `FastEthernet0/23` and `FastEthernet0/24` marked `(P)`. HQ-SW1 showed `Po1 Desg FWD`, while HQ-SW2 showed `Po1 Root FWD`.

I ran one final ping and confirmed that traffic was still passing successfully between the switches.

## What I Learned

EtherChannel combines multiple physical links into one logical switch connection. This provides more total bandwidth across multiple traffic flows and allows the connection to remain active if one member link fails.

LACP helps both switches negotiate the EtherChannel. The port configurations must match on both ends, or the interfaces may become suspended and fail to join the bundle.

STP views the entire EtherChannel as one logical connection instead of treating each member as a separate path. If one physical member fails but the port channel remains active, STP does not need to find and activate another path.
