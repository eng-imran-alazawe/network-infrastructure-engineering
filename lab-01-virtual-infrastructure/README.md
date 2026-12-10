# Lab 01 — Virtual Infrastructure and Network Diagnostics

## Implementation

- Lubuntu virtual machine using VirtualBox.
- ExtremeXOS virtual switching environment.
- Virtual network interface identification.
- MAC address inspection.
- ICMP connectivity testing.
- Traceroute with and without hostname resolution.
- Network path analysis using MTR.

## Diagnostic Commands

```bash
ip addr
ping www.jamk.fi
traceroute www.jamk.fi
traceroute --resolve-hostnames www.jamk.fi
mtr www.jamk.fi
mtr -n www.jamk.fi
```

## Recorded Results

| Metric | Result |
|---|---|
| Packets transmitted | 8 |
| Packets received | 8 |
| Packet loss | 0% |
| Minimum RTT | 6.313 ms |
| Average RTT | 7.216 ms |
| Maximum RTT | 7.903 ms |
| Traceroute hops | 7 |

## Engineering Skills

Virtual infrastructure, network diagnostics,
latency analysis, ICMP and network path troubleshooting.
