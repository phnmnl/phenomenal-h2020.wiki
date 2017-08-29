The PhenoMeNal Cloud Research Environment (CRE) is a completely contained working environment launched on e.g. cloud resources or in-house servers that enables users (e.g. researchers) to carry out scalable and integrated metabolomics data analysis.

The PhenoMeNal CRE consists of the following main components:  
* Software tools which are standardised and wrapped as software containers
* Standardised and interoperable data formats
* Interfaces such as the Galaxy workflow engine and Jupyter Notebooks that can be used to consume and link tools in an analysis.

## Introduction and architecture

The PhenoMeNal Cloud Research Environment (CRE) is designed as a microservice architecture, with services being implemented as VMIs and software containers (we use Docker in PhenoMeNal for containers). Most tools are available as containers, and they can be easily deployed without manual installation and dependency management, and containers can, in an elastic IT-environment, scale out to run analysis in parallel on multiple compute nodes. All technical details are transparent for the researcher. For the container orchestrator layer we use Kubernetes. For an overview of the architecture, see Figure X.

The stack-based diagram below explains the PhenoMeNal architecture and chosen implementations:

![PhenoMeNal Architecture](images/architecture/PhenoMeNal_architecture.png)

Figure: The PhenoMeNal architecture (right) with selected implementations, depicted as a stack diagram and aligned to general microservice-based architectures (left).

On the lowest level is the actual **hardware**; computer or a virtual _cloud_ running on a cluster miles away. The user makes use of provisioning software to prepare and equip the virtual cluster with necessary software-layers. This often starts with a system kernel, which controls the very basics of the computer system. The kernel is the intermediary between the hardware (possibly virtual) and OS. It deals with resource management, load-balancing, runtime scheduling and more. Every single node runs its own kernel and OS, with a cluster OS layered on top as an abstraction-layer, making it appear as if all the nodes are part of one big computer. Combining the fundamental functions provided by the kernel with a Cluster OS of choice results in a virtual cluster with combined resources and the ability to split workloads between nodes as if they were all part of the same physical machine. The operating system then takes over and handles most of the communication.

With the operating system in place the desired services can be installed. In order to be able to mount and run containers containing microservices, a container engine is needed. The main function of it is supporting the launching, scaling, management and termination of its auxiliary containers. It is through the **container engines** API that all container orchestration software operates.

**Containers** are pieces or parts of a program running within a closed virtual environment containing only the files needed for it to function. This makes a container entirely independent of the surrounding software environment, which is advantageous because it can be moved to and run on any operating system having the required container engine. In this use-case where microservices are wrapped up in software containers this means they are easy to add, remove and rearrange for the desired workflow.

The microservices run within these containers are all independent functions, usually from existing software packages. Containerizing these functions comes with several benefits, where their quick launch is one of the most important. This results in fast and simple scalability as required, since additional virtual nodes can be added to the virtual cluster, provisioned with all the software needed and then supplied with the necessary container. In a fraction of the time it would take to build, configure and install additional physical machines, a virtual cluster can accommodate for heavier workloads.

### The PhenoMeNal stack
PhenoMeNal is built to run on private machine as well as with any Infrastructure-as-a-Service-provider. [Kubernetes](https://kubernetes.io) gathers the cluster of nodes to a single workspace and functions as its kernel and OS, and [Docker](https://www.docker.com/) has been chosen as the container-environment of choice. The desired analysis functions are downloaded as small independent Docker containers and mounted through Kubernetes’ orchestration tools.

## Deployment
PhenoMeNal has developed and uses [KubeNow](https://github.com/phnmnl/kubenow) allowing to rapidly deploy, scale, and tear down your Kubernetes clusters on public and private cloud systems (e.g., AWS, GCE and OpenStack) as well as local clusters ([Vagrant](https://www.vagrantup.com/)). KubeNow is a thin layer on top of existing established software ([Terraform](https://www.terraform.io/), [Packer](https://www.packer.io/), [Ansible](https://www.ansible.com/) and [kubeadm](https://kubernetes.io/docs/admin/kubeadm/)), see Figure below. By deploying a KubeNow cluster the user will get:

* A Kubernetes cluster up and running in less than 10 minutes (provisioned with kubeadm);
* [Weave networking](https://www.weave.works/);
* [Traefik](https://traefik.io/) HTTP reverse proxy and load balancer;
* [Cloudflare](https://www.cloudflare.com) dynamic DNS integration;
* [GlusterFS](https://www.gluster.org/) distributed file system.


![PhenoMeNal components](images/architecture/kubenow-comps.png)
**Figure:** KubeNow delivers kubernetes clusters with dynamic DNS integration, networks, load balancing, and a distributed file system. KubeNow wraps around existing industry-standard tools and is used to deploy PhenoMeNal CREs.


## Workflow orchestration

Apart from lifting a complete virtual infrastructure and setting up a kubernetes cluster, users of the PhenoMeNal CRE need interfaces and tools to work with the containerized software applications developed in WP9. PhenoMeNal uses the workflow environment [Galaxy](https://galaxyproject.org) to support scheduling jobs as Docker containers on a Kubernetes cluster (a contribution that was merged upstream to the galaxy project). Galaxy is integrated into the main deployment process of the PhenoMeNal CRE, which means that users deploying a private PhenoMeNal immediately get a working instance of Galaxy that is secured for their own private usage only. The [Luigi](https://github.com/spotify/luigi) workflow engine (developed by Spotify Inc) has also extended to support scheduling jobs on Kubernetes clusters consisting of containers, and is also available on the PhenoMeNal CRE. Also this contribution was pushed upstream to Spotify. For examples of workflows, see the corresponding section in the PhenoMeNal Wiki main page.

## Provisioning of services
PhenoMeNal provisions services as containers in an scalable infrastructure and makes them easily available through workflow environments. Containers are written by individual tool developers with source published in code repositories (e.g. [GitHub](https://github.com)). The [PhenoMeNal Continuous Integration System](http://phenomenal-h2020.eu/jenkins/) pulls the source code, builds the containers, tests the containers, and if tests passes pushes them to container repositories such as Docker Hub and PhenoMeNal private container repository (see Figure below). From the CRE, these containers are made available for download and use from within the workflow engine (such as Galaxy) and can be scheduled inside the Kubernetes cluster.

![PhenoMeNal components](images/architecture/ph-container-devel.png)
**Figure:** Overview of the continuous development and operation in PhenoMeNal.
