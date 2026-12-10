# Lab 02 — Ethernet Switching and VLAN Configuration

## Implementation

- VirtualBox internal network configuration.
- ExtremeXOS switch port configuration.
- VLAN creation and IEEE 802.1Q tagging.
- Tagged and untagged port membership.
- Switch IP address configuration.
- Linux network interface inspection.
- Wireshark packet capture.
- Network topology documentation.

## Original VLAN Configuration

| Parameter | Value |
|---|---|
| VLAN name | workstations |
| VLAN ID | 5 |
| Untagged access port | 1 |
| Tagged port | 2 |
| Switch VLAN address | 192.168.0.253/24 |

## Original Configuration Commands

```text
configure vlan default delete ports 1
create vlan "workstations"
configure vlan workstations tag 5
configure vlan Default add ports 2 untagged
configure vlan workstations add ports 2 tagged
configure vlan workstations add ports 1 untagged
configure vlan workstations ipaddress 192.168.0.253 255.255.255.0
```

## Engineering Skills

Layer 2 switching, VLAN segmentation, access ports,
tagged Ethernet traffic, switch management and packet analysis.
