# Linux Privilege Escalation

## Objective
Identify misconfigured permissions that allow a low-privileged user to gain root access.

## Initial User
webmaster

## Commands Used

Check sudo permissions:

sudo -l

Switch to root:

sudo su

Verify current user:

whoami

Check user identity and groups:

id

## Findings
- The webmaster user had unrestricted sudo permissions.
- The user was able to execute commands with root privileges.
- Root access was successfully obtained.
- The whoami command confirmed the root user.

## Security Impact
Unrestricted sudo permissions can allow a standard user to gain complete control over a Linux system.

## Recommendations
- Apply the principle of least privilege.
- Restrict sudo permissions to necessary commands.
- Regularly audit the sudoers configuration.
- Monitor privileged command execution.
