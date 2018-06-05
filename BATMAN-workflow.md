# **1.  Background**

Bayesian AuTtomated Metabolite ANalyzer (BATMAN) for NMR is a protocol for automated metabolite deconvolution and quantification from complex NMR spectra. BATMAN deconvolves resonances from 1-dimensional NMR spectra and assigns them to specific metabolites from a target list and obtains concentration estimates. It applies a Markov Chain Monte Carlo (MCMC) algorithm to sample from a joint posterior distribution of the model parameters and obtains concentration estimates with reduced error compared with conventional numerical integration and comparable to manual deconvolution by experienced spectroscopists. BATMAN is available for PhenoMeNal galaxy users.

The following publications provide detailed information of several aspects of BATMAN tool:

Hao, J., Astle, W., De Iorio, M., & Ebbels, T. M. (2012). BATMAN—an R package for the automated quantification of metabolites from nuclear magnetic resonance spectra using a Bayesian model. Bioinformatics, 28(15), 2088-2090.

Hao, J., Liebeke, M., Astle, W., De Iorio, M., Bundy, J. G., & Ebbels, T. M. (2014). Bayesian deconvolution and quantification of metabolites in complex 1D NMR spectra using BATMAN. Nature protocols, 9(6), 1416.
# **2. Tutorial** 

The purpose of this tutorial is to show you how to use and run BATMAN for your own analyses.

The workflow has been created for the PhenoMeNal and it is available at our public instance and on deployed PhenoMeNal Cloud Research Environments (CRE).

More detailed in this tutorial will be demonstrated how to:

login 
create a workflow
import the necessary files for BATMAN modification,
download results
visualize results

To run this tutorial, download following files:

* NMRdata.txt
* batmanoptions.txt
* multi_data_user.csv
* metabolitesList.csv


Step 1: Register or login
On the welcome page of Galaxy you will find a menu item "Login or register". Please make sure you are logged in before proceeding to step two. If you don't have an account yet, you can use the registration form to request access. To get an account on the PhenoMeNal public instance please check this tutorial. If you proceed without an account you will not be able to import the workflow and run it.

!PHOTO 1

Step 2: Create new workflow
* On the main bar menu, on the top select the menu item "Workflow". 
* Create an new workflow by pressing the "plus" symbol. 
* Add name and annotation to the workflow filling the fields and press "Create"

A "WorkFlow Canvas" is available. 

!PHOTO 2

Step 3: Select BATMAN tool

*From the left side menu, "Tool", find the sub-menu "NMR DATA ANALYSIS TOOLS" and press "NMR".
*Press to "BATMAN" and the BATMAN tool will appear in the "Workflow Canvas"
*On the main of "Workflow Canvas" menu, in the to of the canvas, press the cogwheel symbol
*Press save 

!PHOTO 3

Step 4: Modify and run BATMAN tool

*On the main of "Workflow Canvas" menu, in the to of the canvas, press run
*In the 


 
 
Step 2: Load the example data/ 
The BATMAN tool need 4 files. The data for this tutorial are available to the following link:


