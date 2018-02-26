The 2018-02 release of PhenoMeNal, also known as “Cerebellin”, was released end of February 2018. It represents a major upgrade to the 2017-08 production release. It has a richer set of tools, depends on improved deployment software, includes improved workflows for MS and NMR, and strengthens massively the resilience deployments under high load. As in the previous release, tools and workflows are all tested.

TODO: Update below

The main user facing components of the release are:
* [PhenoMenal Galaxy workflow environment](#PhenoMeNal-Galaxy-workflow-environment) container version [v17.05-pheno_cv1.2.99](http://phenomenal-h2020.eu/jenkins/job/container-galaxy-k8s-runtime/99/) with [>150 tools (based on >50 containers on fixed versions)](https://github.com/phnmnl/container-galaxy-k8s-runtime/blob/v17.05-pheno-bucetin/README.md).
* Luigi workflow environment container version [v2.6.0_cv0.1.6](http://phenomenal-h2020.eu/jenkins/job/container-luigi/6/).
* Jupyter Notebooks container version [v387f29b6ca83_cv0.4.9](http://phenomenal-h2020.eu/jenkins/job/container-jupyter/9/).

The main deployment components of the release are:
* [PhenoMeNal Gateway Portal](#PhenoMeNal-Gateway-Portal) container version [v1.0.0_cv0.3.35](http://phenomenal-h2020.eu/jenkins/job/container-phenomenal-portal/35/)
* [Deployment logic cloud-deploy-kubenow](#cloud-deploy-kubenow) (KubeNow wrap-up for the EBI Portal) version [0.2](https://github.com/phnmnl/cloud-deploy-kubenow/tree/development/bucetin)
* [KubeNow](#KubeNow) version [0.2.1](https://github.com/kubenow/KubeNow/tree/master)
* [Galaxy Helm Chart](#Galaxy-Helm-Chart) version [0.3.1](https://github.com/pcm32/galaxy-helm-charts/tree/develop/galaxy)

# PhenoMeNal Galaxy workflow environment

The Bucetine release of the PhenoMeNal Galaxy container includes:
* \>150 Galaxy tools, based on more than \>50 containers, including
  * 7 NMR Tools
  * 26 MS Tools (plus 97 MS tools from OpenMS)
  * 14 Data transfer/ISA processing tools.
  * 6 Statistics tools.
* 4 Workflows pre-assembled as example
  * Fluxomics 13C-labeled MS Workflow
  * 1D NMR Workflow
  * LC-MS/MS XCMS-Metfrag Workflow
  * Multi-omics univariate/multivariate analysis Workflow (W4M)

More details available on the PhenoMeNal Galaxy container [README file](https://github.com/phnmnl/container-galaxy-k8s-runtime/blob/v17.05-pheno-bucetin/README.md)

# PhenoMeNal Gateway Portal

The [PhenoMeNal Gateway Portal](http://portal.phenomenal-h2020.eu/) Bucetine release includes:
* Development of User Audit Metadata Storage 
* Containerisation of PhenoMeNal Portal Components
  * The App Library
  * The Wiki
  * The PhenoMeNal Portal Frontend
  * User Audit Metadata Storage
  * User Audit Database
* Fully deployable on Kubernetes through Portal [helm charts](https://github.com/phnmnl/helm-charts)
* OpenStack API Integration into PhenoMeNal Portal (this will be enabled in short time)

# Cloud deploy KubeNow
Cloud deployment backend of PhenoMeNal Gateway Portal and standalone Command Line Client for rapid and customized deployment of PhenoMeNal CRE

* Supports Amazon Web Services, Google Cloud Platform and OpenStack
* Simple usage via Dockerzed command line client
* Extended logging capabilities

# KubeNow

* A Kubernetes cluster up and running in less than 10 minutes (provisioned with kubeadm)
* Supports deployment on Amazon Web Services, Google Cloud Platform and OpenStack
* Simple usage via Dockerzed command line client
* Weave networking
* Traefik HTTP reverse proxy and load balancer
* Cloudflare dynamic DNS integration
* GlusterFS distributed file system

# Galaxy Helm Chart

A Helm chart for deploying Galaxy on Kubernetes clusters and local minikube installations (mostly for development):
* Support for production and development environments
* Support for Postgresql or SQLite deployment
* Injection of user setup and other environment variables