# Icinga 1 - Manual Configuration
## Security
The user requesting performance statistics and access to properties only needs read-only rights.

### ESXi
1. Create a new local user (e.g. svc-pyvinga)
1. Add this user to a read-only group

### vCenter
1. Assign a user from an authentication domain to the read-only role

## Icinga User Variables
1. Create a new cfg file in your Icinga objects directory (e.g. /etc/icinga/objects/vi_vars.cfg in Ubuntu).
1. Create paired user/password variables for your ESXi hosts and/or vCenter instances. Start at USER3, e.g.

`$USER3$=svc-pyvinga

$USER4$=myp4ssword`

1. Set the owner of this file to be root:nagios (or root:icinga depending on installation)
TIP: check the owner of the icinga/resource.cfg and set it to the same as this.
1. Set the permissions of this file to 640 (rw-r----)

