This page will guide you to set up a PhenoNeNal CRE on Amazon, Google Cloud or in a public or private OpenStack environment.

Prerequisites
=============

There are some tools that you need installed on your local machine, in order to provision Kubernetes with KubeNow:
- `Git <https://git-scm.com//>`_ to clone/download the install scripts from github repo
- `Terraform <http://terraform.io/>`_ (0.7.8 or higher) to fire-up the virtual infrastructure on the host cloud
- `Ansible <http://ansible.com/>`_ (2.2.0.0 or higher) to provision the VMs (e.g. install and configure networking, reverse proxy etc.)

Deploy on Amazon Web Services
=============
**Configuration** 

Start by creating your configuration file: ``config.aws.sh`` There is a template that you can use for your convenience: ``mv config.aws.sh-template config.aws.sh``. In this configuration file you will need to set:

*Cluster*

- **TF_VAR_cluster_prefix**: every resource in your tenancy will be named with this prefix

- **TF_VAR_os_credentials_file**: your openstack credentials file: https://docs.openstack.org/user-guide/common/cli-set-environment-variables-using-openstack-rc.html#download-and-source-the-openstack-rc-file

- **TF_VAR_floating_ip_pool**: a floating IP pool name
- **TF_VAR_external_network_uuid**: the uuid of the external network in the OpenStack tenancy
- **TF_VAR_dns_nameservers**: (optional, only needed if you want to use other dns-servers than default 8.8.8.8 and 8.8.4.4)

- **TF_VAR_master_flavor**: an instance flavor for the master
- **TF_VAR_node_flavor**: an instance flavor name for the Kubernetes nodes
- **TF_VAR_edge_flavor**: an instance flavor for the edge nodes

- **TF_VAR_node_count**: number of Kubernetes nodes to be created (no floating IP is needed for these nodes)
- **TF_VAR_edge_count**: number of egde nodes to be created

*Galaxy*
- **TF_VAR_galaxy_admin_email**:
- **TF_VAR_galaxy_admin_password**:

*Jupyter*
- **TF_VAR_jupyter_password**:

**Deploy the cluster**

    ./phenomenal.sh deploy aws

**Destroy the cluster**

    ./phenomenal.sh destroy aws


Deploy on Google Cloud
=============
**Google cou specific prerequisites** 
 - You installed apache-libcloud (python package)

**Configuration** 

Start by creating your configuration file: ``config.gcp.sh`` There is a template that you can use for your convenience: ``mv config.gcp.sh-template config.gcp.sh``. In this configuration file you will need to set:

**Cluster**

- **TF_VAR_cluster_prefix**: every resource in your tenancy will be named with this prefix

- **TF_VAR_os_credentials_file**: your openstack credentials file: https://docs.openstack.org/user-guide/common/cli-set-environment-variables-using-openstack-rc.html#download-and-source-the-openstack-rc-file

- **TF_VAR_floating_ip_pool**: a floating IP pool name
- **TF_VAR_external_network_uuid**: the uuid of the external network in the OpenStack tenancy
- **TF_VAR_dns_nameservers**: (optional, only needed if you want to use other dns-servers than default 8.8.8.8 and 8.8.4.4)

- **TF_VAR_master_flavor**: an instance flavor for the master
- **TF_VAR_node_flavor**: an instance flavor name for the Kubernetes nodes
- **TF_VAR_edge_flavor**: an instance flavor for the edge nodes

- **TF_VAR_node_count**: number of Kubernetes nodes to be created (no floating IP is needed for these nodes)
- **TF_VAR_edge_count**: number of egde nodes to be created

**Galaxy**
- **TF_VAR_galaxy_admin_email**:
- **TF_VAR_galaxy_admin_password**:

**Jupyter**
- **TF_VAR_jupyter_password**:


Deploy on Openstack
=============
**Openstack specific prerequisites** 
  
- You have downloaded the OpenStack RC file (credentials) for your tenancy: https://docs.openstack.org/user-guide/common/cli-set-environment-variables-using-openstack-rc.html#download-and-source-the-openstack-rc-file

- You installed the glance command-line client on your local machine: http://docs.openstack.org/user-guide/common/cli-install-openstack-command-line-clients.html

**Configuration** 

Start by creating your configuration file: ``config.ostack.sh`` There is a template that you can use for your convenience: ``mv config.ostach.sh-template config.ostack.sh``. In this configuration file you will need to set:

**Cluster**

- **TF_VAR_cluster_prefix**: every resource in your tenancy will be named with this prefix

- **TF_VAR_os_credentials_file**: your openstack credentials file: https://docs.openstack.org/user-guide/common/cli-set-environment-variables-using-openstack-rc.html#download-and-source-the-openstack-rc-file

- **TF_VAR_floating_ip_pool**: a floating IP pool name
- **TF_VAR_external_network_uuid**: the uuid of the external network in the OpenStack tenancy
- **TF_VAR_dns_nameservers**: (optional, only needed if you want to use other dns-servers than default 8.8.8.8 and 8.8.4.4)

- **TF_VAR_master_flavor**: an instance flavor for the master
- **TF_VAR_node_flavor**: an instance flavor name for the Kubernetes nodes
- **TF_VAR_edge_flavor**: an instance flavor for the edge nodes

- **TF_VAR_node_count**: number of Kubernetes nodes to be created (no floating IP is needed for these nodes)
- **TF_VAR_edge_count**: number of egde nodes to be created

**Galaxy**
- **TF_VAR_galaxy_admin_email**:
- **TF_VAR_galaxy_admin_password**:

**Jupyter**
- **TF_VAR_jupyter_password**:




