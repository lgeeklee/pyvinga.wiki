Security

The user requesting performance statistics and access to properties only needs read-only rights.

ESXi

Create a new local user (e.g. svc-pyvinga)
Add this user to a read-only group
vCenter

Assign a user from an authentication domain to the read-only role
Clone

Clone this repository to your location of choice (e.g. /opt)
sudo git clone https://github.com/lgeeklee/pyvinga.git
Change the owner of the pyvinga folder to root:nagios (or root:icinga depending on installation)
Icinga User Variables

Create a new cfg file in your Icinga objects directory (e.g. /etc/icinga/objects/vi_vars.cfg in Ubuntu).
Create paired user/password variables for your ESXi hosts and/or vCenter instances. Start at USER3, e.g.
$USER3$=svc-pyvinga
$USER4$=myp4ssword

TIP: You may only need one username variable if this is the same for each host/vCenter.

Set the owner of this file to be root:nagios (or root:icinga depending on installation)
TIP: check the owner of the icinga/resource.cfg and set it to the same as this.
Set the permissions of this file to 640 (rw-r----)