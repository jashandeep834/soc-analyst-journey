# Linux Commands Cheat Sheet — SOC Basics

## Network identity
- ip a — my IP addresses and interfaces
- ip route — default gateway and routes
- ip neigh — ARP table IP -> MAC, state REACHABLE/STALE
- ping -c 4 host — is host reachable, packet loss, time
- traceroute host — path packets take
- ss -tuln — listening TCP/UDP ports
- ss -tunap — active connections with process (sudo for process names)

## DNS and domain investigation
- dig domain — A record lookup
- dig domain MX — mail servers
- dig domain TXT — SPF and other text records
- whois domain — registrar, creation date, tech contact

## Web and TLS checks
- curl -I https://site — HTTP status and headers only
- openssl s_client -connect site:443 -servername site — TLS certificate check

## Files and logs (Module 2 preview)
- ls -la — list files with permissions
- cat file — show file content
- grep "text" file — search inside file
- tail -f file — watch log live
- ps aux — running processes
- history — commands run before

## Package management
- sudo apt update — refresh package list first
- sudo apt install package -y — install, -y = yes to prompts

## Command structure pattern
command -options target
Example: ping -c 4 google.com = ping, count 4, target google.com.
Pipe | sends output of left command into right command. Semicolon ; runs commands one after another.
