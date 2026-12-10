# Lab 03 — IPv4 Address Planning and Subnetting

## Engineering Scope

- IPv4 addressing.
- Binary subnet masks.
- CIDR notation.
- Network and broadcast addresses.
- Usable host ranges.
- Subnet allocation.
- Supernet membership.
- Address capacity calculation.

## Address Capacity

| Prefix | Subnet Mask | Total Addresses | Usable Hosts |
|---|---|---:|---:|
| /20 | 255.255.240.0 | 4096 | 4094 |
| /24 | 255.255.255.0 | 256 | 254 |
| /26 | 255.255.255.192 | 64 | 62 |
| /28 | 255.255.255.240 | 16 | 14 |
| /30 | 255.255.255.252 | 4 | 2 |

## Subnet Allocation Example

Divide 192.168.95.0/24 into networks supporting
at least 50 usable hosts.

| Network | First Host | Last Host | Broadcast |
|---|---|---|---|
| 192.168.95.0/26 | .1 | .62 | .63 |
| 192.168.95.64/26 | .65 | .126 | .127 |
| 192.168.95.128/26 | .129 | .190 | .191 |
| 192.168.95.192/26 | .193 | .254 | .255 |

## Supernet Analysis

10.4.16.0/20 covers 10.4.16.0 through 10.4.31.255.

10.4.45.0/24 is outside this address block.

## Documentation Correction

The original report contains inconsistent /26 and /28
answers and inconsistent network addresses in a /30
exercise. The public portfolio uses mathematically
correct examples rather than presenting those
inconsistencies as validated results.
