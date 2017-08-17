The 2017-08 release of PhenoMeNal, also known as “Bucetin”, was released mid August 16th. It represents a major upgrade to the 2017-02 beta release. It has a richer set of tools, depends on improved deployment software, includes workflows for MS and NMR, and is no longer considered beta. Tools also had too pass more stringent testing to be included, compared to the beta release. The same is true for workflows.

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

The following tools are included in this release, and available in Galaxy

| Section | Category | Tool | Version |
| :-------- | :-------- | :-------- | --------: |
| Generic | Get Data | upload | |
| Generic | Text Manipulation | fixedValueColumn | |
| Generic | Text Manipulation | catWrapper | |
| Generic | Text Manipulation | condense_characters | |
| Generic | Text Manipulation | convert_characters | |
| Generic | Text Manipulation | mergeCols | |
| Generic | Text Manipulation | CreateInterval | |
| Generic | Text Manipulation | cutWrapper | |
| Generic | Text Manipulation | changeCase | |
| Generic | Text Manipulation | pasteWrapper | |
| Generic | Text Manipulation | remove_beginning | |
| Generic | Text Manipulation | randomlines | |
| Generic | Text Manipulation | headWrapper | |
| Generic | Text Manipulation | tailWrapper | |
| Generic | Text Manipulation | trimmer | |
| Generic | Text Manipulation | wc_gnu | |
| Generic | Text Manipulation | secure_hash_message_digest | |
| Generic | Filter and Sort | filtering | |
| Generic | Filter and Sort | sorter | |
| Generic | Filter and Sort | grep | |
| Generic | Join, Subtract and Group | joiner | |
| Generic | Join, Subtract and Group | compare | |
| Generic | Join, Subtract and Group | grouping | |
| Generic | Join, Subtract and Group | zip-collection | |
| Generic | Statistics | gsummary | |
| Generic | Statistics | uniq | |
| Generic | Graph/Display Data | boxplot | |
| PhenoMeNal H2020 Tools | Transfer | metabolights-downloader | |
| PhenoMeNal H2020 Tools | Transfer | metabolights-labs-uploader | |
| PhenoMeNal H2020 Tools | Transfer | mw2isa | |
| PhenoMeNal H2020 Tools | Fluxomics | ramid | |
| PhenoMeNal H2020 Tools | Fluxomics | midcor | |
| PhenoMeNal H2020 Tools | Fluxomics | iso2flux | |
| PhenoMeNal H2020 Tools | Fluxomics | isodyn | |
| PhenoMeNal H2020 Tools | Fluxomics | fluxomics-viz | |
| PhenoMeNal H2020 Tools | NMR | mtbls_nmr_raw_dummy_importer | |
| PhenoMeNal H2020 Tools | NMR | nmrmlconv | |
| PhenoMeNal H2020 Tools | NMR | zip-nmrml-collection | |
| PhenoMeNal H2020 Tools | NMR | rnmr1d | |
| PhenoMeNal H2020 Tools | NMR | rnmr1d-stacked-plot | |
| PhenoMeNal H2020 Tools | NMR | batman | |
| PhenoMeNal H2020 Tools | NMR | metabomatching | |
| PhenoMeNal H2020 Tools | NMR | nmrml2isa | |
| PhenoMeNal H2020 Tools | NMR | mtbls2nmrglue | |
| PhenoMeNal H2020 Tools | NMR | soap_process | |
| PhenoMeNal H2020 Tools | NMR | soap_opls | |
| PhenoMeNal H2020 Tools | STATS | papy | |
| PhenoMeNal H2020 Tools | MS | save_chromatogram | |
| PhenoMeNal H2020 Tools | MS | show_chromatogram | |
| PhenoMeNal H2020 Tools | MS | mzml2isa | |
| PhenoMeNal H2020 Tools | MS | metfrag | |
| PhenoMeNal H2020 Tools | MS | ms-vfetc | |
| PhenoMeNal H2020 Tools | MS | xcms-find-peaks | |
| PhenoMeNal H2020 Tools | MS | xcms-split-peaks | |
| PhenoMeNal H2020 Tools | MS | xcms-collect-peaks | |
| PhenoMeNal H2020 Tools | MS | xcms-group-peaks | |
| PhenoMeNal H2020 Tools | MS | xcms-correct-rt | |
| PhenoMeNal H2020 Tools | MS | xcms-fill-peaks | |
| PhenoMeNal H2020 Tools | MS | camera-annotate-peaks | |
| PhenoMeNal H2020 Tools | MS | camera-group-fwhm | |
| PhenoMeNal H2020 Tools | MS | camera-group-corr | |
| PhenoMeNal H2020 Tools | MS | camera-find-isotopes | |
| PhenoMeNal H2020 Tools | MS | camera-find-adducts | |
| PhenoMeNal H2020 Tools | MS | msnbase-read-msms | |
| PhenoMeNal H2020 Tools | MS | map-msms2camera | |
| PhenoMeNal H2020 Tools | MS | msms2metfrag | |
| PhenoMeNal H2020 Tools | MS | metfrag-cli-batch | |
| PhenoMeNal H2020 Tools | MS | metfrag-vis | |
| PhenoMeNal H2020 Tools | MS | AdditiveSeries | |
| PhenoMeNal H2020 Tools | MS | BaselineFilter | |
| PhenoMeNal H2020 Tools | MS | CompNovo | |
| PhenoMeNal H2020 Tools | MS | CompNovoCID | |
| PhenoMeNal H2020 Tools | MS | ConsensusID | |
| PhenoMeNal H2020 Tools | MS | ConsensusMapNormalizer | |
| PhenoMeNal H2020 Tools | MS | Decharger | |
| PhenoMeNal H2020 Tools | MS | DTAExtractor | |
| PhenoMeNal H2020 Tools | MS | EICExtractor | |
| PhenoMeNal H2020 Tools | MS | ExternalCalibration | |
| PhenoMeNal H2020 Tools | MS | FalseDiscoveryRate | |
| PhenoMeNal H2020 Tools | MS | FeatureFinderCentroided | |
| PhenoMeNal H2020 Tools | MS | FeatureFinderIdentification | |
| PhenoMeNal H2020 Tools | MS | FeatureFinderIsotopeWavelet | |
| PhenoMeNal H2020 Tools | MS | FeatureFinderMetabo | |
| PhenoMeNal H2020 Tools | MS | FeatureFinderMRM | |
| PhenoMeNal H2020 Tools | MS | FeatureFinderMultiplex | |
| PhenoMeNal H2020 Tools | MS | FeatureLinkerLabeled | |
| PhenoMeNal H2020 Tools | MS | FeatureLinkerUnlabeled | |
| PhenoMeNal H2020 Tools | MS | FeatureLinkerUnlabeledQT | |
| PhenoMeNal H2020 Tools | MS | FidoAdapter | |
| PhenoMeNal H2020 Tools | MS | FileConverter | |
| PhenoMeNal H2020 Tools | MS | FileFilter | |
| PhenoMeNal H2020 Tools | MS | FileInfo | |
| PhenoMeNal H2020 Tools | MS | FileMerger | |
| PhenoMeNal H2020 Tools | MS | HighResPrecursorMassCorrector | |
| PhenoMeNal H2020 Tools | MS | IDConflictResolver | |
| PhenoMeNal H2020 Tools | MS | IDFileConverter | |
| PhenoMeNal H2020 Tools | MS | IDFilter | |
| PhenoMeNal H2020 Tools | MS | IDMapper | |
| PhenoMeNal H2020 Tools | MS | IDMerger | |
| PhenoMeNal H2020 Tools | MS | IDPosteriorErrorProbability | |
| PhenoMeNal H2020 Tools | MS | IDRipper | |
| PhenoMeNal H2020 Tools | MS | IDRTCalibration | |
| PhenoMeNal H2020 Tools | MS | InclusionExclusionListCreator | |
| PhenoMeNal H2020 Tools | MS | InspectAdapter | |
| PhenoMeNal H2020 Tools | MS | InternalCalibration | |
| PhenoMeNal H2020 Tools | MS | IsobaricAnalyzer | |
| PhenoMeNal H2020 Tools | MS | ITRAQAnalyzer | |
| PhenoMeNal H2020 Tools | MS | LuciphorAdapter | |
| PhenoMeNal H2020 Tools | MS | MapAlignerIdentification | |
| PhenoMeNal H2020 Tools | MS | MapAlignerPoseClustering | |
| PhenoMeNal H2020 Tools | MS | MapAlignerSpectrum | |
| PhenoMeNal H2020 Tools | MS | MapNormalizer | |
| PhenoMeNal H2020 Tools | MS | MapRTTransformer | |
| PhenoMeNal H2020 Tools | MS | MapStatistics | |
| PhenoMeNal H2020 Tools | MS | MascotAdapter | |
| PhenoMeNal H2020 Tools | MS | MascotAdapterOnline | |
| PhenoMeNal H2020 Tools | MS | MassTraceExtractor | |
| PhenoMeNal H2020 Tools | MS | MRMMapper | |
| PhenoMeNal H2020 Tools | MS | MSGFPlusAdapter | |
| PhenoMeNal H2020 Tools | MS | MyriMatchAdapter | |
| PhenoMeNal H2020 Tools | MS | MzTabExporter | |
| PhenoMeNal H2020 Tools | MS | NoiseFilterGaussian | |
| PhenoMeNal H2020 Tools | MS | NoiseFilterSGolay | |
| PhenoMeNal H2020 Tools | MS | OMSSAAdapter | |
| PhenoMeNal H2020 Tools | MS | OpenSwathAnalyzer | |
| PhenoMeNal H2020 Tools | MS | OpenSwathAssayGenerator | |
| PhenoMeNal H2020 Tools | MS | OpenSwathChromatogramExtractor | |
| PhenoMeNal H2020 Tools | MS | OpenSwathConfidenceScoring | |
| PhenoMeNal H2020 Tools | MS | OpenSwathDecoyGenerator | |
| PhenoMeNal H2020 Tools | MS | OpenSwathFeatureXMLToTSV | |
| PhenoMeNal H2020 Tools | MS | OpenSwathRTNormalizer | |
| PhenoMeNal H2020 Tools | MS | PeakPickerHiRes | |
| PhenoMeNal H2020 Tools | MS | PeakPickerWavelet | |
| PhenoMeNal H2020 Tools | MS | PepNovoAdapter | |
| PhenoMeNal H2020 Tools | MS | PeptideIndexer | |
| PhenoMeNal H2020 Tools | MS | PhosphoScoring | |
| PhenoMeNal H2020 Tools | MS | PrecursorIonSelector | |
| PhenoMeNal H2020 Tools | MS | PrecursorMassCorrector | |
| PhenoMeNal H2020 Tools | MS | ProteinInference | |
| PhenoMeNal H2020 Tools | MS | ProteinQuantifier | |
| PhenoMeNal H2020 Tools | MS | ProteinResolver | |
| PhenoMeNal H2020 Tools | MS | PTModel | |
| PhenoMeNal H2020 Tools | MS | PTPredict | |
| PhenoMeNal H2020 Tools | MS | RTModel | |
| PhenoMeNal H2020 Tools | MS | RTPredict | |
| PhenoMeNal H2020 Tools | MS | SeedListGenerator | |
| PhenoMeNal H2020 Tools | MS | SpecLibSearcher | |
| PhenoMeNal H2020 Tools | MS | SpectraFilterBernNorm | |
| PhenoMeNal H2020 Tools | MS | SpectraFilterMarkerMower | |
| PhenoMeNal H2020 Tools | MS | SpectraFilterNLargest | |
| PhenoMeNal H2020 Tools | MS | SpectraFilterNormalizer | |
| PhenoMeNal H2020 Tools | MS | SpectraFilterParentPeakMower | |
| PhenoMeNal H2020 Tools | MS | SpectraFilterScaler | |
| PhenoMeNal H2020 Tools | MS | SpectraFilterSqrtMower | |
| PhenoMeNal H2020 Tools | MS | SpectraFilterThresholdMower | |
| PhenoMeNal H2020 Tools | MS | SpectraFilterWindowMower | |
| PhenoMeNal H2020 Tools | MS | SpectraMerger | |
| PhenoMeNal H2020 Tools | MS | TextExporter | |
| PhenoMeNal H2020 Tools | MS | TMTAnalyzer | |
| PhenoMeNal H2020 Tools | MS | TOFCalibration | |
| PhenoMeNal H2020 Tools | MS | XTandemAdapter | |
| PhenoMeNal H2020 Tools | MS | cameraToFeatureXML | |
| PhenoMeNal H2020 Tools | MS | consensusXMLToXcms | |
| PhenoMeNal H2020 Tools | MS | featureXMLToCAMERA | |
| PhenoMeNal H2020 Tools | MS | featureXMLToXcms | |
| PhenoMeNal H2020 Tools | W4M | mtbls-dwnld_config | |
| PhenoMeNal H2020 Tools | W4M | univariate_config | |
| PhenoMeNal H2020 Tools | W4M | multivariate_config | |
| PhenoMeNal H2020 Tools | W4M | biosigner_config | |
| PhenoMeNal H2020 Tools | W4M | lcmsmatching_config | |
| PhenoMeNal H2020 Tools | Post-Processing | metaboliteidconverter | |
| PhenoMeNal H2020 Tools | ISA tools | get_study | |
| PhenoMeNal H2020 Tools | ISA tools | get_study_json | |
| PhenoMeNal H2020 Tools | ISA tools | study_factors | |
| PhenoMeNal H2020 Tools | ISA tools | study_factor_values | |
| PhenoMeNal H2020 Tools | ISA tools | data_files | |
| PhenoMeNal H2020 Tools | ISA tools | factors_summary | |
| PhenoMeNal H2020 Tools | ISA tools | mtbls-factors-viz | |
| PhenoMeNal H2020 Tools | ISA tools | isatab_validator | |
| PhenoMeNal H2020 Tools | ISA tools | isajson_validator | |
| PhenoMeNal H2020 Tools | ISA tools | mw2isa | |
| PhenoMeNal H2020 Tools | ISA tools | isatab2json | |
| PhenoMeNal H2020 Tools | ISA tools | json2isatab | |
