# Cloud-deploy-kubenow


This tutorial is designed to help users to set up a PhenoNeNal CRE on [Amazon](https://github.com/phnmnl/phenomenal-h2020/wiki/Deploy-on-Amazon-Web-Services), [Google Cloud](https://github.com/phnmnl/phenomenal-h2020/wiki/Deploy-on-Google-Cloud-Platform), [Microsoft Azure](https://github.com/phnmnl/phenomenal-h2020/wiki/Deploy-on-Microsoft-Azure) or in a public or private [OpenStack](https://github.com/phnmnl/phenomenal-h2020/wiki/Deploy--on-OpenStack) environment through the command-line: Special cases (private OpenStack, or for developers) when you want to use the infrastructure provisioning procedure without the web GUI. Alternatively, use the [PhenoMeNal portal](http://portal.phenomenal-h2020.eu) to launch a CRE on your preferred cloud provider.

## Prerequisites

List of tools that need to be installed on your local machine, in order to provision Phenomenal-KubeNow:
- [Git](https:git-scm.com/) to clone/download the install scripts from github repo
- [Docker](https://www.docker.com/) to run the container with all other dependencies

## Get PhenoMeNal-KubeNow


Phenomenal-KubeNow is distributed via [GitHub](http://github.com). Clone the repository to the computer from where you want to control the cluster (or on the KVM host if you are deploying bare metal):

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

[Deploy on Microsoft Azure](Deploy-on-Microsoft-Azure)

[Deploy on Openstack](Deploy--on-OpenStack)

[Deploy on Bare metal (KVM)](Deploy-on-a-local-server-(bare-metal))

# PhenoMeNal help and support
[For feedback and help](http://phenomenal-h2020.eu/home/help/)