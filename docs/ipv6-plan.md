# IPv6 Plan - Two-Office Lab

This plan uses the SAME IPv4 scheme as README.md.

| Location | IPv4 Network | IPv6 Network | Router IPv6 | Host IPv6 |
| :--- | :--- | :--- | :--- | :--- |
| Office-1 Staff VLAN 10 | 10.1.10.0/24 | fd00:1:1::/64 | fd00:1:1::1 | fd00:1:1::10 |
| WAN Link | 10.255.0.0/30 | fd00:ff::/64 | R1: fd00:ff::1, R2: fd00:ff::2 | - |
| Office-2 Staff VLAN 20 | 10.2.20.0/24 | fd00:2:2::/64 | fd00:2:2::1 | fd00:2:2::10 |
| Server LAN | 192.168.1.0/24 | fd00:1:99::/64 | fd00:1:99::1 | fd00:1:99::10 |

Rule: Every network has its own unique /64. No /64 is reused.
