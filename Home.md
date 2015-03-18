# pyvinga wiki
## Introduction
This plug-in allows you to monitor your vSphere environment from Icinga.  It allows you to connect to individual ESXi hosts or centralised vCenter servers.

Example setup on Icinga 1:
![Host Group Service Grid](http://geeklee.co.uk/github/pyvinga1c.png)
![Cluster Group Service Grid](http://geeklee.co.uk/github/pyvinga-demo1.png)
![Datastore Group Service Grid](http://geeklee.co.uk/github/pyvinga-demo3.png)

Example performance graphs with Icinga 1 and PNP4Nagios

![Host Group Service Grid](http://geeklee.co.uk/github/vmtest01-memactive.png)
![Host Group Service Grid](http://geeklee.co.uk/github/vmtest01-dslat.png)

## Road Map
The planned enhancements can be found [here](https://github.com/lgeeklee/pyvinga/wiki/Road-Map)

## Before you begin
Install the [pyVmomi library](https://github.com/vmware/pyvmomi) using pip.

`$ sudo pip install pyvmomi`

## Using this plug-in
There are two methods for configuring this plug-in on each Icinga version

### Icinga 1
1. Using the pyvinga.py script in isolation and [manually configuring](https://github.com/lgeeklee/pyvinga/wiki/Icinga-1-Manual-Configuration) everything
1. Using the vi_setup.py script in the icinga1-setup directory to have a [scripted configuration](https://github.com/lgeeklee/pyvinga/wiki/Icinga-1-Scripted-Configuration).

### Icinga 2
1. Using the pyvinga.py script in isolation and manually configuring everything [Article not started]
1. Use the script supplied in the icinga2-setup directory [Article * script not started]