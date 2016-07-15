# General concept of Jenkins
## What/Why is Jenkins?
As software developers, we would love to focus more on writing code and have less worries about testing and deployment. This is exactly what Jenkins helps us achieve!
Jenkins makes software project testing and deployment automatic!


## Installing your own Jenkins
In this tutorial, we'll set up Jenkins and install its GitHub plugin so it can automatically run tests every time new code is pushed to github
After that, we'll try to have a solution to automatically push that code to our app server, removing the need for us to manually deploy our software application.


The Following Steps were executed on Ubuntu 16.04:
- INSTALL JAVA 8 (Oracle JDK 8):
```bash
  sudo add-apt-repository ppa:webupd8team/java
  sudo apt-get update
  sudo apt-get install oracle-java8-installer
```
- Set up the JAVA_HOME Environment Variable. In your /etc/environment ..
Run command like:
   ``` sudo nano /etc/environment ```
  And put the following line as a new line at the end:
``` JAVA_HOME="/usr/lib/jvm/java-8-oracle" ```

- Now let’s install Jenkins:
- First we need to add a new apt repository before starting the install

``` sudo wget -q -O - http://pkg.jenkins-ci.org/debian/jenkins-ci.org.key | sudo apt-key add - ```

    - If the above command doesn’t work, please try:
     ``` sudo wget -q -O - https://jenkins-ci.org/debian/jenkins-ci.org.key | sudo apt-key add - ```



```sudo sh -c 'echo deb http://pkg.jenkins-ci.org/debian binary/ > /etc/apt/sources.list.d/jenkins.list' ```

``` sudo apt-get update ```

- Now we can start the installation:
``` sudo apt-get install jenkins ```


- This is what will happen:
    - Jenkins will be launched as a daemon on start up. More details can be found in ```/etc/init.d/jenkins``` 
    - The 'jenkins' user is created to run this service
    - If for any reason you are troubleshooting Jenkins, the log file will be placed in
             ```/var/log/jenkins/jenkins.log```
    - ```/etc/default/jenkins``` will capture configuration parameters for the launch like e.g 
            JENKINS_HOME
    - By default, Jenkins listen on port 8080. Access this port with your browser to start configuration


- Once complete, Jenkins will be running and available on port 8080. Navigate your browser to:
            ```localhost:8080``` 
and you'll see the Jenkins landing page

- When you run Jenkins for the first time, you will be asked to unlock it. To ensure Jenkins is securely set up by the administrator, a password has been written to the log (it will give you the location, just copy and paste the password from there)
    - For any reasons, if errors occur when you click “save” or “apply” in the “configure global security” page. You will be redirected to a login page. Oops, you don’t know the username and password. You can’t login. You need to reset Jenkins by running the command ``` sudo nano /var/lib/jenkins/config.xml``` and changing ``` “<useSecurity>true</useSecurity>” ``` to ``` “<useSecurity>false</useSecurity>” ```. After saved, you need to restart jenkins service by running:  sudo service jenkins restart Then you will be able to redo jenkins security settings.
    - In the ```configure global security``` setting page, if you want to use ```Unix user/group database``` as ```security realm```, you need to add user ```jenkins``` to ```shadow``` group by the command: ```sudo usermod -a -G shadow jenkins```
- If all goes well, you will be greeted by the “Customize Jenkins” page .. feel free to close it!

- On the Jenkins landing page, click the “Manage Jenkins“ link, and then the“ Manage Plugins“ link. Switch to the “Available“ tab, and search for the “GitHub Plugin“. Click the “Install“ checkbox, and then the “Download now and install after restart button“.
- This will initiate the install sequence. The “GitHub plugin“ has several dependencies, so multiple plugins will be installed. At the bottom of the page, check the “Restart Jenkins when installation is complete“ and make sure no jobs are running - this will prompt Jenkins to restart once the installations are complete.
- Or you can restart Jenkins manually by doing:
 ``` sudo service jenkins restart ```

- By the way, we still need to install Git:
``` sudo apt-get install git ```

I'm hoping that you are familiar with github .. create a github repository and add the following java class (name it HelloWorld.java):
      public class HelloWorld {
         public static void main(String args[]){
            System.out.println("Hello World .. Jenkins is here!");
         }
      }

- see here for an example:
``` https://github.com/nsadawi/JavaHelloWorld/ ```

- Now, let's go back to Jenkins as it has restarted and let's add our project. Click the "New Item" button. Use "hello-world-jenkins" for the item name, choose "Build a free-style software project", and click "OK".
- Now you should be on the project's settings page
- Feel free to add some project description
- Add your project's GitHub URL to the GitHub project box:	
``` https://github.com/<your-github-name>/JavaHelloWorld/ ```

- After that, from "Source Code Management" choose the "Git" option
- New fields will appear, add the URL to our GitHub project repo to the Repository URL field (don't worry about the credentials):
``` https://github.com/<your-github-name>/JavaHelloWorlds.git ```

- From the check boxes below this, you need to tick ```Build when a change is pushed to GitHub```
- By doing this, our project will build each time we push to our GitHub repository.
- Always bear in mind, we need to tell Jenkins what to do when it runs a build
- To do this, click the ```Add build step``` drop-down, and select ```Execute shell```


- Bullet list
    - Nested bullet
- Sub-nested bullet etc
- Bullet list item 2



Results will be automatically pushed to PhenoMeNal docker registry and will be available instantly for pulling / download

# How to add your software tool to Jenkins
step-by-step instructions
Important project configuration parameters in Jenkins (with screenshots!)
