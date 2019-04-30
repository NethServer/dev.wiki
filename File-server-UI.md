# File server UI

## Module features

Available

- Shared folders management
- Shared folders audit
- General settings
  - NetBIOS domain name 
  - Global module behavior switches

Planned

- Quota for users, groups, shared folders (xfs_quota)
- GPO -- *should it go to a separate AD app?*
  - Logon/logoff audit (https://github.com/DavidePrincipi/gpoaudit)
  - Home drive letter
  - Roaming profile 
  - ...

## Cockpit UI

- Dashboard
  - smbstatus 
- Shared folders
  - Create new, Edit, Delete
  - Reset permissions
  - Audit trail of filesystems operations
  - Special ACLs
- Global settings
  - Full control grant behavior `{inherit, creator}`
  - Domain Admins home$ full control
  - Domain Admins shared folders full control

## Shared folder object attributes

- name
- description
- owning group name
- owning group access `{ro, rw}`
- guest access `{none, ro, rw}`
- browseable (visible/hidden from network)
- server side recycle bin