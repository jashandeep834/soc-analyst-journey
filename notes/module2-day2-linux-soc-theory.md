# Module 2 Day 2 — Linux for SOC (Theory + Practical)

## Filesystem
Root / tree. /home user files, /etc configuration, /var/log logs, /tmp temporary world-writable, /bin and /usr/bin programs, /root admin home, /proc live process info.

## Permissions
r read 4, w write 2, x execute 1. Owner/group/others.
-rwxr-xr-- = 754 owner full, group read+execute, others read.
777 everyone full control dangerous. SUID runs as owner, privilege escalation risk.
Commands: ls -la, chmod, chown, id, whoami.

## Users and sudo
root UID 0 full admin. /etc/passwd user info readable, /etc/shadow password hashes root only, /etc/group groups, sudo group admin power.
sudo temporary root, logged in auth.log. Unexpected sudo or sudo bash escalation investigation.

## Logs
/var/log/auth.log SSH and sudo: Accepted password like Windows 4624, Failed password like 4625, Invalid user scanning sign.
/var/log/syslog general, kern.log kernel, apache2/access.log web requests. journalctl systemd logs. Log deletion covering tracks.
Commands: grep search, tail -f live watch, wc -l count, last and lastb login history.

## Processes and services
ps aux processes, top live monitor, systemctl service status, ss -tuln listening ports, lsof -i network process.
Suspicious: process from /tmp, web server spawning bash webshell, reverse shell, deleted executable running.

## Persistence
Cron jobs crontab -l and /etc/cron.d, systemd service, SSH authorized_keys unknown key, .bashrc startup, new UID 0 user, sudo group addition, SUID binary.

## SSH
Port 22, key login stronger than password, disable root login, fail2ban brute-force blocking.
Many Failed then one Accepted from same foreign IP possible compromise: block IP, reset/disable account, check sudo/new users/cron/keys, escalate.

## Practical completed in Ubuntu VM (2 Jan 2027)
- id: confirmed normal user in sudo group.
- Created ~/soc-test.txt, set chmod 754 (-rwxr-xr--), then locked it with chmod 600 (-rw-------).
- Checked /etc/passwd (-rw-r--r--, readable by all) and /etc/shadow (-rw-r-----, others have no access).
- Read /var/log/auth.log with sudo tail; own sudo use appears as COMMAND= lines.
- Searched for Failed/Accepted password events. First hit was a false positive: the search words inside my own COMMAND= log line. Filtered those out with grep -v "COMMAND=" — zero real password login events.
- crontab -l: no crontab for my user, clean.
- ps aux: PID 1 /sbin/init owned by root, normal kernel workers.
- ss -tuln: DNS 53 on local resolver, mDNS 5353, WS-Discovery 3702; no 80/443/445 listening.

## Corrections locked in
404 not found, 403 access denied. HTTPS 443, SMB 445.
4688 new process, 4720 new user account created, 1102 audit log cleared.
-rwxr-xr-- = 754.
