# Cloud-deploy-kubenow


This tutorial is designed to help users to set up a PhenoNeNal CRE on Amazon, Google Cloud or in a public or private OpenStack environment through the command-line. Normally, you would use the convenient [PhenoMeNal portal](http://portal.phenomenal-h2020.eu) to launch a CRE on the supported cloud providers, which under the hood is using the procedure below. But in special cases (private OpenStack, or for developers) you want to use the infrastructure provisioning procedure without the web GUI.

Prerequisites
-----------

There are some tools that you need installed on your local machine, in order to provision Phenomenal-KubeNow:
- [Git](https:git-scm.com/) to clone/download the install scripts from github repo
- [Docker](https://www.docker.com/) to run the container with all other dependencies

Get Phenomenal-KubeNow
-----------

Phenomenal-KubeNow are distributed via [GitHub](http://github.com), and you should clone the repository to your computer from where you want to control the cluster (or on the KVM host if you are deploying bare metal):

    # the repository contains submodules therefore `--recursive` parameter when cloning e.g.
    git clone --recursive https://github.com/phnmnl/cloud-deploy-kubenow.git
    
    cd cloud-deploy-kubenow
    
    # If you later want to pull latest version and also pull latest submodule updates:

    git pull --recurse-submodules
    git submodule update --recursive --remote

All of the commands in this documentation are meant to be run in the cloud-deploy-kubenow directory.

Now follow the links below depending on your cloud provider:

[Deploy on Amazon Web Services](Deploy-on-Amazon-Web-Services)

[Deploy on Google Cloud Platform](Deploy-on-Google-Cloud-Platform)

[Deploy on Openstack](Starting-up-a-PhenoMeNal-VRE-on-OpenStack)

[Deploy on Bare metal (KVM)](Starting-a-PhenoMeNal-CRE-on-a-local-server-(bare-metal))

# PhenoMeNal help and support
[For feedback and help](http://phenomenal-h2020.eu/home/help/)
