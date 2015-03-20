# Icinga 1 - Manual Configuration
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
TIP: check the owner of the icinga/resource.cfg and set the owner of vi_vars.cfg to the same as resource.cfg.
* Set the permissions of this file to `640` (rw-r----)

## Icinga Command(s)
You'll also need to set up one or more Icinga command objects.  The number you set up depends on the combination of user/passwords you have (e.g. different across hosts or between vCenter and ESXi)

* Create a new cfg file in your Icinga objects directory (e.g. /etc/icinga/objects/vi_commands.cfg in Ubuntu).
* Copy the following command, replacing /opt/pyvinga with the location you cloned this repository)

![Icinga Command Object](http://geeklee.co.uk/github/pyvinga1f1.png)

The command line for Icinga is:

`/opt/pyvinga/pyvinga.py -s $ARG1$ -u $USER3$ -p $USER4$ -n $ARG2$ -e '$HOSTNAME$' -r $ARG3$ -w $ARG4$ -c $ARG5$`

This command is called with the following variables:
* $ARG1$ - This should be the ESXi host or vCenter server FQDN
* $ARG2$ - This is the type of entity being requested (e.g. vm, host or datastore)
* $ARG3$ - This is the counter/information object name being requested (e.g. core, mem.active)

NOTE: All these variables are supplied as part of the service/object check_command directives later.

TIP: A full list of counter/information objects can be found [here](https://github.com/lgeeklee/pyvinga/wiki/Counter---Information-objects).

## Icinga Host, Service Objects
Here is a brief example configuration showing a host group, host and service:

**Host Group**<br/>
![Host Group](http://geeklee.co.uk/github/pyvinga1g.png)

**Host**<br/>
![Host](http://geeklee.co.uk/github/pyvinga1i3.png)

**Service**<br/>
![Service](http://geeklee.co.uk/github/pyvinga1h2.png)

The above example will produce the following Icinga 1 output:

![Host Group Grid](http://geeklee.co.uk/github/pyvinga1j.png)

![Host and Service Detail for Host Group](http://geeklee.co.uk/github/pyvinga1k.png)
