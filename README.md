# Two-Office Lab - Network Design

## Topology Diagram

Office-1                          WAN Link                         Office-2
[Staff VLAN 10] --- [Router-1] ---------------- [Router-2] --- [Staff VLAN 20]
  10.1.10.0/24      10.255.0.1/30  10.255.0.2/30   10.2.20.0/24
                        |
                        | Server LAN
                        | 192.168.1.0/24
                        |
                      [Server]
                    192.168.1.10
  ![Topology](outputs/IMG-20261219-WA0036%281%29.jpg)                

## Addressing Table

| Location | Network / VLAN | Device | Interface | IPv4 | IPv6 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Office-1 | Staff VLAN 10 - 10.1.10.0/24 | Router-1 | LAN / eth1 | 10.1.10.1 | fd00:1:1::1/64 |
| Office-1 | Staff VLAN 10 | Staff PC | eth0 | 10.1.10.10 | fd00:1:1::10/64 |
| WAN Link | WAN - 10.255.0.0/30 | Router-1 | WAN / eth0 | 10.255.0.1 | fd00:ff::1/64 |
| WAN Link | WAN - 10.255.0.0/30 | Router-2 | WAN / eth0 | 10.255.0.2 | fd00:ff::2/64 |
| Office-2 | Staff VLAN 20 - 10.2.20.0/24 | Router-2 | LAN / eth1 | 10.2.20.1 | fd00:2:2::1/64 |
| Office-2 | Staff VLAN 20 | Staff PC | eth0 | 10.2.20.10 | fd00:2:2::10/64 |
| Server LAN | Server LAN - 192.168.1.0/24 | Router-1 | Server / eth2 | 192.168.1.1 | fd00:1:0:99::1/64 |
| Server LAN | Server LAN - 192.168.1.0/24 | Server | enp0s3 | 192.168.1.10 | fd00:1:0:99::10/64 |

## Notes
- WAN link is point-to-point between Router-1 and Router-2.
- Each office has its own Staff VLAN.
- Server has its own /64, it does NOT reuse Office-1 /64.
