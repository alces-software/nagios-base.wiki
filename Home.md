Welcome to the nagios-base wiki!

## Installation

Log in to the controller.

    ssh <cluster>

Download the config file for the installer.

    curl -O https://raw.githubusercontent.com/alces-software/nagios-base/master/install/nagios_install.cfg

Download and run the installation script.

    curl https://raw.githubusercontent.com/alces-software/nagios-base/master/install/install_nrds.sh | /bin/bash

Cloning of the Nagios-base repository and the Nagios Configs branch will now commence.