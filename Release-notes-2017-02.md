Release 2017-02 (beta) is the first public release of the PhenoMeNal services. It is the output of 1.5 years of the work conducted in the H2020 project [PhenoMeNal](http://phenomenal-h2020.eu/) which stands for **Pheno**me and **Me**tabolome a**Nal**ysis. Although properly tested and monitored using our [continuous integration pipeline](http://phenomenal-h2020.eu/jenkins/) it should be used with caution.

# Services
| Service | Container | Tag | Maintainer | Affiliation | Docs |
|------|-----------|-----|------------|-------------|------|
|Galaxy|[container-galaxy-k8s-runtime](https://github.com/phnmnl/container-galaxy-k8s-runtime/tree/release/16.07-pheno)|[v16.07-pheno_cv0.1](http://phenomenal-h2020.eu/jenkins/view/%20A.-%20Container%20tools/job/container-galaxy-k8s-runtime/59/)|P. Moreno, L. Pireddu, P. Roger Mele|EMBL-EBI, CRS4, CEA||
|Jupyter|[container-jupyter](https://github.com/phnmnl/container-jupyter/releases/tag/v387f29b6ca83_cv0.4)|[v387f29b6ca83_cv0.4](http://phenomenal-h2020.eu/jenkins/job/container-jupyter/7/)|P. Moreno, M. Capuccini|EMBL-EBI, Uppsala University||
|Luigi|[container-luigi](https://github.com/phnmnl/container-luigi/releases/tag/v2.6.0_cv0.1)|[v2.6.0_cv0.1](http://phenomenal-h2020.eu/jenkins/job/container-luigi/5/)|Marco Capuccini|Uppsala University||

# Container Tools
| Tool | Container | Tag | Maintainer | Affiliation | Docs |
|------|-----------|-----|------------|-------------|------|
| [batman]() | [container-batman](https://github.com/phnmnl/container-batman/releases/tag/v1.2.1.0.7_cv1.0) | [v1.2.1.0.7_cv1.0](http://phenomenal-h2020.eu/jenkins/job/container-batman/34/) | P. Moreno, J. Gao | EMBL-EBI, Imperial College London | |
| [ms-vfetc](https://github.com/leidenuniv-lacdr-abs/ms-vfetc/tree/v0.4) | [container-ms-vfetc](https://github.com/phnmnl/container-ms-vfetc/commit/cd04be499d7a2de79e0e5f93075d6d2e65902323) | [v0.4_cv1.3](http://phenomenal-h2020.eu/jenkins/view/UL%20team/job/container-ms-vfetc/10/) | Michael van Vliet | Leiden University | [docs](https://github.com/leidenuniv-lacdr-abs/ms-vfetc/blob/v0.4/README.md) |
| [iso2flux]() | [container-iso2flux](https://github.com/phnmnl/container-iso2flux/releases/tag/v0.2_cv1.0) | [v0.2_cv1.0](http://phenomenal-h2020.eu/jenkins/job/container-iso2flux/28/) | Pablo Moreno | EMBL-EBI | |
| [ramid]() | [container-ramid](https://github.com/phnmnl/container-ramid/releases/tag/v1.0_cv0.1) | [v1.0_cv0.1](http://phenomenal-h2020.eu/jenkins/job/container-ramid/7) | Pablo Moreno | EMBL-EBI | |
| [midcor]() | [container-midcor](https://github.com/phnmnl/container-midcor/releases/tag/v1.0_cv0.2) | [v1.0_cv0.2](http://phenomenal-h2020.eu/jenkins/job/container-midcor/32/) | Pablo Moreno | EMBL-EBI | |
| [mtbls-dwnloader]() | [container-scp-aspera](https://github.com/phnmnl/container-scp-aspera/releases/tag/v3.5.4.102989-linux-64_cv0.1) | [v3.5.4.102989-linux-64_cv0.1](http://phenomenal-h2020.eu/jenkins/job/container-scp-aspera/5/) | Pablo Moreno | EMBL-EBI | |
| [nmrml2isa]() | [container-nmrml2isa](https://github.com/phnmnl/container-nmrml2isa/releases/tag/v0.3.0_cv0.1) | [v0.3.0_cv0.1](http://phenomenal-h2020.eu/jenkins/job/container-nmrml2isa/10/) | P. Moreno, T. Lawson | EMBL-EBI, U. of Birmingham | |
| [mzml2isa]() | [container-mzml2isa](https://github.com/phnmnl/container-mzml2isa/releases/tag/v0.4.28_cv0.2) | [v0.4.28_cv0.2](http://phenomenal-h2020.eu/jenkins/view/%20A.-%20Container%20tools/job/container-mzml2isa/23/) | P. Moreno, K. Peters | EMBL-EBI, IPB Halle | |
| [metfrag-cli]() | [container-metfrag-cli](https://github.com/phnmnl/container-metfrag-cli/releases/tag/v2.4.2_cv0.2) | [v2.4.2_cv0.2](http://phenomenal-h2020.eu/jenkins/job/container-metfrag-cli/17/) | Kristian Peters | IPB Halle | |
| [w4m - MetaboLights Downloader]() | [container-mtbls-dwnld](https://github.com/phnmnl/container-mtbls-dwnld/releases/tag/v1.2.0_cv1.1) | [v1.2.0_cv1.1](http://phenomenal-h2020.eu/jenkins/view/%20A.-%20Container%20tools/job/container-mtbls-dwnld/12/) | Pierrick Roger Mele | CEA ||
| [w4m - univariate]() | [container-univariate](https://github.com/phnmnl/container-univariate/releases/tag/v2.2.3_cv1.2) | [v2.2.3_cv1.2](http://phenomenal-h2020.eu/jenkins/job/container-univariate/28/) | Pierrick Roger Mele | CEA ||
| [w4m - multivariate]() | [container-multivariate](https://github.com/phnmnl/container-multivariate/releases/tag/v2.3.10_cv1.1) | [v2.3.10_cv1.1](http://phenomenal-h2020.eu/jenkins/job/container-multivariate/18/) | Pierrick Roger Mele | CEA ||
| [w4m - biosigner]() |[container-biosigner](https://github.com/phnmnl/container-biosigner/releases/tag/v2.2.7_cv1.1)|[v2.2.7_cv1.1](http://phenomenal-h2020.eu/jenkins/job/container-biosigner/12/) | Pierrick Roger Mele | CEA ||
| [w4m - LC/MS matching]() |[container-lcmsmatching](https://github.com/phnmnl/container-lcmsmatching/releases/tag/v3.1.6_cv1.3)|[v3.1.6_cv1.3](http://phenomenal-h2020.eu/jenkins/job/container-lcmsmatching/61/)|Pierrick Roger Mele | CEA ||
| [metabolite ID converter]() | [container-MetaboliteIDConverter](https://github.com/phnmnl/container-MetaboliteIDConverter/releases/tag/v0.5.1_cv1.0) | [v0.5.1_cv1.0](http://phenomenal-h2020.eu/jenkins/job/container-metaboliteidconverter/26/) | Benjamin Merlet | INRA | |
| [NMRMLConv]() | [container-nmrmlconv](https://github.com/phnmnl/container-nmrmlconv/releases/tag/v1.1b_cv0.1) | [v1.1b_cv0.1](http://phenomenal-h2020.eu/jenkins/view/%20A.-%20Container%20tools/job/container-nmrmlconv/31/) | Kristian Peters | IPB | |
| [metfrag-cli]() | [container-metfrag](https://github.com/phnmnl/container-metfrag-cli/releases/tag/v2.4.2_cv0.2) | [v2.4.2_cv0.2](http://phenomenal-h2020.eu/jenkins/view/%20A.-%20Container%20tools/job/container-metfrag-cli/17/) | C. Ruttkies, K. Peters | IPB Halle | |
| [xcms]() | [container-xcms](https://github.com/phnmnl/container-xcms/releases/tag/v1.50.1_cv0.4) | [v1.50.1_cv0.4](http://phenomenal-h2020.eu/jenkins/view/%20A.-%20Container%20tools/job/container-xcms/37/) | K. Peters, P. Moreno | IPB Halle, EMBL-EBI | |
| [MetaboLights ASCP]() | [container-scp-aspera](https://github.com/phnmnl/container-scp-aspera/releases/tag/v3.5.4.102989-linux-64_cv0.1) | [v3.5.4.102989-linux-64_cv0.1](http://phenomenal-h2020.eu/jenkins/view/%20A.-%20Container%20tools/job/container-scp-aspera/5/) | Pablo Moreno | EMBL-EBI | |
| [metabomatching]() | [container-metabomatching](https://github.com/phnmnl/container-metabomatching/releases/tag/release%2F0.3) | [v0.1.0_cv0.3](http://phenomenal-h2020.eu/jenkins/view/%20A.-%20Container%20tools/job/container-metabomatching/29/) | Rico Rueedi | Unil | |

Note: maintainers are for containers, not necessarily tool authors.

# Workflows
| Workflow | PI | Maintainer | Affiliation | Docs |
| :-------- | :-------- | :-------- | :-------- | :-------- |
| Sacurine workflow | [Etienne Thévenot](https://github.com/ethevenot) | Pierrick Roger-Mele | [CEA](http://www.cea.fr/) | [docs](https://github.com/phnmnl/phenomenal-h2020/wiki/Sacurine-statistical-workflow) |
| C13 Stationary Fluxomics | [Prof. Marta Cascante]()| Pedro de Atauri, Pablo Moreno | [Universitat de Barcelona](http://www.ub.edu/web/ub/en/), [EMBL-EBI](http://www.ebi.ac.uk/) |

# Deployment systems
| Name | Version | Use case | Maintainer | Affiliation |
| :--- | :------ | :------- | :--------- | :---------- | 
| KubeNow | | Manual deployment on OpenStack, AWS, GCE | Marco Capuccini, Anders Larsson | Uppsala University |
| EBI Portal | | Automates deployment of KubeNow on cloud providers | Jose Dianes, Amelie Cornelis, Dario Vianello, Gianni Dalla Torre  | EMBL-EBI |
| PhenoMeNal VRE Gateway | | Automated deployment of KubeNow on cloud providers | Sijin He, Pablo Moreno, Kenneth Haug | EMBL-EBI |



# Supported cloud providers
| Provider | Docs |
| :-------- | :-------- |
| [Google Cloud Platform](https://cloud.google.com/) | [portal](https://github.com/phnmnl/phenomenal-h2020/wiki/Starting-PhenoMeNal-CRE-via-PhenoMeNal-Portal)/[direct](https://github.com/phnmnl/phenomenal-h2020/wiki/Starting-a-PhenoMeNal-CRE-on-a-public-or-private-cloud-provider) deployment  |
