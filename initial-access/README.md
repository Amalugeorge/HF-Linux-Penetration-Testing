# Initial Access - SSH Authentication

## Objective
Establish access to the target machine using the recovered lab credentials.

## Target
- Target IP: 10.0.2.8
- Username: webmaster
- Service: SSH
- Port: 22

## Command Used

ssh webmaster@10.0.2.8

## Verification Commands

whoami

hostname

id

## Findings
- SSH authentication was successful.
- Access was obtained as the webmaster user.
- The whoami command confirmed the current user.

## Security Recommendations
- Use strong and unique passwords.
- Disable password-based SSH authentication where appropriate.
- Use SSH keys and multi-factor authentication where supported.
- Restrict SSH access to authorized users.
