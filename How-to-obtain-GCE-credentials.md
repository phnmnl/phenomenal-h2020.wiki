This tutorial is intended to help users that already have an existing [Google Cloud Platform](https://cloud.google.com) (GCP) account, explaining how to retrieve the "private key" for deployment of the PhenoMeNal Cloud Research Environment (CRE) on Google Cloud.

**This tutorial assumes that either you have a Google Cloud free trial account or that you have been added to a project with credits**.

# How to obtain Google Cloud "private key" 

1. Login to the GCP using your gmail account and select "**APIs**".

![figure1](images/cre/44.png)

2. Make sure that Compute Engine API is activated. 

  2.1. Click on "**Enable APIs & Services**"

![figure2.1](images/cre/gce_compute_engine_activate1.png)

  2.2. On the new search box, write "compute" and the screen will turn as shown below. Click on the "**Google Compute Engine API**" card.

![figure2.2](images/cre/gce_compute_engine_activate2.png)

  2.3.  In the following screen you will get a button "**Enable**" if this needs to be enabled as shown. Alternatively, the button could say "**Manage**", in which case you don't need to anything else and proceed to point 3 below. 

![figure2.2](images/cre/gce_compute_engine_activate3.png)

  2.4. If "**Enable**" is present, click on it. The enabling process might take some minutes.


3. Select "**Credentials**" from the left hand menu and click on "**Create credentials**".

![figure2](images/cre/45.png)

4. Click on "**Service account key**" from the drop down menu under "Create credentials".
![figure3](images/cre/46.png)

5. Select "**Compute Engine default service account**" and click "**Create**"

![figure4](images/cre/47.png)

6. Save your downloaded "**New private key**".

![figure5](images/cre/48.png)

**Note**: Use the complete downloaded key file, in JSON format, for deployment of PhenoMeNal Cloud Research Environment (CRE) onto your Google Cloud.

# PhenoMeNal help and support
[For feedback and help](http://phenomenal-h2020.eu/home/help/)
