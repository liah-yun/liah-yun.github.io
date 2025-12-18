# Incorrect Permissions

**Skill Level:** Level 2  
**Category:** Accounts & Access  
**Systems:** Active Directory, Windows File Servers

## Symptoms

- User has more or less access than expected
- Access does not match role or department
- Access inconsistencies between similar users

## Troubleshooting Steps

1. Confirm expected access based on role definition
2. Review user group memberships
3. Compare permissions against a working user in the same role
4. Identify direct permissions assigned to the user (if any)
5. Remove direct permissions and apply correct group-based access
6. Test access and document changes

## Escalation Criteria

- Lack of documented access model
- Permissions affect sensitive or regulated data
- Structural changes to group design are required

## Related Articles

- troubleshooting/accounts-and-access/group-membership-check.md
- troubleshooting/accounts-and-access/shared-folder-access.md
- administration/active-directory/permissions-models.md
