# Module 1 Day 4 — TCP Handshake, Ports, Firewall, Proxy, VPN

## TCP 3-way handshake
Client SYN -> Server SYN-ACK -> Client ACK -> data flows.
Flags: SYN start, ACK acknowledge, FIN graceful close, RST reset/closed port.
Sequence numbers track bytes, missing data is retransmitted. States: LISTEN, SYN-SENT, SYN-RECEIVED, ESTABLISHED, TIME-WAIT, CLOSE-WAIT, CLOSED.
SOC: SYN flood DoS (many SYN, no final ACK), port scan replies, beaconing C2 pattern.

## Common ports
21 FTP, 22 SSH, 23 Telnet, 25 SMTP, 53 DNS, 67/68 DHCP, 80 HTTP, 110 POP3, 143 IMAP, 443 HTTPS, 445 SMB, 3306 MySQL, 3389 RDP, 8080 HTTP-alt.
Well-known 0-1023, registered 1024-49151, ephemeral client ports 49152-65535.

## Port scanning
TCP connect scan: full handshake, noisy. SYN scan: half-open, RST after SYN-ACK. UDP scan: slow, ICMP unreachable means closed. FIN/NULL/Xmas: evasion scans.
Port states: open = service listening (SYN-ACK), closed = no service (RST), filtered = firewall drops, no reply.
Nmap basics on own lab only: nmap host, nmap -sV host, nmap -p 22,80,443 host.
SOC detection: many ports from one source quickly, many RST, sequential attempts.

## Firewall, proxy, VPN, IDS/IPS
Firewall: allow/deny by IP/port/protocol. Packet filtering, stateful inspection, NGFW application/user aware, host firewall ufw/Windows. Default deny principle.
Forward proxy: company users -> proxy -> internet, filtering/logging. Reverse proxy: internet -> proxy -> servers, protection/load balancing.
VPN: encrypted tunnel. Remote access and site-to-site. OpenVPN, WireGuard, IPsec. PPTP insecure.
IDS alerts only, IPS blocks inline. Snort and Suricata open-source examples.

## VM practical
ss -tuln listening ports. sudo ss -tunap shows process names/PIDs: systemd-resolve DNS 53, NetworkManager DHCP 68->67, chronyd NTP 323, avahi mDNS 5353, cupsd printing 631.
sudo = Super User Do, temporary admin power. sudo ufw status, nc -vz host port for open/closed check.
