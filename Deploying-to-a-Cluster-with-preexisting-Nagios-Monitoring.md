This guide illustrates how to deploy to a Cluster that already has Nagios plugins deployed on to it in some form.

## Preparation

### Correctly set the config files in the Nagios-Config Repository

Clone the Nagios-Config Repository

  git clone https://github.com/alces-software/nagios-configs.git

Checkout to the branch used for the cluster that is the deployment target.

  git checkout <cluster>

Obtain a directory listening to observe the config files present:

  ls -l

Log in to the Nagios Web UI. In the menu on the left pane, select **Host Groups**

Select the appropriate Cluster by clicking on the hyperlink: <cluster> cluster (NOT (<cluster>)). This will display a table containing the hosts and the services that are monitored on them. Use this as a guide to select the correct services that must be present in each nrds.cfg file.

The following is an approximate guide for the types of "profile that correspond to each machine", it is not absolute and may require some confirmation.


|  Monitoring Profile Name   |            System Hostname             |
|----------------------------|----------------------------------------|
|  basic                     | admin0x, infra01, infra02              |
|  slurmaster                | infra02                                |
|  nodes                     | node0x, node00x, phi0x, gpu0x, hnode0x |
|  nodes-with-raid           | himem0x, viz0x                         |
|  controller                | controller                             |
|  backup                    | backup                                 |
|  login                     | login0x, vlogin0x                      |
|  masters                   | master0x, hmaster0x, hhablock0x        |
|  mds                       | mdsX                                   |
|  nfs                       | nfsX                                   |


| Tables        | Are           | Cool  |
| ------------- |:-------------:| -----:|
| col 3 is      | right-aligned | $1600 |
| col 2 is      | centered      |   $12 |
| zebra stripes | are neat      |    $1 |
