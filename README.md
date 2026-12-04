# # HF Linux – Penetration Testing Project

## Project Overview

This project documents a hands-on penetration testing exercise performed against the HF2019-Linux machine in an authorized lab environment.

The objective was to identify exposed services, enumerate the WordPress application, investigate a SQL injection vulnerability in the WP Google Maps plugin, retrieve and crack a password hash, obtain SSH access, and perform privilege escalation.

## Target Information

| Item | Details |
|---|---|
| Target IP | 10.0.2.8 |
| Attacker Machine | Kali Linux |
| FTP | vsftpd 3.0.3 |
| SSH | OpenSSH 7.4p1 |
| Web Server | Apache 2.4.25 |
| WordPress | 5.2.3 |
| Webmin | MiniServ 1.890 |

## Penetration Testing Phases

1. Reconnaissance
2. Scanning and Enumeration
3. Vulnerability Assessment
4. Exploitation – SQL Injection
5. Credential Extraction
6. Password Hash Cracking
7. Initial Access – SSH
8. Privilege Escalation
9. Root Access Verification

## Tools Used

- Kali Linux
- Netdiscover
- Nmap
- WPScan
- Metasploit Framework
- John the Ripper
- SSH

## Key Findings

- Anonymous FTP login was permitted.
- WordPress application files were accessible through FTP.
- WordPress 5.2.3 was identified.
- XML-RPC was enabled.
- Upload directory listing was enabled.
- WP Google Maps SQL injection was investigated and tested.
- A WordPress password hash was retrieved and cracked.
- SSH access was obtained as the webmaster user.
- Excessive sudo permissions allowed privilege escalation to root.

## Learning Outcomes

- Network reconnaissance and host discovery.
- Port scanning and service enumeration.
- WordPress security assessment.
- SQL injection testing.
- Password hash cracking.
- SSH authentication.
- Linux privilege escalation.

## Disclaimer

This project was performed in an authorized lab environment for educational purposes only. No real-world systems were targeted.
