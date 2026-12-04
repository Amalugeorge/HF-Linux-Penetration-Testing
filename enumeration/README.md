# Enumeration

## Objective
Gather detailed information about the services and applications discovered during scanning.

## 1. FTP Enumeration

Port: 21
Service: vsftpd 3.0.3

### Command Used
ftp 10.0.2.8

### Findings
- Anonymous FTP login was allowed.
- WordPress application files were accessible.
- wp-config.php was identified.

## 2. WordPress Enumeration

Port: 80
Application: WordPress 5.2.3

### Command Used
wpscan --url http://10.0.2.8

### Findings
- WordPress version identified: 5.2.3.
- XML-RPC was enabled.
- readme.html was accessible.
- Upload directory listing was enabled.
- WP-Cron was externally accessible.
- Twenty Seventeen theme version 2.2 was identified.

## Conclusion
FTP and WordPress enumeration revealed potentially sensitive information and areas requiring further security assessment.
