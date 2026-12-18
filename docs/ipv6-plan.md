# IPv6 Plan - Two-Office Lab

Firm Block: fd00:1::/48
Full form: fd00:0001:0000:0000:0000:0000:0000:0000/48

| Location | IPv4 Network | IPv6 Network (Compressed) | IPv6 Network (Full form) | Router IPv6 | Host IPv6 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Office-1 Staff VLAN 10 | 10.1.10.0/24 | fd00:1:0:1::/64 | fd00:0001:0000:0001:0000:0000:0000:0000/64 | fd00:1:0:1::1 | fd00:1:0:1::10 |
| WAN Link | 10.255.0.0/30 | fd00:1:0:ff::/64 | fd00:0001:0000:00ff:0000:0000:0000:0000/64 | R1: fd00:1:0:ff::1, R2: fd00:1:0:ff::2 | - |
| Office-2 Staff VLAN 20 | 10.2.20.0/24 | fd00:1:0:2::/64 | fd00:0001:0000:0002:0000:0000:0000:0000/64 | fd00:1:0:2::1 | fd00:1:0:2::10 |
| Server LAN | 192.168.1.0/24 | fd00:1:0:99::/64 | fd00:0001:0000:0099:0000:0000:0000:0000/64 | fd00:1:0:99::1 | fd00:1:0:99::10 |

Rule: Har /64, fd00:1::/48 ke andar hai. Koi /64 dobara nahi likha.
