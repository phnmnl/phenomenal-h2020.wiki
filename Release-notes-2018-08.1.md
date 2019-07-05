The 2018-08.1 release of PhenoMeNal (still known as “Dalcotidine”), was released start of July 2019.  It's a maintenance release of the [first Dalcotidine release](Release-notes-2018-08) that includes a number of bug fixes plus a couple of improvements:

* it enables the TameNMR tools
* it integrates an improved version of the Galaxy-Kubernetes runner.

Below you'll find is a list of the commits included.  For a full list of features, please refer to [the description of the original Dalcotine release](Release-notes-2018-08).

* Add Tag Metabolomics to the two Galaxy tours (#325)
* Feature/msnbase merge spectra (#323)
* added spectral plot to galaxy xml
* increased resources for metfrag-vis
* adjusted to complex netCDFs (#321)
* midcor modified
* hotfix for cdf2mid
* Upgrade metabolights uploader to v0.1.1_cv0.5.16 (#329)
* Fixes to cdf2mid galaxy wrapper (#330)
* Propagate cdf2mid's exit code from wrapper to Galaxy
* Bump mtbls uploader version to dev_v0.1.2_cv0.5.18 (#331)
* Hyperlink DOIs to preferred resolver (#332)
* Patch for k8s runner: fix for logs added by @ilveroluca (#334)
* Uses changes from galaxyproject/galaxy#6886, plus fix for low memory errors.
* Add tamenmr tools (#335)
* Revert "comment out tamenmr tools (#315)".  TameNMR should work now
* Feature/tamenmr (#336)
* Add maintenance build option (#337)
* Update version displayed on welcome page (#338)
* fix simple container checks