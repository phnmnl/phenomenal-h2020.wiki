# Statistical analysis of metabolomics data

**Statistics** are a critical step in metabolomics data analysis, e.g. to:
1. **explore** the dataset (visualize the data, detect outlier samples or variables, identify cluster of samples)
2. identify which variables have intensities **signficantly distinct** between levels of qualitative factor (or are signficantly correlated with a quantitative response)
3. build **predictive models** of these responses
4. **select variables** which significantly contribute to the performance of these models

Three **modules** have been developed in Galaxy to perform such statistics:
- **univariate** for step 2
- **multivariate** ([**Wold, 2001**](https://doi.org/10.1016/S0169-7439(01)00155-1); [**Trygg and Wold, 2002**](https://doi.org/10.1002/cem.695); [**Thevenot et al, 2015**](https://doi.org/10.1021/acs.jproteome.5b00354)) for steps 1 (Principal Component Analysis) and 3 (Partial Least-Squares)
- **biosigner** ([**Rinaudo et al, 2016**](https://doi.org/10.3389/fmolb.2016.00026)) for step 4 (significant signatures for either Partial Least Square Discriminant Analysis, Random Forest, or Support Vector Machine classifiers between two groups).
They are available on the [**Workflow4Metabolomics**](http://workflow4metabolomics.org/) e-infrastructure ([**Guitton et al, 2017**](https://doi.org/10.1016/j.biocel.2017.07.002)), and also on the [**PhenoMeNal instance**](http://public.phenomenal-h2020.eu/) as described in this tutorial. 

These analyses take a input a sample by variable **table of intensities** (e.g. an MS peak table, or an NMR table of bucket intensities) in addition to, for steps 2-3, the values of the **response** (e.g. treatment, body mass index, etc.). They return metrics about samples (e.g. scores) or variables (e.g. **p-values**, loadings, **Variable Importance in Projection**).

# The "Univariate and Multivariate Statistics" history

This history, which is publicly available on the [**PhenoMeNal instance**](http://public.phenomenal-h2020.eu/), is an example of a statistical workflow applied to metabolomics data. The objective is to characterize the **physiological variations** of the **urine metabolome** with age, body mass index (BMI), and **gender** in a **human cohort** ([**Thevenot et al, 2015**](https://doi.org/10.1021/acs.jproteome.5b00354)).

The **dataset** ([**MTBLS404**](http://www.ebi.ac.uk/metabolights/MTBLS404)) consists in:
1. a peak table of 183 samples and 110 metabolites
2. the age, BMI, and gender of the 183 volunteers

The **format** of the dataset consists in 3 tables: the **dataMatrix**, the **sampleMetadata**, and the **variableMetadata** tabulated files (.tsv files which you can open with spreadsheet software such as [Excel](https://products.office.com/en-us/excel) or [OpenOffice](https://www.openoffice.org/)). More details about these formats can be found on slides 4-9 from [**this presentation**](http://workflow4metabolomics.org/sites/workflow4metabolomics.org/files/w4e2017-Data_processing.pdf).

The **workflow** ([**W4M00001**](https://doi.org/10.15454/1.4811121736910142E12)) consists in:
1. [**Principal Component Analysis (PCA)**](https://en.wikipedia.org/wiki/Principal_component_analysis) of the dataset
2. [**Student's t-test**](https://en.wikipedia.org/wiki/Student%27s_t-test) of intensity differences between gender, with correction for multiple testing (False Discovery Rate, FDR)
3. [**Orthogonal Partial Least Squares - Discriminant Analysis (OPLS-DA)**](https://en.wikipedia.org/wiki/Partial_least_squares_regression) modeling of gender
4. Selection of significant signatures for prediction with either Partial Least Squares - Discriminant Analysis ([**PLS-DA**](https://en.wikipedia.org/wiki/Partial_least_squares_regression)), [**Random Forest**](https://en.wikipedia.org/wiki/Random_forest), or [**Support Vector Machine (SVM)**](https://en.wikipedia.org/wiki/Support_vector_machine).

Note: More details about this history can be found on the Workflow4Metabolomics platform (**W4M00001**; [**DOI:10.15454/1.4811121736910142E12**](https://doi.org/10.15454/1.4811121736910142E12)).

# Tutorial

The workflow is available at our public instance: [http://public.phenomenal-h2020.eu/](http://public.phenomenal-h2020.eu/). You will be able to:

- import the history into your own account, 
- extract the workflow, 
- modify the workflow input parameters (optionally), 
- and run it with either the example data or your own.

If you are new to Galaxy we strongly advise you to first read the **"Galaxy 101 - What is Galaxy?"** tutorial which can be found at [galaxyproject.org/tutorials/g101/](https://galaxyproject.org/tutorials/g101/). This will help you get a better understanding about the basic concepts when running workflows in Galaxy.


# Background

Characterization of the **physiological variations of the metabolome in biofluids** is critical to **understand human physiology** and to **avoid confounding effects** in **cohort studies** aiming at **biomarker discovery**. In this study, conducted by the [**MetaboHUB**](http://www.metabohub.fr/index.php?lang=en&Itemid=473) French Infrastructure for Metabolomics, **urine samples from 183 adults** were analyzed by reversed phase (C18) ultra-high performance liquid chromatography (UPLC) coupled to high-resolution mass spectrometry (LTQ-Orbitrap). After preprocessing of the raw files, a total of **109 metabolites were identified** in the **negative ionization** mode at confidence levels provided by the metabolomics standards initiative (**MSI**) **levels 1 or 2** ([**Roux et al, 2012**](http://dx.doi.org/10.1021/ac300829f)).

The **physiological variations** of the identified metabolites with **age**, **body mass index**, and **gender**, were analyzed by **univariate hypothesis testing** (with control of the False Discovery Rate; **univariate** module) and **multivariate OPLS modeling** ([**Thevenot et al, 2015**](http://dx.doi.org/10.1021/acs.jproteome.5b00354); **multivariate** module), and a **metabolite signature for significant gender classification** by OPLS-DA, Random Forest or SVM was further identified ([**Rinaudo et al, 2016**](http://dx.doi.org/10.3389/fmolb.2016.00026); **biosigner** module).

The **history** (workflow and input/output data) is **publicly available** on the [**Workflow4Metabolomics**](http://workflow4metabolomics.org/) e-infrastructure ([**Giacomoni et al, 2015**](http://bioinformatics.oxfordjournals.org/content/31/9/1493.abstract)) with reference [**W4M00001_Sacurine-statistics**](http://galaxy.workflow4metabolomics.org/history/list_published) (credentials can be obtained by [**requesting an account**](http://workflow4metabolomics.org/account)).

**Raw files** (in both Thermo proprietary and **mzML** open formats) are **publicly available** on the [**MetaboLights**](http://www.ebi.ac.uk/metabolights/index) repository ([MTBLS404](http://www.ebi.ac.uk/metabolights/MTBLS404)).

## Video
The complete workflow can be viewed in action by watching the following two video tutorials:

### STEP 1: How to find and use the Galaxy application

[![find and use Galaxy](http://img.youtube.com/vi/6aqcO7PeSdE/0.jpg)](http://www.youtube.com/watch?v=6aqcO7PeSdE)

### STEP 2: Univariate and Multivariate Statistics workflow tutorial
This video tutorial explains the procedure to load the workflow and match the loaded data to the inputs of the workflow.

[![load and run the workflow](http://img.youtube.com/vi/ABW9982s5gY/0.jpg)](http://www.youtube.com/watch?v=ABW9982s5gY)


## Tutorial

### Step 1: Register and login
On the welcome page of Galaxy you will find a menu item "Login or register". Please make sure you are logged in before proceeding to step two. If you don't have an account yet, you can use the registration form to request access. If you proceed without an account you will not be able to extract the workflows and re-run it, you will only be able to view the results of the shared history.

![Galaxy login menu](images/workflows/sacurine/galaxy_login_menu.png)

### Step 2: Import the workflow
In the same menu at the top of the page you will find an option "Shared Data". Here you are able to load the history of this tutorial by going to the "Histories" option of the drop-down menu. This will bring you to an overview of histories shared by others. 

![Galaxy history menu](images/workflows/sacurine/galaxy_shared_data_history_menu.png)

For this tutorial you have to select the "Univariate and Multivariate Statistics" history. After you click on the link it will give an overview of the dataset. 

![Galaxy published histories](images/workflows/sacurine/galaxy_published_histories.png)

If all went well, you should see a list of intermediate datasets, all shown on a green background. The last thing we have to do here is click on the "import history" link it the upper right part of the page. This will give you the option to rename the history into something else, or leave it as "imported: ...". Finally click on "Import" to save the history in your own account. 

![Galaxy import history](images/workflows/sacurine/galaxy_imported_history.png)

When done correctly, you should see the history appear in the right part of the screen. If so, you can proceed to the next step.

### Step 3: Extract the workflow
By now you can view the history, but to run the actual workflow you have to extract it first from this imported history. This is done by clicking on the "History options" button (wheel/gear icon) in the upper right part of the screen, right above the search box. Select the "Extract Workflow" option here. 

![Galaxy extract workflow](images/workflows/sacurine/galaxy_extract_workflow.png)

Same as for the history, you can now change the name of the workflow, and click on the "Create Workflow" button below the name to extract and save the workflow to your account. When done correctly, you should now see a blue bar with some text that allows you to edit or run the workflow. 

![Galaxy extracted workflow](images/workflows/sacurine/galaxy_extracted_workflow.png)

If so, you can proceed to the next step.

### Step 4: Edit the workflow
You are now able to view, edit and run the extracted workflow. In the menu at the top of the page you find an option "Workflow". On that page you can select the extracted workflow from step 3. When you choose the edit option you can change the individual tools and the parameters used when running the workflow. For example you could change the "(Corrected) p-value significance threshold" from 0.05 to 0.1 of the Univariate tool to adapt the workflow to your needs. 

![Galaxy edit workflow](images/workflows/sacurine/galaxy_edit_workflow.png)

After you make changes to the workflow you have to save them before leaving the "edit" page. This is done by clicking the "Settings" button (wheel/gear icon) in the upper right part of the screen.

### Step 5: Run the workflow
Same as step 4, in the menu at the top of the page you find an option "Workflow". On that page you can select the edited workflow from step 4. But now instead of selecting "edit", we choose "run". This page will allow you to overwrite or create a new history, and select the required input data. Choose a new history, and make sure the "dataMatrix.tsv" is selected in the first input field, "sampleMetaData" in the second, and "variableMetaData.tsv" in the third. When this is done you can click on "Run workflow", a blue button on the top of the page. 

![Galaxy run workflow](images/workflows/sacurine/galaxy_run_workflow.png)

The tools of the workflow will now be scheduled to run as soon as resource become available. In case you selected "Send results to a new history", you will have to switch histories first! This is done using the "View all histories" button in the upper right corner, next to the "History options" button from step 3. Here you can select the correct (newly created) history. You can now follow the progress in the "history" pane on the right. When all boxed are green it finished. You can now view the result of the individual tools by clicking on the "eye"-icon of the appropriate tool.

![Galaxy select hisotry](images/workflows/sacurine/galaxy_select_history.png)

### Step 6: View the results

Now that we have successfully ran an imported history and workflow, we can look at the results. All tools with output will show an "eye"-icon in the green box of the workflow history. This will open/preview the results in Galaxy. Optionally you can edit, download or delete results.

![Galaxy view results](images/workflows/sacurine/galaxy_view_results.png)


Thank you for working your way through the tutorial. Other tutorials are available on our website.