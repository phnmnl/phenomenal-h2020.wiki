Deploy on Openstack
-----------

Please follow [[this guide|Starting-a-PhenoMeNal-CRE-on-a-public-or-private-cloud-provider]]
for the General prerequisites for a deployment on a private of public cloud provider. 

**Openstack specific prerequisites** 
  
- You have downloaded the OpenStack RC file (credentials) for your tenancy: https://docs.openstack.org/user-guide/common/cli-set-environment-variables-using-openstack-rc.html#download-and-source-the-openstack-rc-file

- You installed the python-glanceclient client on your local machine (e.g. `sudo pip install python-glanceclient`)

**Configuration** 

Start by creating your configuration file: ``config.ostack.sh`` There is a template that you can use for your convenience:
    
    mv config.ostach.sh-template config.ostack.sh

In this configuration file you will need to set:

*Cluster*

- **`TF_VAR_cluster_prefix`**: every resource in your tenancy will be named with this prefix

- **`TF_VAR_os_credentials_file`**: your openstack credentials file: https://docs.openstack.org/user-guide/common/cli-set-environment-variables-using-openstack-rc.html#download-and-source-the-openstack-rc-file

- **`TF_VAR_floating_ip_pool`**: a floating IP pool name
- **`TF_VAR_external_network_uuid`**: the uuid of the external network in the OpenStack tenancy
- **`TF_VAR_dns_nameservers`**: (optional, only needed if you want to use other dns-servers than default 8.8.8.8 and 8.8.4.4)

- **`TF_VAR_master_flavor`**: an instance flavor for the master
- **`TF_VAR_node_flavor`**: an instance flavor name for the Kubernetes nodes
- **`TF_VAR_edge_flavor`**: an instance flavor for the edge nodes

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

    ./phenomenal.sh deploy ostack

  when deployment is finished then you should be able to reach the services at:
    
    Galaxy  = http://galaxy.<your-prefix>.<yourdomain>
    Jupyter = http://notebook.<your-prefix>.<yourdomain>
    Luigi   = http://luigi.<your-prefix>.<yourdomain>

  and to destroy use:

    ./phenomenal.sh destroy ostack