# Guide to PhenoMeNal on OpenStack 

# WORK IN PROGRESS

### Prerequisites

You will need these softwares in order to create a PhenoMeNal installation on your OpenStack cloud.
* Git
* Packer
* Terraform

## Create the image
To be able to run OpenStack commands from your local computer, you need to set some environment variables on your computer. You do this by running the _source_ command on an environment file containing the credentials of your specific OpenStack service and project. Most often your OpenStack service provides this from its dashboard.

### Download OpenStack RC File

Login to your project dashboard and go to the project page. Go to the _Compute tab_ and then _Access & Security_. Within the _API Access_ tab, click _Download OpenStack RC File_. When downloaded, move the file to your home folder. 

### Source OpenStack RC File

When using the _source_ command on the downloaded file, the specific environment variables of your project and OpenStack service are integrated into the current computers shell. This means the client is now able to use commands to communicate with the OpenStack service and send instructions to the specific project. 

Firstly, make sure your working folder is the same as where the downloaded _OpenStack RC File_ is placed (e.g. your _home_ folder). Type 

`source PROJECT-openrc.sh`

Replacing “PROJECT-openrc” with your downloaded file. Using this command will prompt you for an OpenStack password. This password is the same as the login-password for the user who downloaded the file from the dashboard. 

### Cloning PhenoMeNal Mantl repository

In order for your OpenStack instance to run PhenoMeNal, you will need to create, install and configure your virtual machines. The install and configure scripts can be found on the PhenoMeNal GitHub repository in the Mantl folder. If you have the Git command line tools installed you can simply copy the repository with a simple command. Firstly, navigate to your home folder and then type the following:

`git clone https://github.com/phnmnl/mantl.git`

This command downloads the necessary files for setting up your PhenoMeNal installation.

### Building a PhenoMeNal Image

Navigate into the mantl folder that has been created in your home directory. We will now make use of Packer and its ability to create virtual images from configuration files. 

packer build packer/openstack-phnmnl.json

Packer then starts a machine from the CentOS 7 image from your OpenStack provider and on top of it installs all the required software. This then creates a new immutable image with all of the software installed, from which new machines then can boot without having to go through all of the installation processes. 


## Preparing and launching instances

First you need to make use of an ssh-key. If you already have one configured you can skip this step. This is how you generate an ssh-key:

`mkdir ~/.ssh`

`chmod 700 ~/.ssh`

`ssh-keygen -t rsa`


### Creating and modifying terraform configuration file

In the next step we will use Terraform to start instances of the previously created PhenoMeNal image. But Terraform needs more information in order to tailor the infrastructure. This is supplied through configuration files ending with `.tf`. Variables and settings need to be changed within these `.tf` files, luckily there are templates so you don’t have to create them from scratch. 

Within the terraform folder there are several different templates. Copy the `openstack-module.sample.tf` to the mantl directory and name it whatever you want, preferably something related to your cloud provider.

`cp terraform/openstack-modules.sample.tf name.tf`

Open the file in your favorite text editor. 
A lot of the information written within `name.tf` needs to be changed. 

* Change the `name` variable to whatever you want the instance to show up as on OpenStack.

* Find the line that says `variable public_key` and change the path to one that points to the .ssh folder. For MacOS this would be /Users/username/.ssh/id_rsa.pub. For Linux it should simply be /home/username/.ssh/ida_rsa.pub.

* Change the `control`, `worker` and `edge` counts to whatever suits your needs. For testing purposes you can set control to 1, worker to 2 and edge to 1 in order to not consume too much resources. 

* Change the `external_network_uuid` variable, which can be found on the dashboard.

* Change the `floating_ip_pool` variable, which is specific to your OpenStack installation.

* Change `image_name` to the name of the recently created image on OpenStack, this can be found on the dashboard.

* The `control_flavor_name`, `worker_flavor_name` and `edge_flavor_name` variables should be changed depending on your specific needs. These determine what resource configurations the virtual machines will have.

You will also need a DNS-server to organize your virtual machines. CloudFlare can be used for this, however it will also need some configuration. You will need to configure your CloudFlare login email and token, this can be added to the RC to automatically configure when the `source` command is used. You will also have to add some variables to the terraform configuration file, so the virtual machines have access to a DNS. You can find all of the information needed on the CloudFlare website.

### Launching the virtual machines

Now everything is configured. It can be a good idea to run `source PROJECT-openrc.sh` again to make sure every necessary variable is configured. Then move into the mantl folder and type the following command

`terraform get`

This is used to download and update the required modules. It will show errors if something is wrong, they are usually self-explanatory, like typos or wrong symbols. Then use

`terraform apply `

to start the instances on OpenStack. Now, you should be able to find the created machines on the Instance tab on the dashboard. It might take some time to get them started, but terraform will show a `Apply Complete`-message when everything is done (hopefully without issues). Then, while in the mantl folder, run 

`./securitysetup`

It will prompt you to create a security password, and then create a security.yml file. You will now need to open the phnmnl-packaging.yml file within the same folder and change the `traefik_marathon_domain` variable to the same name you gave your project on openstack (the name variable in the .tf-file). Then type

`ansible-playbook phnmnl-packaging.yml -e @security.yml -e ‘ansible_ssh_user=centos’`

This makes use of the security.yml-file created with the last command and uses ansible to upgrade all of your running instances with the software they need. This will take a while, but because we already have created a base image it is much faster than installing every machine from scratch.

You now have the PhenoMeNal e-infrastructure running on OpenStack.
