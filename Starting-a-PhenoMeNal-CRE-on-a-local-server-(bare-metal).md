Please follow [[this guide|Starting-a-PhenoMeNal-CRE-on-a-public-or-private-cloud-provider]]
for the General prerequisites for a deployment on a private of public cloud provider. 

**Server specific prerequisites**

- You have a Linux server (tested on Ubuntu 16.04 and Centos 7) with [KVM](https://www.linux-kvm.org/page/Main_Page) and [libvirt](https://libvirt.org/) installed.

**Configuration**

All of the commands in this documentation are meant to be run in the cloud-deploy-kubenow directory.

Start by creating your configuration file: ``config.kvm.sh`` There is a template that you can use for your convenience:

    mv config.kvm.sh-template config.kvm.sh

In this configuration file you will need to set:

*Cluster*

- **`TF_VAR_cluster_prefix`**: every resource in your tenancy will be named with this prefix
- **`TF_VAR_kubenow_dir`**: directory on the local host where KubeNow settings and images will be stored 
- **`TF_VAR_kubenow_image`**: name of current KubeNow image (usually not to be changed)

*Master configuration*
- **`TF_VAR_master_as_edge`**:
- **`TF_VAR_master_vcpu`**:
- **`TF_VAR_master_memory`**:

# Storage configuration
export TF_VAR_phenomenal_pvc_size="95Gi"
#export TF_VAR_volume_pool="default"

# If this option is set a extra volume is created and attached to vm
export TF_VAR_master_extra_disk_size="100" # GiB

# If this option is set a directory of host is mounted via virtio
# vmhost-to-vm write-through
#export TF_VAR_hostpath_vol_size="100Gi"
#export TF_VAR_hostpath_vol_path="/mnt/data"

#export TF_VAR_nfs_vol_size="100Gi"
#export TF_VAR_nfs_server="192.x.x.x"
#export TF_VAR_nfs_path="/shared/data"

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


**Once you are done with your settings you are ready to deploy the cluster:**

    ./phenomenal.sh deploy kvm

  when deployment is finished then you should be able to reach the services at:

    Galaxy         = http://galaxy.<your-prefix>.<yourdomain>
    Jupyter        = http://notebook.<your-prefix>.<yourdomain>
    Luigi          = http://luigi.<your-prefix>.<yourdomain>
    Kube-dashboard = http://dashboard.<your-prefix>.<yourdomain>

  and if you want to ssh into the master node:
    
    # first add your private key to your ssh-agent:
    ssh-add deployments/id-phnmnl-config.kvm/vre.key
    # then
    ssh ubuntu@master.<yourdomain>

  and to destroy use:

    ./phenomenal.sh destroy kvm