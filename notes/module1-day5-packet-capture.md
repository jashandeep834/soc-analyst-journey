# Module 1 Day 5 — Packet Capture with tcpdump

## Concepts
Packet = chunk of data with layered headers: Ethernet MAC, IP addresses, TCP/UDP ports and flags, application data.
Capture filter decides what to record. Display filter decides what to show after capture.
Wireshark GUI install attempted; tcpdump used for captures on enp0s3.

## Capture 1 ICMP
sudo tcpdump -i enp0s3 icmp with ping -c 4 google.com.
ICMP echo request/reply pairs, sequence 1-4, length 64, round-trip time from timestamps.

## Capture 2 DNS
sudo tcpdump -i enp0s3 port 53 with dig example.com.
A query and answer IPs, ephemeral source port, background connectivity-check, PTR reverse lookup, NXDOMAIN replies.

## Capture 3 TCP handshake and HTTPS
sudo tcpdump -i enp0s3 tcp port 443 with curl -I https://example.com.
Flags [S] SYN, [S.] SYN-ACK, [.] ACK, [P.] data push, [F.] FIN close. Sequence and acknowledgement numbers. TLS data encrypted and unreadable.

## Capture 4 plain HTTP
sudo tcpdump -i enp0s3 -A tcp port 80 with curl http://example.com.
GET request, Host and User-Agent headers, HTTP/1.1 200 OK, Server header and HTML all readable. HTTP has no encryption.

## Ephemeral ports
Temporary random source port for one outgoing connection. Server port fixed, client port temporary, separates simultaneous connections.

## Module 1 revision corrections
Subnet /26 block size 64. ARP maps IP to MAC locally, spoofing enables man-in-the-middle. DHCP DORA ends Acknowledge. MX receives mail, SPF in TXT authorises senders. 401 login needed, 403 forbidden, 404 not found. Asymmetric agrees session key, symmetric encrypts data. SMB 445, HTTPS 443, HTTP 80.
