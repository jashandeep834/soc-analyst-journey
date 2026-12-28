# Module 2 Day 1 — Windows for SOC

## Accounts
Standard user, Administrator, SYSTEM highest local power. UAC elevation popup. Groups Administrators/Users/Remote Desktop Users. SID unique identifier.

## Event Viewer
Security log is SOC gold. System, Application, Setup logs.
Event IDs: 4624 logon success, 4625 logon failure, 4634 logoff, 4672 admin privileges, 4688 process created, 4720 user created, 4726 user deleted, 4732 added to group, 4740 account lockout, 7045 service installed, 1102 audit log cleared.
Logon types: 2 interactive, 3 network, 4 batch, 5 service, 7 unlock, 10 RDP.

## Processes and persistence
explorer desktop, svchost services, lsass credentials, LOLBins powershell/cmd/wscript/mshta/rundll32 abused by attackers.
Suspicious: process from Downloads/AppData/Temp, WINWORD spawning powershell, misspelled names, unsigned random names.
Registry Run keys HKCU/HKLM Software Microsoft Windows CurrentVersion Run auto-start at logon. Persistence survives reboot via Run keys, services, scheduled tasks, Startup folder.

## Windows security tools
Defender Antivirus kills malware: real-time, signatures, behaviour, cloud, tamper protection, controlled folder access.
Defender Firewall controls inbound/outbound traffic, profiles Domain/Private/Public.
BitLocker encrypts disk at rest, TPM plus recovery key, protects stolen laptop.
SmartScreen warns on unknown files and phishing sites by reputation.

## Practical
Event Viewer Security log filtered 4624,4625. SYSTEM Type 5 service logon observed.
Commands: whoami, whoami /groups, net user, net localgroup administrators, ipconfig /all, tasklist.
