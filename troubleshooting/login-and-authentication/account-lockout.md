# Account Lockout

**Skill Level:** Level 1 / Level 2  
**Category:** Accounts & Access  
**Systems:** Active Directory, Microsoft Entra ID, Windows Workstations

## Symptoms

- User receives an “Account locked” or “Your account has been locked” message
- Login attempts denied despite correct password
- User reports repeated password failures across devices

## Troubleshooting Steps

1. Confirm account lockout status in Active Directory or identity provider
2. Unlock the user account according to security policy
3. Review recent login attempts and identify possible sources (workstation, mobile device, VPN, email client)
4. Check for cached credentials on secondary devices (mobile phones, laptops, saved sessions)
5. Instruct user to re‑enter updated credentials on all devices
6. Monitor account briefly to ensure no further automatic lockouts occur

## Escalation Criteria

- Account locks repeatedly after being unlocked
- Lockouts occur across multiple systems or locations
- Suspicion of compromised credentials or brute‑force attempts

## Related Articles

- troubleshooting/accounts-and-access/forgotten-password.md
- troubleshooting/accounts-and-access/group-membership-check.md
- troubleshooting/network/vpn-troubleshooting.md
- processes/ticket-handling/escalation-guidelines.md
