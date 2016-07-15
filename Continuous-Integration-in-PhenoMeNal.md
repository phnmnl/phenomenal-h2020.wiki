# General concept of Jenkins
## What/Why is Jenkins?
As software developers, we would love to focus more on writing code and have less worries about testing and deployment. This is exactly what Jenkins helps us achieve!
Jenkins makes software project testing and deployment automatic!


## Installing your own Jenkins
In this tutorial, we'll set up Jenkins and install its GitHub plugin so it can automatically run tests every time new code is pushed to github
After that, we'll try to have a solution to automatically push that code to our app server, removing the need for us to manually deploy our software application.


The Following Steps were executed on Ubuntu 16.04:
INSTALL JAVA 8 (Oracle JDK 8):
```bash
  >  sudo add-apt-repository ppa:webupd8team/java
  >  sudo apt-get update
  >  sudo apt-get install oracle-java8-installer
```
Set up the JAVA_HOME Environment Variable. In your /etc/environment ..
Run command like:
   ``` sudo nano /etc/environment ```
  And put the following line as a new line at the end:
JAVA_HOME="/usr/lib/jvm/java-8-oracle"

Now let’s install Jenkins:
First we need to add a new apt repository before starting the install

``` sudo wget -q -O - http://pkg.jenkins-ci.org/debian/jenkins-ci.org.key | sudo apt-key add - ```
If the above command doesn’t work, please try
``` sudo wget -q -O - https://jenkins-ci.org/debian/jenkins-ci.org.key | sudo apt-key add - ```





Results will be automatically pushed to PhenoMeNal docker registry and will be available instantly for pulling / download

# How to add your software tool to Jenkins
step-by-step instructions
Important project configuration parameters in Jenkins (with screenshots!)
