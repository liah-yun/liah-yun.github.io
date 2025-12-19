# Group Membership Issues

**Skill Level:** Level 2  
**Category:** Accounts & Access  
**Systems:** Active Directory, Microsoft Entra ID

## Symptoms

- User loses access to resources after a role or department change
- User does not have the same access as peers in the same role
- Access changes do not take effect immediately

## Troubleshooting Steps

1. Confirm the user’s current role and department with management or HR records
2. Review user group memberships in Active Directory or identity platform
3. Compare group membership against a known working user in the same role
4. Identify any missing or incorrect security groups
5. Add or remove group memberships as required
6. Force policy refresh or request user log out and log back in
7. Verify access to affected resources

## Escalation Criteria

- Group structure does not align with documented access model
- Multiple users affected by the same group issue
- Role‑based access standards require review or redesign

## Related Articles

- troubleshooting/accounts-and-access/group-membership-check.md
- troubleshooting/accounts-and-access/shared-folder-access.md
- administration/active-directory/group-design.md
