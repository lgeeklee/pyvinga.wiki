# Icinga 1 - Scriped Configuration
## Security
The user requesting performance statistics and access to properties only needs read-only rights.

### ESXi
* Create a new local user (e.g. svc-pyvinga)
* Add a permission to the ESXi host that contains the new local user and the Read-only role

### vCenter
* Add a permission to the vCenter hierarchy that contains a user from an authentication domain and the Read-only role

## Clone
* Clone this repository to your location of choice (e.g. /opt)<br/>
`sudo git clone https://github.com/lgeeklee/pyvinga.git`
* Change the owner of the pyvinga folder to `root:nagios` (or `root:icinga` depending on installation)

## Icinga User Variables
* Create a new cfg file in your Icinga objects directory (e.g. /etc/icinga/objects/vi_vars.cfg in Ubuntu).
* Create paired user/password variables for your ESXi hosts and/or vCenter instances. Start at USER3, e.g.

`$USER3$=svc-pyvinga`<br/>
`$USER4$=myp4ssword`

TIP: You may only need one username variable if this is the same for each host/vCenter.

* Set the owner of this file to be `root:nagios` (or `root:icinga` depending on installation)<br/>
TIP: check the owner of the icinga/resource.cfg and set it to the same as this.
* Set the permissions of this file to `640` (rw-r----)

## Icinga Commands and Objects

* Change to the icinga1-setup directory (e.g. `$ cd /opt/pyvinga/icinga1-setup`)
* Edit the vi_setup.py file and update the domain_name variable (near the top)
* Run (with sudo) the vi-setup command against an ESXi host or vCenter instance (the entity name):

`$ sudo python vi_setup.py -e <entity_name> -u <user> -p <password>`

* If you then browse to /etc/icinga/objects there should be a set of .cfg files.  For vCenter they are grouped by Datacenter name (with a file for the hostgroups config and host config) and a single file for defined services.

* Restart Icinga 

`sudo service icinga restart` (on Ubuntu)

Example small vCenter hierarchy:

![Example small vCenter hierarchy](http://www.geeklee.co.uk/github/pyvinga1l2.png)

## Counter Defaults 
The following defaults are placed into the command definitions as part of this scripted configuration:

##Virtual Machine
Parameter | Warning | Critical
--- | --- | ---
core | 0 (N/A) | 0 (N/A)
status | 0 (N/A) | 0 (N/A)
cpu.ready | 5 (%) | 10 (%)
cpu.usage | 50 (%) | 90 (%)
mem.active | 80 (%) | 90 (%)
mem.shared | 98 (%) | 99 (%)
mem.balloon | 50 (%) | 60 (%)         
datastore.io | 250 (IOPS) | 500 (IOPS)
datastore.latency | 10 (ms) | 20 (ms)
network.usage | 10 (Mbps) | 100 (Mbps)

## Host
Parameter | Warning | Critical
--- | --- | ---
core | 0 (N/A) | 0 (N/A)

## Datastore
Parameter | Warning | Critical
--- | --- | ---
status | 0 (N/A) | 0 (N/A)
space | 75 (%) | 85 (%)

## Cluster
Parameter | Warning | Critical
--- | --- | ---
status | 0 (N/A) | 0 (N/A)
