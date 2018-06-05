# **1.  Background**

Bayesian AuTtomated Metabolite ANalyzer (BATMAN) for NMR is a protocol for automated metabolite deconvolution and quantification from complex NMR spectra. BATMAN deconvolves resonances from 1-dimensional NMR spectra and assigns them to specific metabolites from a target list and obtains concentration estimates. It applies a Markov Chain Monte Carlo (MCMC) algorithm to sample from a joint posterior distribution of the model parameters and obtains concentration estimates with reduced error compared with conventional numerical integration and comparable to manual deconvolution by experienced spectroscopists. BATMAN is available for PhenoMeNal galaxy users.

The following publications provide detailed information of several aspects of BATMAN tool:

Hao, J., Astle, W., De Iorio, M., & Ebbels, T. M. (2012). BATMAN—an R package for the automated quantification of metabolites from nuclear magnetic resonance spectra using a Bayesian model. Bioinformatics, 28(15), 2088-2090.

Hao, J., Liebeke, M., Astle, W., De Iorio, M., Bundy, J. G., & Ebbels, T. M. (2014). Bayesian deconvolution and quantification of metabolites in complex 1D NMR spectra using BATMAN. Nature protocols, 9(6), 1416.
# **2. Tutorial** 

The purpose of this tutorial is to show you how to use and run BATMAN for your own analyses.

The workflow has been created for the PhenoMeNal and it is available at our public instance and on deployed PhenoMeNal Cloud Research Environments (CRE).

More detailed, in this tutorial will be demonstrated how to:

- login 
- create a workflow
- import the necessary files for BATMAN modification
- download results
- visualize results

To run this tutorial, download following files:

- NMRdata.txt
- batmanoptions.txt
- multi_data_user.csv
- metabolitesList.csv

The file are available to [this link](https://github.com/phnmnl/phenomenal-h2020/wiki/How-to-register)

## STEPS

### Step 3: Register or login
On the welcome page of Galaxy you will find a menu item "Login". Please make sure you are logged in before proceeding to step two. If you don't have an account yet, you can use the registration form to request access. To get an account on the PhenoMeNal public instance please check [this link](https://github.com/phnmnl/phenomenal-h2020/wiki/How-to-register). If you proceed without an account you will not be able to import the following workflow as well as run it.

!PHOTO 1

### Step 2: Create new workflow
-  On the main bar menu, on the top select the menu item "Workflow". 
-  Create an new workflow by pressing the "plus" symbol. 
-  Add name and annotation to the workflow filling the fields and press "Create"

A "WorkFlow Canvas" is available. 

!PHOTO 2

### Step 3: Select BATMAN tool

*On left side menu, "Tool", press the sub-menu "NMR DATA ANALYSIS TOOLS" and press "NMR".
*Press to "BATMAN" and the BATMAN tool will appear in the "Workflow Canvas"
*On the main of "Workflow Canvas" menu, in the to of the canvas, press the cogwheel symbol
*Press save 
*Press close 

!PHOTO 3

### Step 4: Upload data

- On the main of "Workflow Canvas" menu, press the sub-menu 
- Press "Upload File"
- To the pop-up window "Download for web or upload from disk", select the tab "Regular"
- Press "Choose local file"
- Find the path with 4 demo files
- Select these 4 demo files
- Press "open" 
The 4 file will be appear in rectangular of the pop up window.
- Press "Start" on the bottom of the window

!PHOTO 4

### Step 5: Modify and Run BATMAN workflow
- On the main bar menu, on the top select the menu item "Workflow" 
- Find the workflow that you have created on step 2
- Press on workflow
- Press run

In the middle of the page,  it will be available the workflow steps of the created workflow. 

The 4 white fields must be filled to run the workflow. 
- Press the arrow to each of them and select the right file.
- Press the "pencil button" that is the last modification and fill the number of the CPUs** 
- Press the button "Run workflow" in the top of the menu

** By default is one. Be sure that you are eligible about the maximum number that you can use. 

Please note, depending on the queu, sometimes it takes several minutes before the history is visible. It is worth mentioning that  BATMAN is a Bayesian deconvolution method has high computational need. When the tasks in the history queu will be all colored in green means that the analysis will have been finished and successfully completed.

### Step 5: Export results

- On right side menu, "History", click on tags of green tabs. 
- Press download icon 
- To the pop up window, give a name to the file
- Press save

Important! before we can run the workflow we have to provide it with the correct input parameters. If all went well you should see something that looks like the screenshot below. Galaxy will automatically try to map the available data from the history on the right to the required input parameters by the workflow tools. Before we click on "Run workflow" shown in the top right corner of the page we have to correct the input parameters where needed. Carefully check if the selected files are correct, and if not, correct them as shown here.

 
Step 6: Interpretation of the results   


