# Uninstallation of local PhenoMeNal Workflow

Please download this [bash script](https://raw.githubusercontent.com/phnmnl/docker-galaxy-k8s-runtime/develop/deployment/uninstall-phenomenal.sh) by right-clicking "save link as".

Change the permission of the bash script in the directory.

    chmod 744 uninstall-phenomenal.sh

Run the following command in a local directory of your choice. 

    ./uninstall-phenomenal.sh

This script firstly remove sets up of Galaxy and then remove persistent volume for Qinikube as well as for Galaxy and other tools.