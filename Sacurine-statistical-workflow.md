# Univariate and Multivariate Statistics

By [**Etienne Thévenot**](http://etiennethevenot.pagesperso-orange.fr/) (last updated: 2017-08-15)

## Univariate and Multivariate Analysis of Metabolomics Data

**Statistics** are a critical step in metabolomics (and the other *omics*) data analysis, e.g. to:
1. **explore** the dataset (visualize the data, detect outlier samples or variables, identify cluster of samples)
2. identify which variables have intensities **signficantly distinct** between levels of qualitative factor (or are signficantly correlated with a quantitative response)
3. build **predictive models** of these responses
4. **select variables** which significantly contribute to the performance of these models

Three **modules** have been developed in Galaxy to perform such statistics:
- **univariate** for step 2
- **multivariate** ([**Wold, 2001**](https://doi.org/10.1016/S0169-7439(01)00155-1); [**Trygg and Wold, 2002**](https://doi.org/10.1002/cem.695); [**Thévenot et al, 2015**](https://doi.org/10.1021/acs.jproteome.5b00354)) for steps 1 (Principal Component Analysis) and 3 (Partial Least-Squares)
- **biosigner** ([**Rinaudo et al, 2016**](https://doi.org/10.3389/fmolb.2016.00026)) for step 4 (significant signatures for either Partial Least Square Discriminant Analysis, Random Forest, or Support Vector Machine classifiers between two groups).
They are available on the [**Workflow4Metabolomics**](http://workflow4metabolomics.org/) e-infrastructure ([**Guitton et al, 2017**](https://doi.org/10.1016/j.biocel.2017.07.002)), and also on the [**PhenoMeNal instance**](http://public.phenomenal-h2020.eu/) as described in the tutorial below. 

These analyses take a input a sample by variable **table of intensities** (e.g. an MS peak table, or an NMR table of bucket intensities) in addition to, for steps 2-3, the values of the **response** (e.g. treatment, body mass index, etc.). They return metrics about samples (e.g. scores) or variables (e.g. **p-values**, loadings, **Variable Importance in Projection**).

## The "W4M univariate-multivariate-statistics" history (W4M00001)

This history, which is publicly available on the [**PhenoMeNal instance**](http://public.phenomenal-h2020.eu/), is an example of a statistical workflow applied to metabolomics data. The objective is to characterize the **physiological variations** of the **urine metabolome** with age, body mass index (BMI), and **gender** in a **human cohort** ([**Thévenot et al, 2015**](https://doi.org/10.1021/acs.jproteome.5b00354)).

The **dataset** ([**MTBLS404**](http://www.ebi.ac.uk/metabolights/MTBLS404)) consists of:
1. a peak table of 183 samples and 110 metabolites
2. the age, BMI, and gender of the 183 volunteers

The **format** of the dataset consists of 3 tables: the **dataMatrix**, the **sampleMetadata**, and the **variableMetadata** tabulated files (.tsv files which you can open with spreadsheet software such as [Excel](https://products.office.com/en-us/excel) or [OpenOffice](https://www.openoffice.org/)). More details about these formats can be found on slides 4-9 from [**this presentation**](http://workflow4metabolomics.org/sites/workflow4metabolomics.org/files/w4e2017-Data_processing.pdf).

The **workflow** ([**W4M00001**](https://doi.org/10.15454/1.4811121736910142E12)) consists of:
1. [**Principal Component Analysis (PCA)**](https://en.wikipedia.org/wiki/Principal_component_analysis) of the dataset
2. [**Student's t-test**](https://en.wikipedia.org/wiki/Student%27s_t-test) of intensity differences between gender, with correction for multiple testing (False Discovery Rate, FDR)
3. [**Orthogonal Partial Least Squares - Discriminant Analysis (OPLS-DA)**](https://en.wikipedia.org/wiki/Partial_least_squares_regression) modeling of gender
4. Selection of significant signatures for prediction with either Partial Least Squares - Discriminant Analysis ([**PLS-DA**](https://en.wikipedia.org/wiki/Partial_least_squares_regression)), [**Random Forest**](https://en.wikipedia.org/wiki/Random_forest), or [**Support Vector Machine (SVM)**](https://en.wikipedia.org/wiki/Support_vector_machine).

Note: More details about this history can be found on the [**Workflow4Metabolomics**](http://workflow4metabolomics.org/) platform (**W4M00001**; [**DOI:10.15454/1.4811121736910142E12**](https://doi.org/10.15454/1.4811121736910142E12)).

## Tutorial

The purpose of this tutorial is to **show you how to import and re-run the history**, to better understand how to use the statistical modules for your **own analyses**.

The **history** (i.e., the workflow and associated input and ouput data) is available at our [**PhenoMeNal public instance**](http://public.phenomenal-h2020.eu/).

The tutorial (which you can follow either with the **videos** or with the accompanying **text**) shows you how to:
- **import the history** into your own account, 
- **extract the workflow**, 
- **modify the workflow** input parameters (optionally), 
- and **run it** with either the example data or your own.


Note: if you are new to Galaxy we strongly advise you to first read the [**"Galaxy 101 - What is Galaxy?"**](https://galaxyproject.org/tutorials/g101/) tutorial which will help you get a better understanding about the basic concepts when running workflows in Galaxy.

### Video
The complete workflow can be viewed in action by watching the following two video tutorials:

#### STEP 1: How to find and use the Galaxy application

[![find and use Galaxy](http://img.youtube.com/vi/6aqcO7PeSdE/0.jpg)](http://www.youtube.com/watch?v=6aqcO7PeSdE)

#### STEP 2: Univariate and Multivariate Statistics workflow tutorial
This video tutorial explains the procedure to load the workflow and match the loaded data to the inputs of the workflow.

[![load and run the workflow](http://img.youtube.com/vi/ABW9982s5gY/0.jpg)](http://www.youtube.com/watch?v=ABW9982s5gY)

### Accompanying text with snapshots

#### Step 1: Register and login
On the welcome page of Galaxy you will find a **menu item "Login or register"**. Please make sure you are logged in before proceeding to step two. If you don't have an account yet, you can use the registration form to request access. If you proceed without an account you will not be able to extract the workflows and re-run it, you will only be able to view the results of the shared history.

![Galaxy login menu](images/workflows/sacurine/galaxy_login_menu.png)

#### Step 2: Import the workflow
In the same menu at the top of the page you will find an option **"Shared Data"**. Here you are able to load the history of this tutorial by going to the "Histories" option of the drop-down menu. This will bring you to an overview of histories shared by others. 

![Galaxy history menu](images/workflows/sacurine/galaxy_shared_data_history_menu.png)

For this tutorial you have to select the **"Univariate and Multivariate Statistics"** history. After you click on the link it will give an **overview of the dataset**. 

![Galaxy published histories](images/workflows/sacurine/galaxy_published_histories.png)

If all went well, you should see a list of intermediate datasets, all shown on a green background. The last thing we have to do here is click on the **"import history"** link it the upper right part of the page. This will give you the option to rename the history into something else, or leave it as "imported: ...". Finally click on **"Import"** to save the history in your own account. 

![Galaxy import history](images/workflows/sacurine/galaxy_imported_history.png)

When done correctly, you should see the history appear in the right part of the screen. If so, you can proceed to the next step.

#### Step 3: Extract the workflow
By now you can view the history, but to run the actual workflow you have to **extract** it first from this imported history. This is done by clicking on the **"History options" button (wheel/gear icon)** in the upper right part of the screen, right above the search box. Select the **"Extract Workflow"** option here. 

![Galaxy extract workflow](images/workflows/sacurine/galaxy_extract_workflow.png)

Same as for the history, you can now change the name of the workflow, and click on the **"Create Workflow"** button below the name to extract and save the workflow to your account. When done correctly, you should now see a blue bar with some text that allows you to **edit** or **run** the workflow. 

![Galaxy extracted workflow](images/workflows/sacurine/galaxy_extracted_workflow.png)

If so, you can proceed to the next step.

#### Step 4: Edit the workflow
You are now able to **view**, **edit** and **run** the extracted workflow. In the menu at the top of the page you find an option "Workflow". On that page you can select the extracted workflow from step 3. When you choose the edit option you can change the individual tools and the parameters used when running the workflow. For example you could change the "(Corrected) p-value significance threshold" from 0.05 to 0.01 in the Univariate tool to get more stringent results. 

![Galaxy edit workflow](images/workflows/sacurine/galaxy_edit_workflow.png)

After you make changes to the workflow you have to **save** them before leaving the "edit" page. This is done by clicking the **"Settings" button (wheel/gear icon)** in the upper right part of the screen.

**Warning: Saving workflows is very important since, unlike histories, workflows are not saved automatically**.

#### Step 5: Run the workflow
Same as step 4, in the menu at the top of the page you find an option **"Workflow"**. On that page you can select the edited workflow from step 4. But now instead of selecting "edit", we choose **"run"**. This page will allow you to overwrite or create a new history, and select the required input data. Choose a new history, and make sure the "dataMatrix.tsv" is selected in the first input field, "sampleMetaData" in the second, and "variableMetaData.tsv" in the third. When this is done you can click on "Run workflow", a blue button on the top of the page. 

![Galaxy run workflow](images/workflows/sacurine/galaxy_run_workflow.png)

The tools of the workflow will now be scheduled to run as soon as resource become available. In case you selected "Send results to a new history", you will have to switch histories first! This is done using the "View all histories" button in the upper right corner, next to the "History options" button from step 3. Here you can select the correct (newly created) history. You can now follow the progress in the "history" pane on the right. When all boxed are green it finished. You can now view the result of the individual tools by clicking on the "eye"-icon of the appropriate tool.

![Galaxy select hisotry](images/workflows/sacurine/galaxy_select_history.png)

#### Step 6: View the results

Now that we have successfully ran an imported history and workflow, we can look at the results. All tools with output will show an "eye"-icon in the green box of the workflow history. This will open/preview the results in Galaxy. Optionally you can edit, download or delete results.

![Galaxy view results](images/workflows/sacurine/galaxy_view_results.png)

Below is a description of some of the ouputs from each module. You can find **additional details about the statistical modules** (parameters, diagnostics, output files and graphics) in:
* the documentation section at the bottom of the Galaxy pages (where you select your parameters) 
* the course presentations on the Workflow4Metabolomics plaform about [**univariate**](http://workflow4metabolomics.org/sites/workflow4metabolomics.org/files/w4e2017-%20HOW_TO_HYPOTHESIS_TESTING.pdf) and [**multivariate**](http://workflow4metabolomics.org/sites/workflow4metabolomics.org/files/w4e2017--multivariate-statistics.pdf) statistics
* the vignettes from the [**ropls**](http://bioconductor.org/packages/ropls/) and [**biosigner**](http://bioconductor.org/packages/biosigner/) packages

##### 1) **Principal component analysis [6: Multivariate__figure.pdf]**

The defaults graphic is shown below (as we are more interested in the *gender* factor here, we asked to color the points from the score plots by setting `Ellipses` to *gender*, in the `Advanced graphical parameters`). We observe that the difference between genders is not main source of variance in the first two PCA dimensions.

![Galaxy PCA results](images/workflows/sacurine/Galaxy6-[Multivariate__figure.pdf].png)
**PCA summary plot.** **Top left** `overview`: the **scree** plot (i.e.,
inertia barplot) suggests that 3 components may be sufficient to capture most of
the inertia; **Top right** `outlier`: this graphics shows the distances within
and orthogonal to the projection plane (see [Hubert et al., 2005](https://pdfs.semanticscholar.org/250b/4f05982b491ad80ba8b986d958eedb69a6be.pdf)): the name of the samples
with a high value for at least one of the distances are indicated; **Bottom
left** `x-score`: the variance along each axis equals the variance captured by
each component: it therefore depends on the total variance of the dataMatrix *X*
and of the percentage of this variance captured by the component (indicated in
the labels); it decreases when going from one component to a component with
higher indice; **Bottom right** `x-loading`: the 3 variables with most extreme
values (positive and negative) for each loading are black colored and labeled.

Note:
1. A specific `Graphic type` can be selected within the `Advanced graphical parameters` [default = `summary`]

2. Since the **dataMatrix** does not contain missing value, the singular value decomposition was used by default; NIPALS can be selected with the `Algorithm` argument within the `Advanced computational parameters`,

3. The default (NA) `Number of predictive components` for PCA means that components (up to 10) will be computed until the cumulative variance exceeds 50%. If the 50% have not been reached at the 10th component, a warning message will be issued (you can still compute the following components by specifying the `Number of predictive components` value).

4. The values of the scores (respectively the loadings) along the two selected components have been added to the **[4. Multivariate_sampleMetadata.tsv]** (respectively to the **[5. Multivariate_variableMetadata.tsv]**) tables

5. The values of the variance captured by the 9 components can be seen in the **[7. Multivariate_information.txt]** text file

##### 2) **Univariate hypothesis testing [8: Univariate_Multivariate_variableMetadata.tsv]**

![Galaxy Univariate results](images/workflows/sacurine/Galaxy9-[Univariate_figure.pdf].png)

##### 3) **Partial least-squares: PLS and PLS-DA [13. Multivariate__figure.pdf]**

For **PLS (and OPLS)**, the **Y** response(s) must be provided to the `opls`
method. **Y** can be either a numeric vector (respectively matrix) for single
(respectively multiple) **(O)PLS regression**, or a character factor for
**(O)PLS-DA classification** as in the following example with the *gender*
qualitative response:

![Galaxy OPLS-DA results](images/workflows/sacurine/Galaxy13-[Multivariate__figure.pdf].png)
**OPLS-DA model of the gender response.** **Top left**:
`significance` diagnostic: the **R2Y** and **Q2Y** of the model are compared
with the corresponding values obtained after random permutation of the *y*
response; **Top right**: `inertia` barplot: the graphic here suggests that 3
orthogonal components may be sufficient to capture most of the inertia; **Bottom
left**: `outlier` diagnostics; **Bottom right**: `x-score` plot: the number of
components and the cumulative **R2X**, **R2Y** and **Q2Y** are indicated below the
plot.

To perform **OPLS(-DA)**, we set `orthoI` (number of components which are
*ortho*gonal; *I*nteger) to either a specific number of orthogonal components,
or to NA. Let us build an OPLS-DA model of the *gender* response.

Note:

1. When set to NA (as in the default), **the number of components** `predI` is
   determined automatically as follows [@Eriksson2001]: A new component *h* is
   added to the model if:

  + $R2Y_h \geq 0.01$, i.e., the percentage of **Y** dispersion (i.e., sum of
    squares) explained by component *h* is more than 1 percent, and

  + $Q2Y_h=1-PRESS_h/RSS_{h-1} \geq 0$ for PLS (or 5% when the number of
    samples is less than 100) or 1% for OPLS: $Q2Y_h \geq 0$ means that the
    predicted residual sum of squares ($PRESS_h$) of the model including the new
    component *h* estimated by 7-fold cross-validation is less than the residual
    sum of squares ($RSS_{h-1}$) of the model with the previous components only
    (with $RSS_0$ being the sum of squared **Y** values).

2. The **predictive performance** of the full model is assessed by the
cumulative **Q2Y** metric: $Q2Y=1-\prod\limits_{h=1}^r (1-Q2Y_h)$. We have $Q2Y
\in [0,1]$, and the higher the **Q2Y**, the better the performance. Models
trained on datasets with a larger number of features compared with the number of
samples can be prone to **overfitting**: in that case, high **Q2Y** values are
obtained by chance only. To estimate the significance of **Q2Y** (and **R2Y**)
for single response models, permutation testing [@Szymanska2012] can be used:
models are built after random permutation of the **Y** values, and $Q2Y_{perm}$
are computed. The *p*-value is equal to the proportion of $Q2Y_{perm}$ above
$Q2Y$ (the **default number of permutations is 20** as a compromise between quality
control and computation speed; it can be increased with the `permI` parameter,
e.g. to 1,000, to assess if the model is significant at the 0.05 level),

3. The **NIPALS** algorithm is used for PLS (and OPLS); *dataMatrix* matrices
with (a moderate amount of) missing values can thus be analysed.

1. For OPLS modeling of a single response, the number of predictive component is
1,

2. In the (`x-score` plot), the predictive component is displayed as abscissa
and the (selected; default = 1) orthogonal component as ordinate.

We see that our model with 3 predictive (*pre*) components has significant and
quite high R2Y and Q2Y values.

##### 4) **Selection of significant signatures [16: Biosigner_figure-tier.pdf]**

The **biosigner** module implements an innovative method to select variables which significantly contribute to the prediction performance of a binary classifier (i.e. for the discrimination between two classes; [**Rinaudo et al., 2016**](https://doi.org/10.3389/fmolb.2016.00026/)). The procedure is iterative: once a selection of variables has been found, the dataset is restricted to these significant variables, and the procedure is re-run until, for a given round, all candidate variables are found significant (in this case the signature consists of these variables), or until there is no variable left to be tested (in this case the signature is empty). The biosigner algorithm therefore returns a stable final **S** signature (possibly empty), in addition to several **tiers** (from **A** to **E**) corresponding to the variables discarded during one of the previous iterations (e.g., variables from the **A** tier were selected in all but the last iteration).

**Feature selection**, i.e., the selection of the few features (i.e., the molecular signature) which are of highest discriminating value, is a critical step in building a robust and relevant classifier (such as **Partial Least Square Discriminant Analysis** (PLS-DA), **Random Forest** (RF) and **Support Vector Machines** (SVM)). Since the comprehensive analysis of all combinations of features is not computationally tractable, several **selection techniques** have been described. The major challenge for such methods is to be **fast** and extract **restricted and stable molecular signatures** which still provide **high performance** of the classifier.


[**biosigner**](http://bioconductor.org/packages/biosigner/)
[**Rinaudo et al., 2016**](https://doi.org/10.3389/fmolb.2016.00026/)


1. the dataset is split into training and testing subsets (by bootstraping,
   controling class proportion),

2. model is trained on the training set and balanced accuracy is evaluated on
   the test set,

3. the features are ranked according to their importance in the model,

4. the relevant feature subset at level *f* is found by a binary search: a
   feature subset is considered relevant if and only if, when randomly permuting
   the intensities of other features in the test subsets, the proportion of
   increased or equal prediction accuracies is lower than a defined threshold
   *f*,

5. the dataset is restricted to the selected features and steps 1 to 4 are
   repeated until the selected list of features is stable.

Three binary classifiers are included, namely **PLS-DA**, **RF** and **SVM**, as the performances of each machine
learning approach may vary depending on the structure of the dataset. The algorithm returns the **tier** of each feature for the selected classifer(s): tier **S** corresponds to the **final signature**, i.e., features which have been found significant in all the selection steps; features with tier *A* have been found significant in all but the last selection, and so on for tier *B* to *D*. Tier *E* regroup all previous round of selection.

As for a classical classification algorithm, the `biosign` method takes as input the `x` samples times features data frame (or matrix) of intensities, and the `y` factor (or character vector) of class labels (note that only binary classification is currently available). It returns the signature (`signatureLs`: selected feature names) and the trained model (`modelLs`) for each of the selected classifier. The `plot` method for `biosign` objects enable to visualize the individual boxplots of the selected features. Finally, the `predict` method allows to apply the trained classifier(s) on new datasets.

The algorithm has been successfully applied to **transcriptomics** and **metabolomics** data [@Rinaudo2016; see also the *Hands-on* section below).

![Galaxy Biosigner results](images/workflows/sacurine/Galaxy16-[Biosigner__figure-tier.pdf].png)



Let us look for signatures of *type* in the *diaplasma* dataset by using the
`biosign` method. To speed up computations in this demo vignette, we restrict
the number of features (from 5,501 to about 500) and the number of bootstraps (5
instead of 50 [default]); the selection on the whole dataset, 50 bootstraps, and
the 3 classifiers, takes around 10 min.

```{r select}
featureSelVl <- variableMetadata[, "mzmed"] >= 450 &
variableMetadata[, "mzmed"] < 500
sum(featureSelVl)
dataMatrix <- dataMatrix[, featureSelVl]
variableMetadata <- variableMetadata[featureSelVl, ]
```

```{r biosign_false, eval = FALSE}
set.seed(123)
diaSign <- biosign(dataMatrix, sampleMetadata[, "type"], bootI = 5)
set.seed(NULL)
```

```{r biosign, echo = FALSE}
set.seed(123)
diaSign <- biosign(dataMatrix, sampleMetadata[, "type"], bootI = 5,
plotL = FALSE)
plot(diaSign, file.pdfC = "figures/diasign.png")
set.seed(NULL)
```
![**Figure 2:** Relevant signatures for the *PLS-DA*, *Random Forest*, and *SVM*
classifiers extracted from the diaplasma dataset. The *S* tier corresponds to the
final metabolite signature, i.e., metabolites which passed through all the
selection steps.](figures/diasign.png)

The arguments are:

+ `x`: the numerical matrix (or data frame) of intensities (samples as rows,
  variables as columns),

+ `y`: the factor (or character) specifying the sample labels from the 2
  classes,

+ `methodVc`: the classifier(s) to be used; here, the default *all* value means
  that all classifiers available (*plsda*, *randomforest*, and *svm*) are
  selected,

+ `bootI`: the number of bootstraps is set to 5 to speed up computations when
  generating this vignette; we however recommend to keep the default 50 value
  for your analyzes (otherwise signatures may be less stable).

Note:

1. If some features from the `x` matrix/data frame contain missing values (NA),
   these features will be removed prior to modeling with Random Forest and SVM
   (in contrast, the NIPALS algorithm from PLS-DA can handle missing values),

2. The `set.seed` command was used here to be sure that the results from this
   vignette can be reproduced exactly; by choosing alternative seeds (and the
   default `bootI` = 50), similar signatures are obtained, showing the stability
   of the selection.


The resulting signatures for the 3 selected classifiers are both printed and
plotted as **tiers** from *S*, *A*, up to *E* by decreasing relevance. The (*S*)
tier corresponds to the final signature, i.e. features which passed through all
the backward selection steps. In contrast, features from the other tiers were
discarded during the last (*A*) or previous (*B* to *E*) selection rounds.

Note that *tierMaxC = 'A'* argument in the *print* and *plot* methods can be
used to view the features from the larger *S+A* signatures (especially when no
*S* features have been found, or when the performance of the *S* model is much
lower than the *S+A* model).

The **performance** of the model built with the input dataset (*balanced
accuracy*: mean of the *sensitivity* and *specificity*), or the subset
restricted to the *S* or *S+A* signatures are shown. We see that with 1 to 5 *S*
feature signatures (i.e., less than 1% of the input), the 3 classifiers achieve
good performances (even higher than the full Random Forest and SVM
models). Furthermore, reducing the number of features decreases the risk of
building non-significant models (i.e., models which do not perform significantly
better than those built after randomly permuting the labels). The signatures
from the 3 classifiers have some distinct features, which highlights the
interest of comparing various machine learning approaches.

The **individual boxplots** of the features from the *complete* signature can be
visualized with:

```{r boxplot_false, eval = FALSE}
plot(diaSign, typeC = "boxplot")
```

```{r boxplot, echo = FALSE}
plot(diaSign, typeC = "boxplot", file.pdfC = "figures/diasign_box.png")
```
![**Figure 3:** Individual boxplots of the features selected for at least one of
the classification methods. Features selected for a single classifier are
colored (*red* for PLS-DA, *green* for Random Forest and *blue* for SVM).](figures/diasign_box.png)

Let us see the metadata of the *complete* signature:

```{r signature}
variableMetadata[getSignatureLs(diaSign)[["complete"]], ]
```

We observe that the *taurochenodeoxycholic acid* has been annotated, in addition
to another [M-H]- ion at 470.233 Da. Six out of the 8 features are very
significant by univariate hypothesis testings of difference between *type*
medians, and to a lesser extent, of the correlation with *age* and *body mass
index*.

## Enjoy your analyses!

Thank you for working your way through the tutorial and enjoy further analyses with your own data. Feel free to **report any feedback** to us by [**email**](mailto:phenomenal-help@ebi.ac.uk) or via the [**Online Feedback Form**](http://phenomenal-h2020.eu/home/help/). Other tutorials are available on our website (see the PhenoMeNal [**wiki**](https://github.com/phnmnl/phenomenal-h2020/wiki)). 

## Acknowledgements

All of these Galaxy modules have been containerized by [**Pierrick Roger**](https://fr.linkedin.com/in/pierrick-roger-mele-90022434/en) and integrated into the PhenoMeNal instance with the help of [**Pablo Moreno**](https://www.ebi.ac.uk/about/people/pablo-moreno). [**Michael van Vliet**](https://www.researchgate.net/profile/Michael_Vliet) did a huge work in improving and testing this tutorial.