# Module 1 Day 1 — Networking Basics

Completed: TryHackMe Introductory Networking and Networking Concepts rooms.

## What I learned
- OSI model (7 layers) vs TCP/IP model (4 layers), and how they map to each other.
- Network layer uses IP addresses for routing between networks; Data Link layer uses MAC addresses inside a local network.
- TCP is connection-oriented and reliable — it resends lost data. Used for web, email, SSH.
- UDP is connectionless and fast — no resends. Used for streaming, video calls, DNS.
- TCP gives reliability, not security. Encryption comes from TLS (HTTPS).
- Encapsulation: each layer adds its own header as data moves down the stack; decapsulation removes them on arrival.
- Ports identify the service/application: 443 HTTPS, 22 SSH, 53 DNS, 3389 RDP.
- SOC relevance: analysts watch ports and protocols to spot scanning, unusual outbound connections, and malware command-and-control traffic.
