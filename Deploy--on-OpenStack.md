This tutorial provides an overview of the steps involved in setting up a CRE on Openstack using command-line.

**Note:** Please follow [[Starting a PhenoMeNal CRE on a public or private cloud provider|Starting-a-PhenoMeNal-CRE-on-a-public-or-private-cloud-provider]] for the general prerequisites for a deployment on a private of public cloud provider. 

## **Openstack specific prerequisites**

- You have downloaded the OpenStack RC file (credentials) for your tenancy: [How to download your credentials file](https://access.redhat.com/documentation/en-US/Red_Hat_Enterprise_Linux_OpenStack_Platform/4/html/End_User_Guide/cli_openrc.html)

## **Configuration**

All of the commands in this documentation are meant to be run in the cloud-deploy-kubenow directory.

Start by creating your configuration file: ``config.ostack.sh`` There is a template that you can use for your convenience:

    mv config.ostack.sh-template config.ostack.sh

In this configuration file you will need to set:

*Cluster*

- **`TF_VAR_cluster_prefix`**: every resource in your tenancy will be named with this prefix

- **`TF_VAR_os_credentials_file`**: your openstack credentials file: [How to download your credentials file](https://access.redhat.com/documentation/en-US/Red_Hat_Enterprise_Linux_OpenStack_Platform/4/html/End_User_Guide/cli_openrc.html)

- **`TF_VAR_external_network_uuid`**: the uuid of the external network in the OpenStack tenancy - usually this is called `ext-net` or `public`, to find out you either look in your openstack web interface or via terminal command `neutron net-list`. [Here is the link to a detailed detailed guide of how to list networks in the KubeNow documentation](http://kubenow.readthedocs.io/en/stable/getting_started/bootstrap.html#bootstrap-kubernetes)

- **`TF_VAR_floating_ip_pool`**: a floating IP pool name (this is usually the name of the external network, see parameter above)

- **`TF_VAR_dns_nameservers`**: (optional, only needed if you want to use other dns-servers than default 8.8.8.8 and 8.8.4.4)

*Master configuration*
- **`TF_VAR_master_flavor`**: an instance flavor for the master - [Here is the link to the detailed guide of how to list flavors in the KubeNow documentation](http://kubenow.readthedocs.io/en/stable/getting_started/bootstrap.html#bootstrap-kubernetes) of how to list and find available flavors in your OpenStack teenancy.
- **`TF_VAR_master_as_edge`**: master is acting as gateway for accessing services

*Node configuration*
- **`TF_VAR_node_count`**: number of Kubernetes nodes to be created (no floating IP is needed for these nodes)
- **`TF_VAR_node_flavor`**: an instance flavor name for the Kubernetes nodes

*Gluster configuration*
- **`TF_VAR_glusternode_count`**: number of egde nodes to be created (1 - 3 depending on preferred replication factor)
- **`TF_VAR_glusternode_flavor`**: an instance flavor for the glusternodes
- **`TF_VAR_glusternode_extra_disk_size`**: disk size of the fileserver size in GB

*Edge configuration (optional)*
- **`TF_VAR_edge_count`**: number of egde nodes to be created
- **`TF_VAR_edge_flavor`**: an instance flavor for the edge nodes

*Cloudflare (optional)* - See: KubeNow [Cloudflare documentation.](http://kubenow.readthedocs.io/en/latest/getting_started/install-core.html#cloudflare-account-configuration)
- **`TF_VAR_use_cloudflare`**: wether you want to use cloudflare as dns provider
- **`TF_VAR_cloudflare_email`**: the mail that you used to register your Cloudflare account
- **`TF_VAR_cloudflare_token`**: an authentication token that you can generate from the Cloudflare web interface
- **`TF_VAR_cloudflare_domain`**: a zone that you created in your Cloudflare account. This typically matches your domain name (e.g. somedomain.com)

*Galaxy*
- **`TF_VAR_galaxy_admin_email`**: the local galaxy admin (you?)
- **`TF_VAR_galaxy_admin_password`**: min 6 characters admin password

*Jupyter*
- **`TF_VAR_jupyter_password`**: password for your notebook

*Kubernetes dashboard*
- **`TF_VAR_dashboard_username`**: username to access your kubernetes dashboard
- **`TF_VAR_dashboard_password`**: password for your kubernetes dashboard



**Once you are done with your settings you are ready to deploy the cluster:**

    ./phenomenal.sh deploy ostack

  when deployment is finished then you should be able to reach the services at:

    Galaxy         = http://galaxy.<your-prefix>.<yourdomain>
    Jupyter        = http://notebook.<your-prefix>.<yourdomain>
    Luigi          = http://luigi.<your-prefix>.<yourdomain>
    Kube-dashboard = http://dashboard.<your-prefix>.<yourdomain>

  and if you want to ssh into the master node:
    
    # first add your private key to your ssh-agent:
    ssh-add deployments/id-phnmnl-config.ostack/vre.key
    # then
    ssh ubuntu@master.<yourdomain>

  and to destroy use:

    ./phenomenal.sh destroy ostack

# PhenoMeNal help and support
[For feedback and help](http://phenomenal-h2020.eu/home/help/)