# pyvinga Manual Configuration - Icinga 1
## Security
The user requesting performance statistics and access to properties only needs read-only rights.

### ESXi
1. Create a new local user (e.g. svc-pyvinga)
2. Add this user to a read-only group

### vCenter
1. Assign a user from an authentication domain to the read-only role

## Icinga User Variables
1. Create a new cfg file in your Icinga objects directory (e.g. /etc/icinga/objects/vi_vars.cfg in Ubuntu).
