For an overview of [PhenoMeNal services](http://phenomenal-h2020.eu/home/), how to create your cloud research environment, and how to access Galaxy workflows for metabolomics data.

## How to deploy a PhenoMeNal Cloud Research Environment (CRE) 
1. Click on "**Create Cloud Research Environment**" or "**CRE**"  tab  on the main menu to create a CRE instance onto a cloud provider of choice (A).
Alternately, click on “**Galaxy workflow**” (B) tab to test drive the PhenoMeNal public instance.

![figure1](./images/cre/Picture28.png)

**Note**: The public instance is aimed only to scope out the services offered by PhenoMeNal and can be accessed by everyone. The response will vary depending on the infrastructure workload/users testing the instance.


2. Click on "**Elixir SSO**" tab to register/login. You can use your existing ORCID, LinkedIn, Google or institutional account to register. For a step-by-step tutorial, see [How to register](https://github.com/phnmnl/phenomenal-h2020/wiki/How-to-register).

![figure7](./images/cre/7.png)

(The ELIXIR Single Sign-On (SSO) is an authentication and authorisation infrastructure (AAI) provided by ELIXIR. It enables people from the biomedical community to use their own credentials for registering and logging in a new service.)

3. Select your Cloud provider; OpenStack, AWS or Google Cloud Platform for the CRE deployment. Alternately, choose PhenoMeNal Cloud, the free cloud service, to create your own CRE. 

### Deployment Alternative 1: PhenoMeNal sponsored CRE
1. Click on the “Select” button to deploy your CRE on the free PhenoMeNal cloud.

 ![figure9](./images/cre/9.png)

 **Figure 3** Setting up of CRE using the free PhenoMeNal Cloud.

2. Click “Register” tab to access the user registration form for creating your login

![figure10](./images/cre/10.png)

 **Figure 4** Registration on the PhenoMeNal cloud.

3. Create a username and password.

![figure11](./images/cre/11.png)

 **Figure 5** User registration form 

4. Login to enter the PhenoMeNal deployed Galaxy instance.

![figure12](./images/cre/12.png)

 **Figure 6** User login


## Deployment Alternative 2: Amazon AWS
This alternative requires that you have an Amazon AWS account with credit. Follow the directions that are available in the figures ahead to deploy a PhenoMeNal VRE to Amazon AWS.
**Note**: Please make sure to switch off the deployment once you are done using it, otherwise this will continue to use your Amazon AWS credit. 

1. Click on Amazon Web services to deploy using your credentials .

![figure13](./images/cre/13.png)

 **Figure 7** Deployment on Amazon 

2. Enter your Amazon AWS Access Key ID and Secret Access Key

 ![figure14](./images/cre/14.png)

 **Figure 8** Logging into Amazon using access key

Enter your Amazon AWS Access Key ID and Secret Access Key. If you have an account with Amazon AWS, but you don’t know how to get these access tokens, please see the following link: [http://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_access-keys.html#Using_CreateAccessKey](http://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_access-keys.html#Using_CreateAccessKey). After that, select the region where you want to deploy.

3. Create Galaxy username and password. With this user you will be able to administer the instance and create more users if needed.

![figure15](./images/cre/15.png)
**Figure 9** Creating Galaxy username and password on AWS

# Deployed PhenoMeNal Galaxy Instance

The PhenoMeNal Galaxy installation consists of set of tools available through a workflow environment.  

1. Login to the PhenoMeNal CRE deployed Galaxy instance using your user credentials (as acquired in the above steps). Go to the User drop-down menu on the top bar and select the Login option in the menu.

![figure16](./images/cre/16.png)

**Figure 10** PhenoMeNal Galaxy login 

**Note**: The branding can change a bit depending on where and when the instance of Galaxy was deployed. You need to login to use the Workflow and Visualization features on the main menu of the PhenoMeNal Galaxy page.

Presented with the login prompt, enter the email used to create your account at the CRE Portal 

![figure17](./images/cre/17.png)

**Figure 11** Galaxy Login: Enter your username and password 

**Note**: The Galaxy instance running on the PhenoMeNal sponsored CRE deployment is not meant for large scale data analysis, but for some analysis within the infrastructure with data remaining in the system for a longer while than the other public instance. The PhenoMeNal sponsored CRE is **not** meant for sensitive or private data, so you should not upload that kind of data there. This however, does not apply deployment on your Amazon AWS account.


2. The PhenoMeNal Galaxy instance offers first time users the option of "Quickstart". Visit the PhenoMeNal for [YouTube](https://www.youtube.com/channel/UCXGAvsVNQk-aUpckjRC8Ang) channel for demonstrations on the exsisting workflows. For detailed step-by-step tutorials click on the individual tabs: [Fluxomics](https://portal.phenomenal-h2020.eu/help/fluxomics-workflow), [LC-MS](https://portal.phenomenal-h2020.eu/help/MS-MetFrag-XCMS-Workflow), [NMR](https://portal.phenomenal-h2020.eu/help/NMR1d-Workflow) and [Statistics](https://portal.phenomenal-h2020.eu/help/Sacurine-statistical-workflow) or "[Request help](http://phenomenal-h2020.eu/home/help/)" from the PhenoMeNal team.
The user can also visit the official Galaxy website for [documentation](https://galaxyproject.org/learn/).

![figure18](./images/cre/29.png)

**Figure 12** Galaxy CRE page



# PhenoMeNal App Library
## Browsing the  PhenoMeNal App Library
The PhenoMeNal application library referred to as the “[App Library](https://portal.phenomenal-h2020.eu/app-library)” is a service catalogue providing a list of tools contained within the PhenoMeNal CRE. These tools are available via Galaxy workflows and Jupyter libraries.

To search for a metabolomics analysis tool, type the name of the tool in the search box. You can also filter your results on the basis of functionality, approach, and Instrument data type by checking the boxes of the search tree on the left
 
![figure19](./images/cre/19.png)

**Figure 13** App Library listing the available tools

# Using PhenoMeNal Galaxy: guided examples
1. Login with your registered account (Figure 14).

    ![figure20](./images/cre/30.png)

    **Figure 14** PhenoMeNal Galaxy landing page

The Galaxy Homepage page is divided into three columns. On the right hand side, you will see the history of the system. On the left hand side, you will see a various tools available. On the top, you will find the action bar that allows you to do various activities within Galaxy VRE using your own data. 

   
2. Create a workflow using Galaxy using the following steps

    a. On the top menu, select ‘Shared data’, from the dropdown menu, select ‘Histories’.
    ![figure22](./images/cre/31.png)

    **Figure 15** Select "Histories" to view the available datasets

    b. From available data set, click on ‘w4m-sacurine-statistics’. It might take a while to load, please be patient.

    ![figure23](./images/cre/32.png)

    **Figure 16** Galaxy Walkthrough - data loading

    c. The page displayed shows the public history of the data set. To view each section, click on the eye symbol. To download the data, click on hyperlink of each data set.
    ![figure25](./images/cre/33.png)
    **Figure 17** Results page for data display      

4. In order to analyse this data, you will need to make a copy of your data set in your own Galaxy VRE account. To this, click on the ‘Import history’ link. Click the title of the pop-up dialogue, change the title, then click on ‘Import’.
   ![figure18](./images/cre/34.png)
 **Figure 18** Import history for data analysis

5. A list of history is displayed on the right hand side. 

![figure18](./images/cre/35.png)


 **Figure 19** View history 

 6. Click on the visualisation button. You will be able to see visualisation of the data set.
![figure20](./images/cre/36.png)


 **Figure 20** Example of data visualisation