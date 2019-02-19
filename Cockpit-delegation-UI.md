## Goal

Delegate access to specific panels to selected users.

## Profile configuration

Each system group can have a delegation profile which describes what pages can be accessed by the users inside the group. The configuration is accessible from the group modification forum inside the "Users" page, under the "System" section.

Only the root user can configure the profiles.

For each group the root user can select:
- zero, one or more pages under the "System" section
- zero, one or more installed applications

### Special user and group

- The group listed inside `config getprop admins group` must have access to all pages
- The user listed inside `config getprop admins user` must have access to all pages

Listed group and user have only one limitation: they can't edit delegation profiles.

### Open problems

- When the system uses a remote Account Provider, the group page is accessible only in read-only mode, so there is no way to configure the delegation profiles

### Known bugs

- An admin user, when accessing the "Settings" page, has access only to the "Change password" form. The user should have access to all available settings
- An applications which uses multi-level APIs (eg. `/usr/libexec/nethserver/api/nethserver-firewall-base/objects`) are not accessible by delegated users.
  Possible fix inside `/etc/sudoers.d/30_nethserver_cockpit_roles`:
  ```
  Cmnd_Alias DOMAINADMINS = /usr/libexec/nethserver/api/*/*/*
  ```

## Main menu

## System

## Applications

## Problems
