This guide illustrates a method of deploying Nagios monitoring clients to a cluster that already has Nagios plugins deployed on to it in some form.

## Preparation

### Correctly set the configuration files in the Nagios-Config Repository

Clone the Nagios-Config Repository:

    git clone https://github.com/alces-software/nagios-configs.git 

Checkout to the branch used for the cluster that is the deployment target.

    git checkout <cluster>

The active branch can be displayed using the command:

    git status

Obtain a directory listening to observe the config files present:

    ls -l

Log in to the Nagios Web UI. In the menu on the left pane, select **Host Groups**

Select the appropriate Cluster by clicking on the hyperlink: <cluster> cluster (NOT (`<cluster>`)). This will display a table containing the hosts and the services that are monitored on them. Use this as a guide to select the correct services that must be present in each nrds.cfg file.

The following is an approximate guide for the types of "profile that correspond to each machine", it is not absolute and may require some confirmation. They do however, provide a good starting point.


|  Monitoring Profile Configuration Name   |            System Hostname             |
|:----------------------------------------:|:--------------------------------------:|
|  basic.nrds.cfg                          | admin0x, infra01, infra02              |
|  slurmaster.nrds.cfg                     | infra02                                |
|  nodes.nrds.cfg                          | node0x, node00x, phi0x, gpu0x, hnode0x |
|  nodes-with-raid.nrds.cfg                | himem0x, viz0x                         |
|  controller.nrds.cfg                     | controller                             |
|  backup.nrds.cfg                         | backup                                 |
|  login.nrds.cfg                          | login0x, vlogin0x                      |
|  masters.nrds.cfg                        | master0x, hmaster0x, hhablock0x        |
|  mds.nrds.cfg                            | mdsX                                   |
|  nfs.nrds.cfg                            | nfsX                                   |

Each profile must be customised for the cluster.

The config files are in two conceptual parts:

1) Metadata

The syntax of the metadata is as follows:

    DIRECTIVE="<value>"

2) Plugins 

The syntax of this section is as follows:

    command[<service_description>]=<full path of the check> <arguments to the check>

The <service_description> corresponds to the service_description field of the object that represents the host or service being monitored as defined on the server side.

Open one of the config files <profile>.nrdp.cfg, then select one of the hosts that uses that type of profile. Using the table shown above, select one of the hosts in the **System Hostname** column, that corresponds to a Monitoring Profile shown in the same row, e.g. node0x uses nodes.nrds.cfg

Then, search for this host in the Nagios Web UI and ensure that the services that are under monitor for this host match the entries in the `profile`.nrds.cfg.

Repeat this for each profile.

### Commit and Push Upstream

These changes should now be commited to and pushed to the upstream branch for this repostory.

    git add *
    git commit -m "Set NRDP configuration profiles for cluster <cluster>"
    git push origin <cluster>

## Download and Install Nagios Repos on a Cluster Controller

Download the config file used by the installation script.

    curl -O https://raw.githubusercontent.com/alces-software/nagios-base/master/install/nagios_install.cfg

Download and run the installation script.

    curl https://raw.githubusercontent.com/alces-software/nagios-base/master/install/install_nrds.sh | /bin/bash

Cloning of the Nagios-base repository and the Nagios Configs branch will now commence.

### Map each host to the profile it is a member of

Change to the install directory of the nagios-base repository clone:

    cd /opt/alces/nagios-base/install

Run the following command:

    nodeattr -n <gender> > cluster_monitoring_profile.cfg

This lists the names of the hosts that files will be pushed to from the controller:

Use the following command to create the mapping:

    sed -i 's|\(<host>.*\)|\1:<profile>|g' cluster_monitoring_profile.cfg

example:

To create the mapping of nodes to the nodes.nrds.cfg

    sed -i 's|\(node.*\)|\1:nodes|g' cluster_monitoring_profile.cfg

To create the mapping of infra02 to the slurmaster.nrds.cfg

    sed -i 's|\(infra02\)|\1:slurmaster|g' cluster_monitoring_profile.cfg

### Stop Existing Notifications on all Cluster members

This simplifies incoming data from the monitored hosts and services.

    pdsh -A 'crontab -u nagios -r'
    
### Synchronizing Plugins and Checks

### Distribute Nagios Monitors over the cluster.

Run sync_all.sh

    ./sync_all.sh