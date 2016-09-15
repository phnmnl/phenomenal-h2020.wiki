This QuickStart guide demonstrates how to set up PhenoMeNal Workflow in your local machine. 

# Overview

This QuickStart guide can help you to set up PhenoMeNal Workflows, based on Galaxy running top of Kubernetes, in your local machine.

Try it out! Here is a link to an example public instance of the [PhenoMeNal Workflow](http://public.phenomenal-h2020.eu/), to get a grasp of what you would get locally.

# Prerequisite

 - Linux or macOS: For a single machine development environment on Linux or Mac OS X, currently the official Kubernetes recommendation is to use [Mini-Kube](http://kubernetes.io/docs/getting-started-guides/minikube/). This is the current preferred way.
 - Windows: There is now experimental support on Windows for running mini-kube. Please see these temporary [directions](Windows-mini-kube).

# Local Installation of PhenoMeNal Workflow

Please download this [bash script](https://raw.githubusercontent.com/phnmnl/docker-galaxy-k8s-runtime/develop/deployment/install-phenomenal.sh) by right-clicking "save link as".

Change the permission of the bash script in a local directory of your choice.

    chmod 744 install-phenomenal.sh

Run the following command in the directory. 

    ./install-phenomenal.sh

This script firstly creates persistent volume for Minikube as well as for Galaxy and other tools. It sets up the Galaxy inside Kubernetes.

# Uninstallation of Local PhenoMeNal Workflow

To uninstall the local PhenoMeNal Workflow, please visit [Uninstallation of Local PhenoMeNal Workflow](Uninstallation-of-Local-PhenoMeNal-Workflow).