Welcome to the nagios-base wiki!

### Overview

The image illustrates the organisation of Nagios Deployment Architecture

Purple dashed lines represent the ability to
* pull down changes to a local git repository from github 
* push changes to a github repository from a local repo installed in a controller.

Red dashed lines represent rsync actions, moving Nagios files and directories from the local Nagios repository on the controller, to a target directory on any of the file systems on a given cluster.

![Nagios Deployment Architecture](https://raw.githubusercontent.com/alces-software/nagios-base/master/Nagios%20Architecture.png)

## Installation

### Prerequisites

Install free-ipmi tool on the controller:

    yum --disablerepo epel -y install freeipmi

Enter username and password:

    vim /etc/freeipmi/freeipmi.conf

Add to the config file:

    username <username>
    password <password>

Create Nagios Spool Directory

    mkdir /var/spool/nagios

Add the alces-ipmi-check script to cron.hourly

    vim /etc/cron.hourly/alces-ipmi-check

Paste the following:

#!/bin/bash
# script to retrieve IPMI sensors output

export PATH=/opt/metalware/opt/pdsh/bin:/opt/metalware/opt/genders/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/root/bin

`[[ ! -x /opt/metalware/opt/genders/bin/nodeattr ]] && exit 0`
`[[ ! -d /var/spool/nagios/ipmi-check ]] && mkdir -p /var/spool/nagios/ipmi-check && chown -R nagios /var/spool/nagios/ipmi-check`
`[[ ! -d /var/spool/nagios/ecc-check ]] && mkdir -p /var/spool/nagios/ecc-check && chown -R nagios /var/spool/nagios/ecc-check`

`. /etc/profile`

`for node in `nodeattr -s compute` `nodeattr -s storage` master1 master2`
`do`
   `ipmi-sensors -f -D LAN_2_0 -h $node.bmc > /dev/null 2>&1`
   `ipmi-sensors -D LAN_2_0 -h $node.bmc > /var/spool/nagios/ipmi-check/$node.ipmi.out 2>&1`
   `ipmi-sel -D LAN_2_0 -h $node.bmc 2> /dev/null > /var/spool/nagios/ecc-check/$node.ecc.out 2>&1`

`done`

`# remove files for login nodes`
`rm -f /var/spool/nagios/ecc-check/login* /var/spool/nagios/ipmi-check/login*`


### Install Cluster Repositories

Before proceeding, ensure that the Configuration for the cluster that will be monitored is correctly set. Refer to for the [nagios-config wiki](https://github.com/alces-software/nagios-configs/wiki) instructions on how to do this.

Log in to the controller.

    ssh <cluster>

Download the config file used by the installation script.

    curl -O https://raw.githubusercontent.com/alces-software/nagios-base/master/install/nagios_install.cfg

On some clusters, it may be necessary to direct https traffic through a http proxy. Use the following command to do this:

    export HTTPS_PROXY=http://10.78.0.10:3128; export HTTP_PROXY=$HTTPS_PROXY

Then repeat the previous curl command, shown above.

Download and run the installation script.

    curl https://raw.githubusercontent.com/alces-software/nagios-base/master/install/install_nrds.sh | /bin/bash

Cloning of the Nagios-base repository and the Nagios Configs branch will now commence.

### Synchronizing Plugins and Checks

Now, the correct content must be synced.

Change directory to the installation directory.

cd /opt/alces/nagios-base/install/

Open the file

    cluster_monitoring_profile.cfg

The format of an entry is: hostname:profile on a single line, such that hostname is the first string preceding the first . (dot character) in the cluster member's FQDN, as obtained by the hostname -f command and profile is the Nagios monitoring profile. For instance, the cluster machine with the FQDN: controller.pri.viking.alces.network that requires the controller profile, should have the following entry:

    controller:controller

While a compute node with the FQDN: node001.pri.viking.alces.network will have the entry: 

    node001:nodes

Save and close the file.

Run sync_all.sh

    ./sync_all.sh

## Storage Check Dependencies

Install MegaCli

    yum install MegaCli

# Server Side Configuration

Log in to flightcenter-nagios2

Change directory to the objects directory:

    cd /usr/local/nagios/etc/objects
