# Two-Office Lab

## Topology Diagram
[Internet] - [Router-1 Office-1] - WAN Link 10.0.0.0/30 - [Router-2 Office-2]
Router-1 - Staff VLAN 10 - Server 192.168.1.10 (DNS/DHCP)
Router-1 - Staff VLAN 10 - PCs 192.168.1.0/24
Router-2 - Staff VLAN 20 - PCs 192.168.2.0/24

## Addressing Table
| Device | Interface | IPv4 | IPv6 | VLAN |
| Router-1 | eth0 LAN | 192.168.1.1/24 | 2001:db8:abcd:1::1/64 | 10 |
| Router-1 | eth1 WAN | 10.0.0.1/30 | 2001:db8:abcd:99::1/64 | WAN |
| Router-2 | eth0 LAN | 192.168.2.1/24 | 2001:db8:abcd:2::1/64 | 20 |
| Router-2 | eth1 WAN | 10.0.0.2/30 | 2001:db8:abcd:99::2/64 | WAN |
| Server | eth0 | 192.168.1.10/24 | 2001:db8:abcd:1::10/64 | 10 |
| Office-1 Staff | VLAN 10 | 192.168.1.0/24 | 2001:db8:abcd:1::/64 | 10 |
| Office-2 Staff | VLAN 20 | 192.168.2.0/24 | 2001:db8:abcd:2::/64 | 20 |
