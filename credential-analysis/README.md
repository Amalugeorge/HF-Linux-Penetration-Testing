# Credential Analysis and Password Hash Cracking

## Objective
Analyze the password hash obtained during the SQL injection assessment and evaluate password security.

## Tool Used
John the Ripper

## Hash Type
WordPress Password Hash (phpass)

## Commands Used

Create a file to store the hash:

nano pass1.txt

Run John the Ripper:

john --wordlist=/usr/share/wordlists/rockyou.txt pass1.txt

Display the cracking result:

john --show pass1.txt

## Findings
- A WordPress password hash was obtained.
- John the Ripper successfully recovered the corresponding password in the lab.
- The recovered password was used for the next authentication phase.

## Security Recommendations
- Enforce strong passwords.
- Avoid password reuse.
- Use multi-factor authentication.
- Monitor repeated authentication attempts.

## Note
The actual password and password hash have been redacted for security.
