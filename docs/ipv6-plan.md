# IPv6 Plan
Firm Prefix: 2001:db8:abcd::/48

## Office-1 Staff VLAN 10
IPv4 Subnet: 192.168.1.0/24
Compressed: 2001:db8:abcd:1::/64
Full: 2001:0db8:abcd:0001:0000:0000:0000:0000/64
Gateway: 2001:db8:abcd:1::1

## Office-2 Staff VLAN 20
IPv4 Subnet: 192.168.2.0/24
Compressed: 2001:db8:abcd:2::/64
Full: 2001:0db8:abcd:0002:0000:0000:0000:0000/64
Gateway: 2001:db8:abcd:2::1

## Router Link / WAN
IPv4 Subnet: 10.0.0.0/30
Compressed: 2001:db8:abcd:99::/64
Full: 2001:0db8:abcd:0099:0000:0000:0000:0000/64
Router-1: 2001:db8:abcd:99::1
Router-2: 2001:db8:abcd:99::2

## Server VLAN 10
IPv4: 192.168.1.10/24
Compressed: 2001:db8:abcd:1::10/64
Full: 2001:0db8:abcd:0001:0000:0000:0000:0010/64
