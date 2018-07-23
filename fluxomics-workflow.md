    <div id="wiki-body" class="wiki-body gollum-markdown-content instapaper_body">
        <div class="markdown-body">
          <p>By <a href="https://www.ebi.ac.uk/about/people/pablo-moreno" rel="nofollow"><strong>Pablo Moreno</strong></a> and <a href="https://www.universiteitleiden.nl/en/staffmembers/michael-van-vliet#tab-1" rel="nofollow"><strong>Michael van Vliet</strong></a> (last updated: 2017-09-18)</p>
<p><a name="user-content-contents"></a></p>
<h2>
<a id="user-content-contents" class="anchor" href="#contents" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Contents</h2>
<ol>
<li><a href="#1">Background</a></li>
<li>
<a href="#2">Tutorial</a>
<ol>
<li><a href="#step_1">Step 1: Register and login</a></li>
<li><a href="#step_2">Step 2: Load the example data</a></li>
<li><a href="#step_3">Step 3: Load the workflow</a></li>
<li><a href="#step_4">Step 4: Adjust the workflow tool input parameters and run it</a></li>
<li><a href="#step_5">Step 5: Access the visualisations</a></li>
<li><a href="#step_6">Step 6: Interpretation of the results</a></li>
</ol>
</li>
<li><a href="#3">Feedback and help</a></li>
<li><a href="#4">Acknowledgements</a></li>
</ol>
<p><a name="user-content-1"></a></p>
<h2>
<a id="user-content-1-background" class="anchor" href="#1-background" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>1. Background</h2>
<p>The science behind 13C traced MS fluxomics data analysis is explained in this <a href="https://youtu.be/14I6-xF7AIM" rel="nofollow">video</a>. The following publications provide detailed information of several aspects of the workflow:</p>
<ul>
<li>Selivanov, V.A.; Benito, A.; Miranda, A.; Aguilar, E.; Polat, I.H.; 
Centelles, J.J.; Jayaraman, A.; Lee, P.W.; Marin, S.; Cascante, M. 
(2017). <a href="https://www.ncbi.nlm.nih.gov/pmc/articles/PMC5291980/" rel="nofollow">MIDcor, an R-program for deciphering mass interferences in mass spectra of metabolites enriched in stable isotopes.</a> BMC Bioinformatics 18(1), 88</li>
<li>Foguet, C.; Marin, S.; Selivanov, V.A.; Fanchon, E.; Lee, W.N.; Guinovart, J.J.; de Atauri, P.; Cascante, M. (2016). <a href="https://www.ncbi.nlm.nih.gov/pubmed/27124774" rel="nofollow">HepatoDyn: A Dynamic Model of Hepatocyte Metabolism That Integrates 13C Isotopomer Data.</a> PLoS Computational Biology 12(4), e1004899.</li>
<li>Guzman, S., S. Marin, A. Miranda, V. A. Selivanov, J. J. Centelles, 
R. Harmancey, F. Smih, A. Turkieh, Y. Durocher, A. Zorzano, P. Rouet 
&amp; M. Cascante (2014). <a href="https://www.ncbi.nlm.nih.gov/pubmed/25217974" rel="nofollow">C-13 metabolic flux analysis shows that resistin impairs the metabolic response to insulin in L6E9 myotubes.</a> BMC systems biology, 8.</li>
<li>M. Cascante &amp; S. Marin (2008). <a href="https://www.ncbi.nlm.nih.gov/pubmed/18793124" rel="nofollow">Metabolomics and fluxomics approaches.</a> Essays In Biochemistry, 45 67-82;</li>
</ul>
<p><a name="user-content-2"></a></p>
<h2>
<a id="user-content-2-tutorial" class="anchor" href="#2-tutorial" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>2. Tutorial</h2>
<p>The purpose of this tutorial is to <strong>show you how to load and run a shared workflow</strong> and to better understand how to use the fluxomics workflow for your <strong>own analyses</strong>.</p>
<p>The <strong>workflow</strong> is available at our <a href="http://public.phenomenal-h2020.eu/" rel="nofollow"><strong>PhenoMeNal public instance</strong></a> and on deployed PhenoMeNal Cloud Research Environments (CRE).</p>
<p>The tutorial (which you can follow either with the <strong>videos</strong> or with the accompanying <strong>text</strong>) shows you how to:</p>
<ul>
<li>
<strong>import the workflow</strong> into your own account,</li>
<li>
<strong>set the required input parameters/data</strong>,</li>
<li>access the <strong>visualisations</strong>
</li>
<li>and <strong>run it</strong> with either the example data or your own.</li>
</ul>
<p>Note: if you are new to Galaxy we strongly advise you to first read the <a href="https://galaxyproject.org/tutorials/g101/" rel="nofollow"><strong>"Galaxy 101 - What is Galaxy?"</strong></a> tutorial which will help you get a better understanding about the basic concepts when running workflows in Galaxy.</p>
<p><a name="user-content-step_1"></a></p>
<h4>
<a id="user-content-step-1-register-and-login" class="anchor" href="#step-1-register-and-login" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Step 1: Register and login</h4>
<p>On the welcome page of Galaxy you will find a <strong>menu item "Login or register"</strong>.
 Please make sure you are logged in before proceeding to step two. If 
you don't have an account yet, you can use the registration form to 
request access. To get an account on the <strong>PhenoMeNal public instance</strong> please check <a href="https://github.com/phnmnl/phenomenal-h2020/wiki/fluxomics-workflow/How-to-register">this tutorial</a>.  If you proceed without an account you will not be able to import the workflow and run it.</p>
<p><img src="fluxomics%20workflow%20%C2%B7%20phnmnl_phenomenal-h2020%20Wiki_files/galaxy_login_menu.html" alt="Galaxy login menu"></p>
<p><a name="user-content-step_2"></a></p>
<h3>
<a id="user-content-step-2-load-the-example-data" class="anchor" href="#step-2-load-the-example-data" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Step 2: Load the example data</h3>
<p>Before we can run a workflow we need input data. For the Fluxomics workflow we need the following <a href="https://drive.google.com/open?id=0B7S2ZMhdzWwbcmp3YUI0eEliM0E" rel="nofollow">collection of files</a> as input:</p>
<ol>
<li>ramid - exchange file: <strong>ramidin_wd.csv</strong>, contains the
 values of isototopolog abundances, signal intensities, additional 
descriptors, and names of corresponding netCDF files, written by a mass 
spectrometer.</li>
<li>ramid - data files (.zip): <strong>wd.zip</strong>, zip file containing the CDF files with raw data used by ramid to evaluate mas spectra of the metabolites of interest.</li>
<li>iso2flux - tracing model: <strong>tracing_model.csv</strong>, with 
the propagation rules accounting for the transitions in carbon 
positions, between substrates and products, including also the 
correspondence between model metabolites and the measured isotopologues</li>
<li>iso2flux - SBML file: <strong>sbml_model.sbml</strong>, a sbml 
description of the model with all metabolites involved and the reaction 
steps included with their corresponding stoichiometry</li>
<li>iso2flux - contraints settings: <strong>constraints.csv</strong>, a file accounting for reaction fluxes, with fixed upper and lower bounds.</li>
<li>escher-fluxomics - visualisation layout settings: <strong>map_w_layout.json</strong>, a file with the visualization layout settings for scheme generation"</li>
</ol>
<p><a href="https://drive.google.com/open?id=0B7S2ZMhdzWwbcmp3YUI0eEliM0E" rel="nofollow">Download this archive</a> and extract it on your local PC or laptop.</p>
<p>Next is to make the data available in Galaxy. This can be done in serveral ways, for this tutorial we will be using the <strong>build-in file uploader</strong>
 of Galaxy. The file uploader is available in the menu on the left as 
the first option under "Get Data". Click on the "Upload File" link to 
open the pop-up. Either use the "Choose local file" option at the bottom
 of the pop-up, or drag and drop the files listed above from the archive
 (.zip) to upload the data. When done correctly, you should see the 
files listed as shown below.</p>
<p><img src="fluxomics%20workflow%20%C2%B7%20phnmnl_phenomenal-h2020%20Wiki_files/upload_data.html" alt="Upload data"></p>
<p>Before we click on start to start the upload we need to change the "Type" of the data file "<strong>wd.zip</strong>"
 to zip. This will prevent Galaxy from extracting the files from the 
archive after uploading. After changing the type to "zip" we can click 
on start to initiate the upload.</p>
<p>When all files have been uploaded they will show up marked in green, 
and the status will be 100%. We can now use the "close" link in the 
bottom right to go back to the Galaxy main page. Here we will see a 
history in the right pane of the screen with all the uploaded files.</p>
<p><a name="user-content-step_3"></a></p>
<h3>
<a id="user-content-step-3-load-the-workflow" class="anchor" href="#step-3-load-the-workflow" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Step 3: Load the workflow</h3>
<p>Next is to load the "shared" workflow to your account (not required 
when logged in with the Galaxy administrator account). This option can 
be found in the "Shared Data" menu at this top of the screen. Click on 
the "Workflows" button to proceed to the selection step.</p>
<p><img src="fluxomics%20workflow%20%C2%B7%20phnmnl_phenomenal-h2020%20Wiki_files/import_shared_workflow_menu.html" alt="Import shared workflow"></p>
<p>On this page you can find workflows that are shared by others. For this tutorial we should select the workflow listed as: "<strong>Fluxomics stationary 13C-MS iso2flux with visualization</strong>", and click on the import option as shown below.</p>
<p><img src="fluxomics%20workflow%20%C2%B7%20phnmnl_phenomenal-h2020%20Wiki_files/import_shared_workflow.html" alt="Import shared workflow"></p>
<p>When done correctly you should get a confirmation giving you the option to "start using this workflow".</p>
<p><img src="fluxomics%20workflow%20%C2%B7%20phnmnl_phenomenal-h2020%20Wiki_files/import_shared_workflow_confirm.html" alt="Import shared workflow"></p>
<p>Click on the link to start using the workflow. It has now been 
imported to your own collection of workflows and is ready to be used.</p>
<p><a name="user-content-step_4"></a></p>
<h3>
<a id="user-content-step-4-adjust-the-workflow-tool-input-parameters-and-run-it" class="anchor" href="#step-4-adjust-the-workflow-tool-input-parameters-and-run-it" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Step 4: Adjust the workflow tool input parameters and run it</h3>
<p>Now that both the data and the workflow are available in Galaxy under
 your own account we can start processing data. Go to the "Workflow" 
menu as shown below.</p>
<p><img src="fluxomics%20workflow%20%C2%B7%20phnmnl_phenomenal-h2020%20Wiki_files/load_workflow.html" alt="Load workflow"></p>
<p>Here you will find all workflows available to you, including the 
workflow imported in step 3. When you click on a workflow from the list 
you are presented with a list of option like: edit, run, share, delete, 
etc. For this tutorial we will be selecting "run" of the imported 
fluxomics workflow.</p>
<p><img src="fluxomics%20workflow%20%C2%B7%20phnmnl_phenomenal-h2020%20Wiki_files/select_workflow.html" alt="Select workflow"></p>
<p><strong>Important!</strong> before we can run the workflow we have to
 provide it with the correct input parameters. If all went well you 
should see something that looks like the screenshot below. Galaxy will 
automatically try to map the available data from the history on the 
right to the required input parameters by the workflow tools. Before we 
click on "Run workflow" shown in the top right corner of the page we 
have to correct the input parameters where needed. Carefully check if 
the selected files are correct, and if not, correct them as shown here.</p>
<p><img src="fluxomics%20workflow%20%C2%B7%20phnmnl_phenomenal-h2020%20Wiki_files/set_input.html" alt="Set input"></p>
<p>The first option you see is to "send the results to a new history". 
Galaxy is able to keep one or more histories accessible, where a history
 is an overview of the individual tools that ran and their 
results/status. By default it is set to "no".</p>
<p><strong>Run workflow</strong> if all input settings are correct we 
can run the workflow by clicking the blue button in the top right 
corner. This will confirm that you have invoked the workflow. If you 
selected to send the results to a new history you will have to switch to
 the new history before seeing the results. Switching histories can be 
done using the 2-pane icon in the top right of the screen.</p>
<p><img src="fluxomics%20workflow%20%C2%B7%20phnmnl_phenomenal-h2020%20Wiki_files/switch_history.html" alt="Switch history"></p>
<p>Please note, depending on the queu, sometimes it takes several 
minutes before the history is visible. Eventually, when done, your 
history should look like this:</p>
<p><img src="fluxomics%20workflow%20%C2%B7%20phnmnl_phenomenal-h2020%20Wiki_files/done_running.html" alt="Done"></p>
<p>Congratulations, you ran the fluxomics workflow.</p>
<p><a name="user-content-step_5"></a></p>
<h3>
<a id="user-content-step-5-access-the-visualisations" class="anchor" href="#step-5-access-the-visualisations" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Step 5: Access the visualisations</h3>
<p>You finished the exection of the workflow, now it is time to look at 
the results. All the intermediate data, of the individual tools should 
now be available in the history. To view the data you can use the 
"eye"-icon. Depending on the data type (pdf, image, text, html) it will 
show you the results in the main window of Galaxy to review the output. 
Other options include downloading, re-running, tagging and annotation of
 datasets, etc.</p>
<p><img src="fluxomics%20workflow%20%C2%B7%20phnmnl_phenomenal-h2020%20Wiki_files/show_visual.html" alt="Visual"></p>
<p>Click the "eye"-icon of the last tool that ran, the "Interactive 
pathways visualization", to see the html page showing the pathway with 
links and details about the reactions.</p>
<p><img src="fluxomics%20workflow%20%C2%B7%20phnmnl_phenomenal-h2020%20Wiki_files/visual.html" alt="Visual"></p>
<p><a name="user-content-step_6"></a></p>
<h3>
<a id="user-content-step-6-interpretation-of-the-results" class="anchor" href="#step-6-interpretation-of-the-results" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Step 6: Interpretation of the results</h3>
<p>In the example data, we have measured by mass spectrometry the 
propagation of 13C from glucose (labelled in the carbon position 1 and 
2) to glycogen, ribose (RNA-ribose) and lactate. Isotopologue (mass 
isotopomer) abundances for the three products are measured; where the 
number of 13C, but not the position, are recorded (ramidin_wd.csv from 
wd.zip). Lactate secretion flux value was set to 1 (constraints.csv). 
The resulting flux map, indicates that most of the secreted lactate 
coming from the consumed glucose, is consistent with the expected for a 
high glycolytic cell cultured in hypoxia. Because we have arbitrarily 
fixed the value of lactate production to one, this means that we refer 
the rest of the values to the secretion of lactate.</p>
<p>There are other outputs containing information regarding confidence 
intervals (confidence intervals for all fluxes), which gives a measure 
of the significance of the fitted fluxes, and also outputs containing 
isotopologue abundances predicted using the best fit fluxes (best fit 
label), which are compared with those measured experimentally, together 
with Chi-squares that are provided to statistically asses the quality of
 the fitting.</p>
<p><img src="fluxomics%20workflow%20%C2%B7%20phnmnl_phenomenal-h2020%20Wiki_files/flux_overview.html" alt="Visual"></p>
<h2>
<a id="user-content-older-versions" class="anchor" href="#older-versions" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Older version(s)</h2>
<h3>
<a id="user-content-beta" class="anchor" href="#beta" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Beta</h3>
<p>Note, if you are trying an older version of VRE previous to August 2017 (Beta release Betaine), use <a href="https://drive.google.com/open?id=0B7S2ZMhdzWwbSVJGMVAtUlE4Qzg" rel="nofollow">this data</a> and this video tutorial <a href="https://youtu.be/SaXjdFDfIJU" rel="nofollow">"Fluxomics workflow demo"</a> instead.</p>
<p><a name="user-content-3"></a></p>
<h2>
<a id="user-content-3-feedback-and-help" class="anchor" href="#3-feedback-and-help" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>3. Feedback and help</h2>
<p>Feel free to <strong>report any feedback</strong> to us by <a href="mailto:phenomenal-help@ebi.ac.uk"><strong>email</strong></a> or via the <a href="http://phenomenal-h2020.eu/home/help/" rel="nofollow"><strong>Online Feedback Form</strong></a>.</p>
<p>Other tutorials are available on our website (see the PhenoMeNal <a href="https://github.com/phnmnl/phenomenal-h2020/wiki"><strong>wiki</strong></a>).</p>
<p><a href="#contents">Back to "Contents"</a></p>
<p><a name="user-content-4"></a></p>
<h2>
<a id="user-content-4-acknowledgements" class="anchor" href="#4-acknowledgements" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>4. Acknowledgements</h2>
<p>All tools have been developed by the group of Marta Cascante, from the University of Barcelona.</p>
<p>All of these tools have been containerized by <a href="https://www.ebi.ac.uk/about/people/pablo-moreno" rel="nofollow"><strong>Pablo Moreno</strong></a>.</p>
<p><a href="#contents">Back to "Contents"</a></p>
</div>
      