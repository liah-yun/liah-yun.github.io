# Login Authentication Errors

**Skill Level:** Level 1 / Level 2  
**Category:** Accounts & Access  
**Systems:** Active Directory, Microsoft Entra ID, Windows Workstations, VPN

## Symptoms

- User receives incorrect password, authentication, or sign‑in error messages
- User can authenticate on some systems but not others
- Authentication failures occur unexpectedly or intermittently

## Troubleshooting Steps

1. Verify user identity according to security procedures
2. Confirm account status (enabled, not locked, not expired)
3. Check for recent password resets or credential changes
4. Review authentication source (workstation, VPN, email, mobile device)
5. Identify cached or outdated credentials on secondary devices
6. Clear cached credentials where applicable
7. Test authentication on a known‑good system

## Escalation Criteria

- Authentication failures continue across multiple systems
- Account repeatedly locks during login attempts
- Suspected credential compromise or identity system outage

## Related Articles

- troubleshooting/accounts-and-access/forgotten-password.md
- troubleshooting/accounts-and-access/account-lockout.md
- troubleshooting/network/vpn-troubleshooting.md
- processes/ticket-handling/escalation-guidelines.md
