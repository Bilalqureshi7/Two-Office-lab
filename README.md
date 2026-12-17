# Two-Office-Lab

## Topology Diagram

Server --- Router-1 --- Router-2

Server (192.168.1.10) -> Router-1 -> Router-2 -> Office-2 LAN

## Addressing Table

| Device | Interface | IPv4 | IPv6 |
| --- | --- | --- | --- |
| Router-1 | enp0s3 | 10.1.0.1/24 | 2001:db8:abcd:1::1/64 |
| Router-1 | enp0s3 | 10.1.10.1/24 | 2001:db8:abcd:10::1/64 |
| Router-2 | enp0s3 | 10.2.0.1/24 | 2001:db8:abcd:2::1/64 |
| Router-2 | enp0s3 | 10.2.20.1/24 | 2001:db8:abcd:20::1/64 |
| Server | enp0s3 | 192.168.1.10/24 | 2001:db8:abcd:1::10/64 |

## IPv6 Plan - Firm /48: 2001:db8:abcd::/48

| IPv4 Network | IPv6 Compressed | IPv6 Full Expanded |
| --- | --- | --- |
| 10.1.0.0/24 | 2001:db8:abcd:1::/64 | 2001:0db8:abcd:0001:0000:0000:0000:0000/64 |
| 10.1.10.0/24 | 2001:db8:abcd:10::/64 | 2001:0db8:abcd:0010:0000:0000:0000:0000/64 |
| 10.2.0.0/24 | 2001:db8:abcd:2::/64 | 2001:0db8:abcd:0002:0000:0000:0000:0000/64 |
| 10.2.20.0/24 | 2001:db8:abcd:20::/64 | 2001:0db8:abcd:0020:0000:0000:0000:0000/64 |
| 192.168.1.0/24 | 2001:db8:abcd:1::/64 | 2001:0db8:abcd:0001:0000:0000:0000:0000/64 |

### Host Addresses - Full vs Compressed
- Router-1: 2001:db8:abcd:1::1 = 2001:0db8:abcd:0001:0000:0000:0000:0001
- Router-1: 2001:db8:abcd:10::1 = 2001:0db8:abcd:0010:0000:0000:0000:0001
- Router-2: 2001:db8:abcd:2::1 = 2001:0db8:abcd:0002:0000:0000:0000:0001
- Router-2: 2001:db8:abcd:20::1 = 2001:0db8:abcd:0020:0000:0000:0000:0001
- Server: 2001:db8:abcd:1::10 = 2001:0db8:abcd:0001:0000:0000:0000:0010

## Outputs
Proof screenshots / files outputs/ folder me hain.
