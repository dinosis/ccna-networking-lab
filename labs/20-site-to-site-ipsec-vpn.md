# Lab 20 - Site-to-Site IPsec VPN

## Objective

Configure a site-to-site IPsec VPN between HQ-R1 and Phyllo-R1 to encrypt IPv4 traffic between the HQ employee network and the Phyllo branch LAN. Verify the tunnel using ICMP traffic and the IPsec security association counters.

## Network addressing

| Device | WAN interface | WAN IP | Protected LAN |
| --- | --- | --- | --- |
| HQ-R1 | G0/1 | 10.0.0.1/30 | 192.168.10.0/24 |
| Phyllo-R1 | G0/0 | 10.0.0.2/30 | 192.168.50.0/24 |

The routers are connected through the 10.0.0.0/30 WAN network. Existing OSPF routing provides IPv4 reachability between the sites. ACL 110 identifies the traffic to encrypt; other traffic is not selected by this crypto ACL.

## Configuration

### HQ-R1

```cisco
crypto isakmp policy 10
 encr aes 256
 authentication pre-share
 group 5
exit
crypto isakmp key <LAB_PSK> address 10.0.0.2
crypto ipsec transform-set CAFE-SET esp-aes esp-sha-hmac
access-list 110 permit ip 192.168.10.0 0.0.0.255 192.168.50.0 0.0.0.255
crypto map CAFE-MAP 10 ipsec-isakmp
 set peer 10.0.0.2
 set transform-set CAFE-SET
 match address 110
exit
interface GigabitEthernet0/1
 crypto map CAFE-MAP
end
```

### Phyllo-R1

```cisco
crypto isakmp policy 10
 encr aes 256
 authentication pre-share
 group 5
exit
crypto isakmp key <LAB_PSK> address 10.0.0.1
crypto ipsec transform-set CAFE-SET esp-aes esp-sha-hmac
access-list 110 permit ip 192.168.50.0 0.0.0.255 192.168.10.0 0.0.0.255
crypto map CAFE-MAP 10 ipsec-isakmp
 set peer 10.0.0.1
 set transform-set CAFE-SET
 match address 110
exit
interface GigabitEthernet0/0
 crypto map CAFE-MAP
end
```

The pre-shared key is omitted from this documentation. Use the same lab-only key on both routers. The IKEv1 and cryptographic settings are for Packet Tracer practice, not a recommended production VPN configuration. The AES-256 setting above is for the IKE policy; the ESP transform uses the separately configured `esp-aes` setting.

## Verification

On Employee-PC-1, I generated traffic to Phyllo-PC1:

```text
ping 192.168.50.50
```

On both routers, I checked the VPN state and packet counters:

```cisco
show crypto isakmp sa
show crypto ipsec sa
```

### Initial test

Before generating matching traffic, HQ-R1 showed no ISAKMP entries and zero encrypted or decrypted packets. The first ping test returned two successful replies out of four. The initial timeouts may have been caused by tunnel negotiation or ARP resolution, but the exact cause was not isolated.

Phyllo-R1 then showed `QM_IDLE`, active ESP security associations, two encrypted packets and three decrypted packets.

### Follow-up verification

| Result | HQ-R1 | Phyllo-R1 |
| --- | --- | --- |
| Encapsulated / encrypted packets | 7 | 6 |
| Decapsulated / decrypted packets | 6 | 7 |
| Inbound ESP SA | ACTIVE | ACTIVE |
| Outbound ESP SA | ACTIVE | ACTIVE |
| Send errors | 1 | 0 |
| Receive errors | 0 | 0 |
| ESP transform | esp-aes esp-sha-hmac | esp-aes esp-sha-hmac |
| Mode | Tunnel | Tunnel |

The inbound and outbound SPIs matched across the two peers. The seven packets encrypted by HQ-R1 matched the seven packets decrypted by Phyllo-R1, and the six packets encrypted by Phyllo-R1 matched the six packets decrypted by HQ-R1.

HQ-R1 still displayed an empty ISAKMP table in the follow-up screenshot despite active IPsec SAs and increasing counters. One send error was also present on HQ-R1. The cause of these observations was not confirmed. The follow-up endpoint ping output was not captured in the supplied evidence, so I did not record a final 100% ping success rate.

## What I learned

- A policy-based IPsec VPN uses a crypto ACL to select traffic that needs encryption.
- The protected source and destination networks must be mirrored on the two peers.
- The crypto map is applied to the WAN-facing interface on each router.
- The first matching packets can trigger tunnel negotiation.
- A successful ping alone does not prove that traffic was encrypted. IPsec SAs and matching encryption/decryption counters provide stronger verification.

## Result

Bidirectional IPsec encryption was verified between the HQ employee network and the Phyllo branch LAN. Full repeat-ping success and the cause of the HQ-R1 ISAKMP display discrepancy remain unverified.
