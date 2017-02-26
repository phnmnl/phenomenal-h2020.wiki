This page will guide you to set up a PhenoNeNal CRE on a local server (bare metal).


Prerequisites
-----------

There are some tools that you need installed on your local machine, in order to provision Phenomenal-KubeNow:
- [Git](https:git-scm.com/) to clone/download the install scripts from github repo
- [Vagrant](http://terraform.io/) (1.9.1 or higher) to fire-up the virtual machines on the host computer
- [VirtualBox](http://terraform.io) (5.0 or higher) virtual machines provider
- [Ansible](http://ansible.com/) (2.2.0.0 or higher) to provision the VMs (e.g. install and configure networking, reverse proxy etc.)

Hardware requirements
-----------

- You need at least a Intel Core i7 processor with 16GB of memory for a local deployment to be successful.

Get Phenomenal-KubeNow
-----------

Phenomenal-KubeNow are distributed via [GitHub](http://github.com):
     
    # This repository contains submodules so use the `--recursive` parameter when cloning
    git clone --recursive https://github.com/phnmnl/cloud-deploy-kubenow.git
    
    cd cloud-deploy-kubenow
    
**Note:** You might get an error message: `fatal: clone of 'git@github.com:EMBL-EBI-TSI/phenomenal-cloudflare.git' into submodule path 'phenomenal-cloudflare' failed`. This is because you don't have the access rights to read the private repository containing secret api keys (this is an error you should ignore if you are deploying your local instance of the research environment)

All of the commands in this documentation are meant to be run in the cloud-deploy-kubenow directory.

Deploy
-----------
**Configuration** 

*Cluster*

In the Vagrantfile please configure the following:

- **`cluster_prefix`**: all your cluster resources will be named with this prefix
- **`first_ssh_port`**: first port number on localhost that will be used for host-machine ssh communication

- **`master_cpus`**: number of virtual cpu's for the master ( need to be at least 2)
- **`master_memory`**: memory for master node ( need to be at least 2000MB )

- **`node_count`**: number of Kubernetes worker nodes to be created
- **`node_cpus`**: number of virtual cpu's for the Kubernetes worker nodes ( need to be at least 3)
- **`node_memory`**: memory for Kubernetes worker nodes ( need to be at least 2000MB )

- **`node_count`**: number of edge nodes to be created
- **`node_cpus`**: number of virtual cpu's for the edge nodes ( need to be at least 2)
- **`node_memory`**: memory for edge nodes ( need to be at least 2000MB )

- **`guest_port_80_forward`**: cluster http port (80) is forwarded to this port on the local host


*Galaxy & Jupyter*

In the file deploy_vagrantversion.sh please configure the following:

- **`galaxy_admin_email`**: the local galaxy admin (you?)
- **`galaxy_admin_password`**: min 6 characters admin password
- **`jupyter_password`**: password for your notebook

*/etc/hosts* 

You need to add the following lines to your `/etc/hosts`-file

    127.0.0.1   notebook.<your-prefix>.local
    127.0.0.1   galaxy.<your-prefix>.local
    127.0.0.1   luigi.<your-prefix>.local


**Once you are done with your settings you are ready to deploy the cluster:**

    # first create the virtual machines
    vagrant up
    
    # then install and configure phenomenal software on the machines
    ./deploy_vagrantversion.sh
    
  Or if you want to do it in one go:
  
    vagrant up && ./deploy_vagrantversion.sh

  when deployment is finished then you should be able to reach the services with following url:
    
    Galaxy  = http://galaxy.<your-prefix>.local:8080
    Jupyter = http://notebook.<your-prefix>.local:8080
    Luigi   = http://luigi.<your-prefix>.local:8080

  and to destroy use:

    vagrant destroy --force
