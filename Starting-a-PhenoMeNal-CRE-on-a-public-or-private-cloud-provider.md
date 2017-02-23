This page will guide you to set up a PhenoNeNal CRE on Amazon, Google Cloud or in a public or private OpenStack environment.

Prerequisites
=============

Install provisioning tools
--------------------------

There are 3 tools that you need to install on your local machine, in order to provision Kubernetes with KubeNow:
- `Git <https://git-scm.com//>`_ to clone/download the install scripts from github repo
- `Terraform <http://terraform.io/>`_ (0.7.8 or higher) to fire-up the virtual infrastructure on the host cloud
- `Ansible <http://ansible.com/>`_ (2.2.0.0 or higher) to provision the VMs (e.g. install and configure networking, reverse proxy etc.)

Special Prerequisites depending on cloud provider
--------------------------

Amazon
 - Nothing
Google
 - pip (apache cloud)
Openstack
 - glance

Edit settings...
=============================