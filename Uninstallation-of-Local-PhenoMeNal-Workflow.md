# Uninstallation of local PhenoMeNal Workflow

Please download this [bash script](https://raw.githubusercontent.com/phnmnl/docker-galaxy-k8s-runtime/develop/deployment/uninstall-phenomenal.sh) by right-clicking "save link as".

Change the permission of the bash script in a local directory of your choice.

    chmod 744 uninstall-phenomenal.sh

Run the following command in the directory. 

    ./uninstall-phenomenal.sh

This script firstly removes the Galaxy Replication Controller, and then removes the service and persistent volume set for Galaxy in minikube.