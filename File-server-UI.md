## Module features

Available

- Shared folders management
- Shared folders audit
- General settings
  - NetBIOS domain name 
  - Global module behavior switches

Planned

- Quota for users, groups, shared folders (xfs_quota)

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
  - Time machine support (vfs_fruit) (?)
- Auditing
  - Display data from smbaudit
- Logs
  - [Client specific logging](https://wiki.samba.org/index.php/Client_specific_logging)
  - log list: log.smbd, log.winbind, log.nmbd
- About

## Shared folder object attributes

- name
- description
- owning group name
- owning group access `{ro, rw}`
- guest access `{none, ro, rw}`
- browseable (visible/hidden from network)
- server side recycle bin