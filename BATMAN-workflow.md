# **1.  Background**

Bayesian AuTtomated Metabolite ANalyzer (BATMAN) for NMR is a protocol for automated metabolite deconvolution and quantification from complex NMR spectra. BATMAN deconvolves resonances from 1-dimensional NMR spectra and assigns them to specific metabolites from a target list and obtains concentration estimates. It applies a Markov Chain Monte Carlo (MCMC) algorithm to sample from a joint posterior distribution of the model parameters and obtains concentration estimates with reduced error compared with conventional numerical integration and comparable to manual deconvolution by experienced spectroscopists. BATMAN is available for PhenoMeNal galaxy users.

The following publications provide detailed information of several aspects of BATMAN tool:

Hao, J., Astle, W., De Iorio, M., & Ebbels, T. M. (2012). BATMAN—an R package for the automated quantification of metabolites from nuclear magnetic resonance spectra using a Bayesian model. Bioinformatics, 28(15), 2088-2090.

Hao, J., Liebeke, M., Astle, W., De Iorio, M., Bundy, J. G., & Ebbels, T. M. (2014). Bayesian deconvolution and quantification of metabolites in complex 1D NMR spectra using BATMAN. Nature protocols, 9(6), 1416.
# **2. Tutorial** 

The purpose of this tutorial is to show you how to use and run BATMAN for your own analyses.

The workflow has been created for the PhenoMeNal and it is available at our public instance and on deployed PhenoMeNal Cloud Research Environments (CRE).

More detailed in this tutorial will be demonstrated how to:

- login 
- create a workflow
- import the necessary files for BATMAN modification,
- download results
- visualize results

To run this tutorial, download following files:

- NMRdata.txt
- batmanoptions.txt
- multi_data_user.csv
- metabolitesList.csv

The file are available to the following link:
* LINK  -----------

## STEPS
Step 1: Register or login
On the welcome page of Galaxy you will find a menu item "Login or register". Please make sure you are logged in before proceeding to step two. If you don't have an account yet, you can use the registration form to request access. To get an account on the PhenoMeNal public instance please check this tutorial. If you proceed without an account you will not be able to import the workflow and run it.

!PHOTO 1

### Step 2: Create new workflow
* On the main bar menu, on the top select the menu item "Workflow". 
* Create an new workflow by pressing the "plus" symbol. 
* Add name and annotation to the workflow filling the fields and press "Create"

A "WorkFlow Canvas" is available. 

!PHOTO 2

### Step 3: Select BATMAN tool

*From the left side menu, "Tool", press the sub-menu "NMR DATA ANALYSIS TOOLS" and press "NMR".
*Press to "BATMAN" and the BATMAN tool will appear in the "Workflow Canvas"
*On the main of "Workflow Canvas" menu, in the to of the canvas, press the cogwheel symbol
*Press save 
*Press close 

!PHOTO 3

### Step 4: Upload data

*On the main of "Workflow Canvas" menu, press the sub-menu 
*Press "Upload File"
*To the pop-up window "Download for web or upload from disk", select the tab "Regular"
*Press "Choose local file"
*Find the path with 4 demo files
*Select these 4 demo files
*Press "open" 
The 4 file will be appear in rectangular of the pop up window.
*Press "Start" on the bottom of the window

!PHOTO 4

### Step 5: Modify and Run BATMAN workflow
* On the main bar menu, on the top select the menu item "Workflow" 
* Find the workflow that you have created on step 2
* Press on workflow
* Press run

In the middle of the page,  it will be available the workflow steps of the created workflow. 

The 4 white fields must be filled to run the workflow. 
* Press the arrow to each of them and select the right file.
* Press the "pencil button" that is the last modification and fill the number of the CPUs** 
* Press the button "Run workflow" in the top of the menu

** By default is one. Be sure that you are eligible about the maximum number that you can use. 

  
   
The BATMAN menu is available
A "WorkFlow Canvas" is available. 

Modify and run BATMAN tool



 in the to of the canvas, press run
*From the left side menu, "Tool", press the tool "Ge" upload the provided for this tutorial files   
 
Step 2: Load the example data/ 
The BATMAN tool need 4 files. The data for this tutorial are available to the following link:

ramid - exchange file: ramidin_wd.csv, contains the values of isototopolog abundances, signal intensities, additional descriptors, and names of corresponding netCDF files, written by a mass spectrometer.
ramid - data files (.zip): wd.zip, zip file containing the CDF files with raw data used by ramid to evaluate mas spectra of the metabolites of interest.
iso2flux - tracing model: tracing_model.csv, with the propagation rules accounting for the transitions in carbon positions, between substrates and products, including also the correspondence between model metabolites and the measured isotopologues
iso2flux - SBML file: sbml_model.sbml, a sbml description of the model with all metabolites involved and the reaction steps included with their corresponding stoichiometry
iso2flux - contraints settings: constraints.csv, a file accounting for reaction fluxes, with fixed upper and lower bounds.
escher-fluxomics - visualisation layout settings: map_w_layout.json, a file with the visualization layout settings for scheme generation"
Download this archive and extract it on your local PC or laptop.

Next is to make the data available in Galaxy. This can be done in serveral ways, for this tutorial we will be using the build-in file uploader of Galaxy. The file uploader is available in the menu on the left as the first option under "Get Data". Click on the "Upload File" link to open the pop-up. Either use the "Choose local file" option at the bottom of the pop-up, or drag and drop the files listed above from the archive (.zip) to upload the data. When done correctly, you should see the files listed as shown below.


