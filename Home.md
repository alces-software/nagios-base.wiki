Welcome to the nagios-base wiki!

### Overview

### Nagios Monitoring Topology

The image below illustrates the arrangement of key monitoring components.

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

    sed -i 's|# \(username\) myusername|\1 <username>|g' /etc/freeipmi/freeipmi.conf
    sed -i 's|# \(password\) mypassword|\1 <password>|g' /etc/freeipmi/freeipmi.conf


Create Nagios Spool Directory

    mkdir /var/spool/nagios

Add the alces-ipmi-check script to cron.hourly

    cp /opt/alces/nagios-base/deps/ipmi/alces-ipmi-check /etc/cron.hourly

### Install Cluster Repositories

If not already installed, install the monitoring client and nagios plugin configuration files for this cluster. Refer to: [nagios-config wiki](https://github.com/alces-software/nagios-configs/wiki) instructions on how to do this.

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

This file is used by the synchronisation script, sync_all.sh. Given the short-hostname, (which is the substring up to and excluding the first dot character (so, in node01.pri.cluster the short-hostname is node01) and the monitoring profile, the sync script will place all configs containing a profile name as a substring, into the correct directory, on the host with the given short-hostname.

    <short-hostname>:<monitoring profile>

Example:

    controller:controller

controller.

While a compute node with the FQDN: node001.pri.viking.alces.network will have the entry: 

    node001:nodes

Save and close the file.

Run sync_all.sh

    ./sync_all.sh

# Server Side Configuration

Create the directory and subdirectories for the new cluster.

    cd /usr/local/nagios/etc/objects
    mkdir -p <cluster>/templates
    mkdir -p <cluster>/hosts

Copy the generic hostgroup file to the <cluster> directory.

    cp generic-cluster/CLUSTER-hostgroup.cfg <cluster>/<cluster>-hostgroup.cfg
    
Substitute the name of the cluster, for the generic placeholder in the config file

     sed -i 's|CLUSTER|<cluster>|g' <cluster>-hostgroup.cfg

Copy the template configs from the generic-cluster folder to the templates folder of the new cluster:

    cp generic-cluster/hosts/* <cluster>/templates

Rename each of the generic template files accordingly.

Update the contents of each generic file to reflect the new cluster:

    find . -name "*.cfg" -exec sed -i 's|CLUSTER|<cluster>|g'  {} \;

The templates for this cluster are now set.

Create the VPN Object

    cd flightcenter-vpn

Obtain the IP address of the VPN endpoint on the new cluster:

    ping <cluster>

Copy one of the flightcenter-vpn object configuratons:

    cp <existing vpn object> <cluster>-vpn.cfg

Update the content

Restart Nagios

## Adding a single Node to Nagios Monitoring

Configuration is required on the server (which receives the passively sent data from the nodes), so the data is presented appropriately, and on the clients. (which are the machines in the clusters which collect and send the data).

### Cluster Side Configuration

### Deploy Configs and Client to New Node

Log in to the controller 

    ssh <controller>


Change directories to the directory containing the nagios sync script.

    cd /opt/alces/nagios-base/install

Use a text editor, to open the file named cluster_monitoring_profile.cfg

    vim cluster_monitoring_profile.cfg

Enter the short hostname of the node to which checks must be deployed to and the monitoring profile, that this type of node is, in the following format:

    <short hostname>:<monitoring profile>

The monitoring profile used by a particular cluster varies from cluster to cluster, but the following are the predominant cases:

|              Short Hostname             |         Monitoring Profile       |
|:---------------------------------------:|:--------------------------------:|
|        admin, infra (except infra02)    |           basic                  |              
|        infra02                          |           slurmaster             |       
|        node                             |           nodes                  |        
|         controller                      |           controlller            |      
|        login, vlogin                    |           login                  |       
|        master                           |           masters                |       
|        oss                              |           oss                    |       
|        nfs                              |           nfs                    |       
|        mds                              |           mds                    |       
|        viz                              |           nodes-with-raid        |       
|                                         |                                  |


# Abstract of Adding a Node to Nagios

### Cluster (Nagios "Client" side)

1. Deploy client scripts and configs to the machine to be monitored.
2. Append the controller's config with the new machines details (for host checking)

#### Flight Center Network (Nagios "Server" side)

1. Add new object definition configuration file for the new host.
2. Add new object to the hostgroup for the cluster.


### Adding the Host Check to the Controller

The checks deployed to each machine are service checks. Each node also has a host check. This check is not deployed to the target node, but instead the cluster controller. The cluster controller will ping the target machine and report the result back to Nagios.

Change to the directory containing the config files for the cluster.

    cd /opt/alces/nagios-configs/

Open the file named: **controller.nagios-check.3min.cfg** and add the new check entry into the config file. It must have the following form:

    "<NODEXX>.pri.<CLUSTER>:__HOST__:/opt/nagios/nagios-plugins/<PLUGIN OR CHECK FILENAME AND ARGUMENTS>"

e.g. 

        "node20.pri.laplace:__HOST__:/opt/nagios/nagios-plugins/check_ping.sh -H node20 -w 200.0,40% -c 400.0,60% -p 1"


Close and save the configuration file.

Change to the directory containing the sync script.

    cd /opt/alces/nagios-base/install

Open the file named: cluster_monitoring_profile.cfg

Ensure the following appears in the file:

machine name: monitoring profile

    controller:controller
    nodeXX:nodes

Refer to the table above for guidance on which profile is correct.

Close the file

Run the sync script:

    ./sync_all.sh

Check data is now going to be sent to the Nagios Server for presentation, alerting and notifications.

### Nagios Server Side Configuration

Once connected to the VPN, login to the nagios2 flight-center

    ssh nagios2

Change to the following directory, replacing the `<cluster>` placeholder with the name of the cluster that has a new machine to be monitored.

    cd /usr/local/nagios/etc/objects/<cluster>/

This directory contains:

* **templates** directory - contains templates for objects specific to this cluster.
* **cluster** directory - contains the object definition files for this cluster, including the hostgroup defintion.

Copy a template, to create a new object definition file for the new machine, substituting the name of the node and cluster, for <host> and <cluster> in the argument given in bold as shown below.

    cp templates/<host-type>.pri.<cluster>.cfg cluster/<node-name>.pri.<cluster>.cfg

e.g. 

    cp templates/node.pri.rscfd1.cfg cluster/node001.pri.rscfd1.cfg

Run the following command, which substitutes the name of the node in for tbe placeholder values in the template.

    cd cluster/
    sed -i 's|<hosttype-type>.pri.CLUSTER|<host>.pri.<cluster>|g' <host>.pri.<cluster>.cfg

e.g 

    cd cluster/
    sed -i 's|node|node001|g' node001.pri.rscfd1.cfg


Add the new node to the hostgroup object file

    sed 's|\(members.*\)|\1 <host>.pri<cluster>|g', <cluster>-hostgroup.cfg


Run the Nagios config file sanity checker, which outputs warnings if there are any config syntax errors, 

    /usr/local/nagios/bin/nagios -v /usr/local/nagios/etc/nagios.cfg

Restart Nagios

    systemctl restart nagios

Verification:

Check:

* The expected monitored objects are presented in the Nagios Web UI

    https://flightcenter-nagios2.flightcenter.alces-flight.com/nagios/

Alerts and Notifications are sent to the #support-alerts channel on Slack.

## Updating Checks on an existing Node