This page will guide you to set up a PhenoNeNal CRE on a local server (bare metal).


Prerequisites
-----------

There are some tools that you need installed on your local machine, in order to provision Phenomenal-KubeNow:
- [Git](https:git-scm.com/) to clone/download the install scripts from github repo
- [Vagrant](http://terraform.io/) (1.9.1 or higher) to fire-up the virtual machines on the host computer
- [VirtualBox](http://terraform.io) (5.0 or higher) virtual machines provider
- [Ansible](http://ansible.com/) (2.2.0.0 or higher) to provision the VMs (e.g. install and configure networking, reverse proxy etc.)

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

Start by creating your configuration file: ``config.aws.sh`` There is a template that you can use for your convenience: ``mv config.aws.sh-template config.aws.sh`` In this configuration file you will need to set:

*Cluster*
- **`TF_VAR_cluster_prefix`**: every resource in your tenancy will be named with this prefix

- **`TF_VAR_aws_access_key_id`**: your access key id
- **`TF_VAR_aws_secret_access_key`**: your secret access key id
- **`TF_VAR_aws_region`**: the region where your cluster will be bootstrapped (e.g. ``eu-west-1``)
- **`TF_VAR_availability_zone`**: an availability zone for your cluster (e.g. ``eu-west-1a``)

- **`TF_VAR_master_instance_type`**: an instance flavor for the master
- **`TF_VAR_node_instance_type`**: an instance flavor name for the Kubernetes nodes
- **`TF_VAR_edge_instance_type`**: an instance flavor for the edge nodes

- **`TF_VAR_node_count`**: number of Kubernetes nodes to be created (no floating IP is needed for these nodes)
- **`TF_VAR_edge_count`**: number of egde nodes to be created

*Cloudflare* - See: KubeNow [Cloudflare documentation.](http://kubenow.readthedocs.io/en/latest/getting_started/install-core.html#cloudflare-account-configuration)
- **`TF_VAR_cf_mail`**: the mail that you used to register your Cloudflare account
- **`TF_VAR_cf_token`**: an authentication token that you can generate from the Cloudflare web interface
- **`TF_VAR_cf_zone`**: a zone that you created in your Cloudflare account. This typically matches your domain name (e.g. somedomain.com)
- **`TF_VAR_cf_subdomain`**: (optional): you can set a subdomain name for this cluster, if you don't want to use the whole domain for this purpose

*Galaxy*
- **`TF_VAR_galaxy_admin_email`**: the local galaxy admin (you?)
- **`TF_VAR_galaxy_admin_password`**: min 6 characters admin password

*Jupyter*
- **`TF_VAR_jupyter_password`**: password for your notebook




**Once you are done with your settings you are ready to deploy the cluster:**

    ./phenomenal.sh deploy aws

  when deployment is finished then you should be able to reach the services with following url:
    
    Galaxy  = http://galaxy.<your-prefix>.<yourdomain>
    Jupyter = http://notebook.<your-prefix>.<yourdomain>
    Luigi   = http://luigi.<your-prefix>.<yourdomain>

  and to destroy use:

    ./phenomenal.sh destroy aws


