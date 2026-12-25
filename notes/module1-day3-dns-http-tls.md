# Module 1 Day 3 — DNS and HTTP/HTTPS/TLS

## DNS records
- A: domain -> IPv4. AAAA: domain -> IPv6. CNAME: alias -> real name. MX: mail server with priority. TXT: text/security proofs (SPF, DKIM, DMARC). NS: authoritative name servers. PTR: reverse IP -> name. SOA, SRV, CAA.
- dig output reading: status NOERROR, QUESTION/ANSWER/ADDITIONAL sections, TTL cache seconds, MX priority, server 127.0.0.53 UDP 53.
- SPF in TXT lists servers allowed to send email for a domain.

## DNS attacks
- Spoofing/cache poisoning: fake DNS answer, defence DNSSEC.
- Tunnelling: data hidden inside DNS queries for exfiltration/C2.
- DGA: malware generates thousands of random domains daily, registers one for C2. Detection: NXDOMAIN storm, random names, beaconing.
- Hijacking: DNS settings changed. Typosquatting: lookalike domains.

## HTTP/HTTPS/TLS
- Methods: GET fetch, POST send data, PUT/PATCH update, DELETE remove.
- Status codes: 200 OK, 301 permanent redirect, 401 unauthorized, 403 forbidden, 404 not found, 500 server error.
- Headers: Content-Type, Set-Cookie, User-Agent, Server, Location, security headers X-Frame-Options and Content-Security-Policy.
- HTTP is plain text. HTTPS = HTTP + TLS encryption + certificate identity check.
- TLS handshake: Client Hello, Server Hello + certificate, verification, key exchange, encrypted session. Asymmetric crypto agrees session key, symmetric crypto encrypts data.
- VM practical: dig MX/TXT, curl -I http/https (301 redirects, HTTP/1.1 vs HTTP/2 headers), openssl s_client certificate check (subject, issuer, Verify return code 0 ok).
- Linux lessons: apt update before install, -y means yes to prompts, pipe | connects commands vs semicolon ; separates them.
