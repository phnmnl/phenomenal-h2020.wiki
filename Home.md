# PhenoMeNal H2020 wiki
PhenoMeNal provides Cloud Research Environments (CRE) for interoperable and scalable metabolomics analysis. This wiki holds information pertaining to its usage and development.

## Overview of the PhenoMeNal e-infrastructure
The PhenoMeNal infrastructure will be available for deployment in public and private clouds, as well as local hardware. The main access for users will be through our Cloud Research Environment (CRE).

- [PhenoMeNal and the e-infrastructure landscape](Phenomenal-eInfrastructure-Landscape)
- [Introduction to PhenoMeNal architecture and components](Overview-of-PhenoMeNal-Architecture-and-Components)
- [Vocabulary and definitions in PhenoMeNal](Vocabulary-and-definitions-in-PhenoMeNal)

### Creating PhenoMeNal Cloud Research Environments

The main way to create a PhenoMeNal Cloud Research Environment (CRE) is through the [PhenoMeNal Portal](https://portal.phenomenal-h2020.eu/), where you are able to install the CRE on a cloud (tenancy) of your own. Currently we support the installation of the CRE on Amazon Web Services (AWS) and Google Cloud Engine (GCE). We expect to have support for institutional OpenStack private cloud installations (that might be available already at your university/institution, ask your IT department).

Creating PhenoMeNal Cloud Research Environments follows a specific scheme: When the deployment is invoked from the [cloud portal](https://portal.phenomenal-h2020.eu/home), the configuration details are queried through the [portal web application](https://github.com/phnmnl/phenomenal-h2020/wiki/PhenoMeNal-Portal-Infrastructure). When invoked from the command line, the requested number of machines, their flavours and other details that can be site-specific, are configured through files such as [config.ostack.sh](https://github.com/phnmnl/cloud-deploy-kubenow/blob/master/config.ostack.sh-template). While the interfaces and options found at the public cloud providers like Google, Amazon and Microsoft are the same for all customers, OpenStack installations (local and commercial ones alike) can differ between the installations. These differences can range from the installed OpenStack version and available OpenStack modules, but also in the available networks and virtual machine flavours. These settings can be fully configured and  the documentation [Starting-up-a-PhenoMeNal-VRE-on-OpenStack](https://github.com/phnmnl/phenomenal-h2020/wiki/Starting-up-a-PhenoMeNal-VRE-on-OpenStack) is showing where to find this information in different OpenStack clusters.

The PhenoMeNal infrastructure deployment is handled by [KubeNow](https://github.com/phnmnl/cloud-deploy-kubenow/) and is applicable for installations on local workstations, on local clusters and public or private cloud environments.

For software provisioning, i.e. the deployment and configuration of software inside the virtual machine infrastructure, the administration automation engine Ansible is used. The software management tasks are defined in so-called playbooks. In PhenoMeNal, they are split into 1) the [generic playbooks](https://github.com/kubenow/KubeNow/tree/master/playbooks) for setting up the operating system and Kubernetes cluster, and 2) [specific playbooks](https://github.com/phnmnl/cloud-deploy-kubenow/tree/master/playbooks) defining the running PhenoMeNal services in the kubernetes cluster. The latter are rather simple, since here the Helm package manager is used for the actual definition. Helm is a package manager for Kubernetes application deployments with a large user base in the IT industry. It allows administrators and users to manage parameterized deployments, upgrade them and keep track of the history of the deployment (which versions were deployed, with which variables, rollback after an update if needed, etc).

We have written Helm charts for the [application deployment of Galaxy](https://github.com/galaxyproject/galaxy-kubernetes), which have been contributed to the Galaxy community. The documentation for developers who want to extend the functionality are in the README.md and values.yaml files. Other helm charts are for [Jupyter and the Portal](https://github.com/phnmnl/helm-charts/). We also use Helm for the [continuous delivery of testing](https://github.com/phnmnl/phenomenal-h2020/wiki/Testing-Guide-Proposal-3) inside Kubernetes clusters for tools with larger data.

- [Overview Cloud Research Environment](Overview-Cloud-Research-Environment)
- [Starting a PhenoMeNal CRE via PhenoMeNal Portal](Deployment-Cloud-Research-Environment)
- [Starting a PhenoMeNal CRE on a public or private cloud provider](Starting-a-PhenoMeNal-CRE-on-a-public-or-private-cloud-provider)
- [Starting a PhenoMeNal CRE on a local server (bare-metal)](Starting-a-PhenoMeNal-CRE-on-a-local-server-(bare-metal))
- [Starting up a PhenoMeNal CRE on OpenStack](Starting-up-a-PhenoMeNal-VRE-on-OpenStack)

## Workflow Tutorials
While Cloud Research Environments are usually deployed once by technically experienced users, end-users such as clinicians or biochemists most often make use of workflow management systems such as Galaxy. We have dedicated much resources to build computational workflows and provide ample documentation and tutorials for the workflows in order for the end-users to directly start applying them. More tutorials and workflows will follow in the future.

- [Fluxomics](fluxomics-workflow)
- [MS MetFrag XCMS](MS-MetFrag-XCMS-Workflow)
- [NMR1d](NMR1d-Workflow)
- [Univariate and Multivariate Statistics](Sacurine-statistical-workflow)
<!--
- [MTBLS-233 Workflow Tutorial](mtbls233-workflow)
-->

## Resources for Developers
This section contains technical documentation for developers in the project and for those interested in learning more about the PhenoMeNal architecture, frameworks, and evaluations.

If you aim to contribute to this wiki, please read the [wiki contribution guidelines](Wiki-contribution-guidelines) before making changes.

### Release information
- [Schedule](Release-information)
- [Galaxy release procedure](Galaxy-Release-Procedure)

### Guidelines for tool developers
- [How to make your software tool available through PhenoMeNal](How-to-make-your-software-tool-available-through-PhenoMeNal), including:
  - [Dockerfile creation](Dockerfile-Guide)
  - [Addition of container to Jenkins](Jenkins-Guide)
  - [Container release procedure](Tool-container-release-process)
- [Guideline for Container GitHub Respository README.md Creation](The-Guideline-for-Container-GitHub-Respository-README.md-Creation)
- [Using Docker](Using-Docker)

### Guidelines for workflow developers
- [Installation for Local PhenoMeNal Workflow using Galaxy on MiniKube](QuickStart-Installation-for-Local-PhenoMeNal-Workflow)
- [Uninstallation of Local PhenoMeNal Workflow using Galaxy on MiniKube](Uninstallation-of-Local-PhenoMeNal-Workflow)

### Guidelines for testing
- [Continuous Integration of software tools in PhenoMeNal](Continuous-Integration-in-PhenoMeNal)
- [Testing container with real datasets inside Kubernetes](Testing-Guide-Proposal-3)
- [Notes on container streamlining, testing & statistics](Notes-on-container-streamlining-testing-and-statistics) (Merge-Google-doc-here)
- [Using Galaxy with Kubernetes to run containerized tools](galaxy-with-k8s)

### Guidelines for portal developers
- [PhenoMeNal Portal Infrastructure](PhenoMeNal-Portal-Infrastructure)

### Technical tutorials
- [de.NBI Summer school cloud computing 2017](de.NBI-summer-school-2017-on-cloud-computing)
