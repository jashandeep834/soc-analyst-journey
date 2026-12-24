# Module 1 Day 2 — IP Addressing, Subnetting, ARP, DHCP

## What I learned
- IP address = network part (which network) + host part (which device). Subnet mask/CIDR shows where the split is.
- Private ranges: 10.x, 172.16-31.x, 192.168.x.
- Subnetting block method: block size = 2^(host bits). Ranges start at 0, then keep adding block size. IP falls inside one range: range start = network address, range end = broadcast, middle = usable hosts.
- Usable hosts = 2^(host bits) - 2 (network and broadcast cannot be assigned).
- Examples: 10.0.2.15/24 -> network 10.0.2.0, broadcast 10.0.2.255, 254 hosts. 172.16.5.200/26 -> network 172.16.5.192, broadcast 172.16.5.255, 62 hosts. 172.16.8.45/28 -> network 172.16.8.32, broadcast 172.16.8.47, 14 hosts.
- Binary conversion with place values 128 64 32 16 8 4 2 1. 168 = 10101000, 255 = 11111111.
- Unicast = one to one, broadcast = one to all on subnet, multicast = one to group (224.0.0.0-239.255.255.255).
- ARP maps IP to MAC inside local subnet. ARP table entries: IP, MAC, interface, dynamic/static, state (REACHABLE/STALE). No authentication, so ARP spoofing enables man-in-the-middle.
- DHCP DORA: Discover, Offer, Request, Acknowledge. Device receives IP, subnet mask, default gateway, DNS server, lease time. UDP 67/68.
- VM practical: ip a, ip route, ip neigh, cat /etc/resolv.conf. Watched ARP entry change STALE -> REACHABLE after ping.
