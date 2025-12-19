# Shared Folder Access

**Skill Level:** Level 1 / Level 2  
**Category:** Accounts & Access  
**Systems:** Windows File Server, Active Directory

## Symptoms

- User receives “Access Denied” when opening a shared folder
- Folder is visible but cannot be accessed
- User reports recent role or department change

## Troubleshooting Steps

1. Confirm user identity and affected folder path
2. Verify user group membership in Active Directory
3. Check share permissions on the file server
4. Check NTFS permissions on the folder
5. Test access using direct UNC path
6. Refresh group membership and log the user out/in
7. Confirm access restored

## Escalation Criteria

- Permission inheritance is broken
- Multiple users are affected
- Permissions model review is required

## Related Articles

- troubleshooting/accounts-and-access/group-membership-issues.md
- troubleshooting/accounts-and-access/incorrect-permissions.md
- administration/active-directory/group-design.md
