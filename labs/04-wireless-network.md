# Wireless Guest Network

## Objective

Extend the Guest VLAN to wireless devices using an access point and test DHCP and the existing Guest ACL.

## Configuration

I connected an AccessPoint-PT to HQ-SW1 using FastEthernet0/5. The switch port was configured as an access port in VLAN 30:

```
configure terminal
interface fastEthernet0/5
switchport mode access
switchport access vlan 30
no shutdown
end
```

The access point was configured with the SSID HQ-GUEST using WPA2-PSK authentication and AES encryption. The password was intentionally excluded from this documentation.

## Verification

A WPC300N wireless adapter was installed in Guest-Laptop. After connecting to HQ-GUEST, the laptop received 192.168.30.51 through DHCP.

Guest-Laptop could reach its gateway and other Guest devices but could not reach the Employee or POS networks.

## Troubleshooting

Guest-Laptop initially received an APIPA address because its DHCP request failed.

The laptop showed that it was successfully associated with the access point. I then ran `show vlan brief` on HQ-SW1 and discovered that FastEthernet0/5 was still assigned to default VLAN 1.

After assigning FastEthernet0/5 to VLAN 30, the laptop successfully received a valid 192.168.30.x DHCP address.

## What I Learned

- A successful Wi-Fi connection does not necessarily mean the device has access to the correct VLAN or DHCP server.
- An APIPA address can indicate that the client failed to receive an address from DHCP.
- The VLAN assigned to the access point's switch port matters for this setup.
