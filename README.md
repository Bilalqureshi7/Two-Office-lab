
# Two-Office-Lab

Ye lab 2 offices ka network hai jo VirtualBox me banaya gaya hai.

## Topology
Router-1 (Office-1) --- Router-2 (Office-2)
      |                     |
    LAN-1                 LAN-2
      |
Server (DNS / DHCP)

## IPv4 Plan
| Device | Interface | IPv4 |
| --- | --- | --- |
| Router-1 | LAN | 192.168.1.1/24 |
| Router-1 | WAN Link | 10.0.0.1/30 |
| Router-2 | LAN | 192.168.2.1/24 |
| Router-2 | WAN Link | 10.0.0.2/30 |
| Server | eth0 | 192.168.1.10/24 |

## IPv6 Plan
Firm Prefix: 2001:db8:abcd::/48

| Network | IPv6 Compressed | IPv6 Full |
| --- | --- | --- |
| Office-1 VLAN | 2001:db8:abcd:1::/64 | 2001:0db8:abcd:0001:0000:0000:0000:0000/64 |
| Office-2 VLAN | 2001:db8:abcd:2::/64 | 2001:0db8:abcd:0002:0000:0000:0000:0000/64 |
| Router Link | 2001:db8:abcd:99::/64 | 2001:0db8:abcd:0099:0000:0000:0000:0000/64 |

## Folders
- configs/ = Router aur Server configs
- outputs/ = ip a outputs
- docs/ = IPv6 plan detail