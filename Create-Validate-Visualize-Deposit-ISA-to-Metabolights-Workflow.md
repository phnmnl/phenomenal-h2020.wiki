By [**Philippe Rocca-Serra**](https://www.oerc.ox.ac.uk/people/philippe-rocca-serra) and [**David Johnson**](https://www.oerc.ox.ac.uk/people/david-johnson) (last updated: 2018-01-16)

<a name="contents"></a>
## Contents

1. [Background](#1)
2. [Tutorial](#2)
	1. [Step 1: Register and login](#step_1)
	2. [Step 2: Import ISA Galaxy Workflow](#step_2)
	3. [Step 3: Review and Edit ISACreate tool run parameters](#step_3)
	4. [Step 4: Execute the workflow](#step_4)
	5. [Step 5: Check results and status of upload to Metabolights](#step_5)

3. [Feedback and help](#3)
4. [Acknowledgements](#4)

<a name="1"></a>
## 1. Background
Archiving raw acquisition data in a repository without ancillary description diminished the value of dataset. It makes it harder for people to understand and possibly reuse the said dataset. In this tutorial, we highlight how to make the moment of the experimental plan to generate experimental metadata capable of supporting long term deposition and unambiguous description of a Metabolomics Study. To do so, we will rely on a Galaxy tool powered by a new functionality of the ISA-API to generate ISA standard compliant tabular or json documents.

The following publications provide more information about ISA format and its applications:

- Sansone A-S; ...; (2012). [isa tools](https://europepmc.org/abstract/MED/22281772) Nat Genet. 2012 January 27; 44(2): 121–126.


<a name="2"></a>
## 2. Tutorial

The purpose of this tutorial is to learn how to take advantage of your study design information to **quickly generate** ISA compliant documents, **validate** them and **deposit** them to EMBL-EBI Metabolights. 

The **workflow** is available at our [**PhenoMeNal public instance**](http://public.phenomenal-h2020.eu/) and on deployed PhenoMeNal Cloud Research Environments (CRE).

The tutorial (which you can follow either with the **videos** or with the accompanying **text**) shows you how to:
- **use the Create ISA study Galaxy Tool**. 
- **validate the resulting metadata document using ISA-Tab validator function**,
- **preregister or deposit the ISA formatted study to EMBL-Metabolights.**


Note: if you are new to Galaxy we strongly advise you to first read the [**"Galaxy 101 - What is Galaxy?"**](https://galaxyproject.org/tutorials/g101/) tutorial which will help you get a better understanding about the basic concepts when running workflows in Galaxy.

<a name="step_1"></a>
#### Step 1: Register and login
On the welcome page of Galaxy you will find a **menu item "Login or register"**. Please make sure you are logged in before proceeding to step two. If you don't have an account yet, you can use the registration form to request access. To get an account on the **PhenoMeNal public instance** please check [this tutorial](How-to-register).  If you proceed without an account you will not be able to import the workflow and run it.

![Galaxy login menu](images/workflows/sacurine/galaxy_login_menu.png)


<a name="step_2"></a>
### Step 2: Import ISA Galaxy Workflow

Once logged in, go the 'Shared Data' Menu in the toolbar and then go to the 'Workflow' menu item.

![Galaxy Get Workflows](images/workflows/isa-mtbls-workflow/isa-mtbls-wf-1.png)

From the list of published workflows, select the 'ISA-Create-Validate-Upload' worflow and select 'Import' from the dropdown list of possible actions.

![Galaxy Select ISA Workflow](images/workflows/isa-mtbls-workflow/isa-mtbls-wf-2.png)

If all goes well, users are prompted with success message and they can select 'start using this workflow' to begin a full exploration of the component.

To do so, from this new page, navigate the ISA workflow and select 'Run'

![Galaxy Import ISA Workflow](images/workflows/isa-mtbls-workflow/isa-mtbls-wf-3.png)

<a name="step_3"></a>
### Step 3: Review and Edit ISACreate tool run parameters

If you are completely sure the default settings saved with this workflow are right for you, you can execute the workflow straight away.

![Overview ISA-MTBLS workflow component](images/workflows/isa-mtbls-workflow/isa-mtbls-wf-4.png)

However, it is likely you'll want to use the saved workflow as a template. Therefore, you can take advantage of the edit function to alter the input parameters to match your needs.

![Edit ISAcreate tool Study parameters](images/workflows/isa-mtbls-workflow/isa-mtbls-wf-5.png)

To do so, simply click the pencil icon to activate the edit functionality of any of the given field.

![Edit ISAcreate tool Treatment parameters](images/workflows/isa-mtbls-workflow/isa-mtbls-wf-6.png)


<a name="step_4"></a>
### Step 4: Provide Metabolights API key for the uploader and Execute the workflow

In order to upload an ISA archive to Metabolights, you'll need to create an account at the European database and generate an API key from your account profile.
Once this done, simply copy the API key to the 'Upload' section of the workflow as shown below:

![Metabolights API key](images/workflows/isa-mtbls-workflow/isa-mtbls-wf-8.png)

You are now all set to run a workflow that will create the study metadata descriptors based on study design information, execute the ISA syntactic validator and if the process is succesful, initiate the upload process to EBML-EBI Metabolights servers. Galaxy will indicate the job has been submitted

![Invoke workflow](images/workflows/isa-mtbls-workflow/isa-mtbls-wf-9.png)

<a name="step_5"></a>
### Step 5: Check results and status of upload to Metabolights

Assuming everything went well, let's check the output of this workflow. For optimal use of Galaxy visualization component, as a logged-in user, activate Galaxy Scratchpad. This will allow to spawn as many windows as you need and tile those side by side, thus providing different view points over the ISA formatted metadata.

This is can be to view the ISA metadata as html tables as in the top window, or as parallel coordinates showing the various study groups and the corresponding factor value combinations.

![visualize workflow output results](images/workflows/isa-mtbls-workflow/isa-mtbls-wf-10.png)

Another tile may be added to check the upload status to Metabolights. In this example, we show a report indicated validation success and upload being initiated.

![visualize workflow output and validation report](images/workflows/isa-mtbls-workflow/isa-mtbls-wf-11.png)


Running this ISA Metadata workflow is a very effective way to get acquainted with the various components supporting the ISA format and now available from Galaxy thanks to the PhenoMenAl project.

Once familiar with the tools and setup, you will be able to create,register,deposit and publish FAIR metabolomics datasets in no time.

<a name="3"></a>
## 3. Feedback and help

Feel free to **report any feedback** to us by [**email**](mailto:phenomenal-help@ebi.ac.uk) or via the [**Online Feedback Form**](http://phenomenal-h2020.eu/home/help/).

Other tutorials are available on our website (see the PhenoMeNal [**wiki**](https://github.com/phnmnl/phenomenal-h2020/wiki)). 

[Back to "Contents"](#contents)

<a name="4"></a>
## 4. Acknowledgements

All tools have been developed by the group of Susanna Sansone, from the University of Oxford.

All of these tools have been containerized by [**David Johnson**](https://www.oerc.ox.ac.uk/people/david-johnson) and [**Philippe Rocca-Serra**](https://www.oerc.ox.ac.uk/people/philippe-rocca-serra).

[Back to "Contents"](#contents)
