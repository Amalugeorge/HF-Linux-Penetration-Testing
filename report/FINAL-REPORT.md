# HF Linux - Penetration Testing Final Report

## 1. Project Overview

A penetration testing exercise conducted against the HF2019-Linux machine in an authorized lab environment.

## 2. Target Information

| Item | Details |
|---|---|
| Target | HF2019-Linux |
| Target IP | 10.0.2.8 |
| Attacker | Kali Linux |
| Operating System | Linux |

## 3. Tools Used

- Netdiscover
- Nmap
- WPScan
- Metasploit Framework
- John the Ripper
- SSH

## 4. Testing Methodology

1. Reconnaissance
2. Scanning and Enumeration
3. Vulnerability Assessment
4. SQL Injection Testing
5. Credential Analysis
6. Password Hash Cracking
7. Initial Access through SSH
8. Linux Privilege Escalation
9. Root Access Verification

## 5. Key Findings

- Anonymous FTP access was permitted.
- WordPress application files were accessible through FTP.
- WordPress 5.2.3 was identified.
- SQL injection was exploited through the WP Google Maps module.
- A WordPress password hash was retrieved and cracked.
- SSH access was obtained as webmaster.
- Unrestricted sudo permissions allowed escalation to root.

## 6. Overall Impact

The identified weaknesses allowed access to sensitive application information and ultimately full administrative control of the target machine.

## 7. Recommendations

- Disable anonymous FTP access.
- Restrict access to sensitive application files.
- Update WordPress and vulnerable plugins.
- Fix SQL injection vulnerabilities using parameterized queries.
- Enforce strong passwords and MFA.
- Apply least-privilege sudo permissions.
- Regularly audit system configurations.

## 8. Conclusion

The assessment demonstrated how multiple security weaknesses can be combined to compromise a Linux system.

This project provided practical experience in network reconnaissance, web application testing, credential analysis, SSH access, and Linux privilege escalation.

## 9. Disclaimer

This assessment was performed in an authorized lab environment for educational purposes only.
