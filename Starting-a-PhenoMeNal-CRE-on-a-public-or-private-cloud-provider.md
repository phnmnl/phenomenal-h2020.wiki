This page will guide you to set up a PhenoNeNal CRE on Amazon, Google Cloud or in a public or private OpenStack environment.

Prerequisites
=============

There are some tools that you need installed on your local machine, in order to provision Kubernetes with KubeNow:
- `Git <https://git-scm.com//>`_ to clone/download the install scripts from github repo
- `Terraform <http://terraform.io/>`_ (0.7.8 or higher) to fire-up the virtual infrastructure on the host cloud
- `Ansible <http://ansible.com/>`_ (2.2.0.0 or higher) to provision the VMs (e.g. install and configure networking, reverse proxy etc.)

Special Prerequisites depending on cloud provider
--------------------------

Amazon
 - nothing
 
Google
 - apache-libcloud (python package)
 
Openstack
--------------------------
**Openstack speciffic prerequisites** 
  
- You have downloaded the OpenStack RC file (credentials) for your tenancy: https://docs.openstack.org/user-guide/common/cli-set-environment-variables-using-openstack-rc.html#download-and-source-the-openstack-rc-file

- You installed the glance command-line client on your local machine: http://docs.openstack.org/user-guide/common/cli-install-openstack-command-line-clients.html

**Configuration** 

Start by creating a ``config.ostack.sh`` file. There is a template that you can use for your convenience: ``mv config.ostack.sh-template config.ostack.sh``. In this configuration file you will need to set:

*Cluster*

- **cluster_prefix**: every resource in your tenancy will be named with this prefix

- **os_credentials_file**: your openstack credentials file: https://docs.openstack.org/user-guide/common/cli-set-environment-variables-using-openstack-rc.html#download-and-source-the-openstack-rc-file

- **floating_ip_pool**: a floating IP pool name
- **external_network_uuid**: the uuid of the external network in the OpenStack tenancy
- **dns_nameservers**: (optional, only needed if you want to use other dns-servers than default 8.8.8.8 and 8.8.4.4)

- **master_flavor**: an instance flavor for the master
- **node_flavor**: an instance flavor name for the Kubernetes nodes
- **edge_flavor**: an instance flavor for the edge nodes

- **node_count**: number of Kubernetes nodes to be created (no floating IP is needed for these nodes)
- **edge_count**: number of egde nodes to be created

*Galaxy*
- **galaxy_admin_email**:
- **galaxy_admin_password**:

*Jupyter*
- **TF_VAR_jupyter_password**:




