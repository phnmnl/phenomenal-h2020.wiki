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
    - For any reasons, if errors occur when you click ```save``` or ```apply``` in the ```configure global security``` page. You will be redirected to a login page. Oops, you don’t know the username and password. You can’t login. You need to reset Jenkins by running the command ``` sudo nano /var/lib/jenkins/config.xml``` and changing ``` <useSecurity>true</useSecurity> ``` to ``` <useSecurity>false</useSecurity> ```. After saved, you need to restart jenkins service by running:  sudo service jenkins restart Then you will be able to redo jenkins security settings.
    - In the ```configure global security``` setting page, if you want to use ```Unix user/group database``` as ```security realm```, you need to add user ```jenkins``` to ```shadow``` group by the command: ```sudo usermod -a -G shadow jenkins```
- If all goes well, you will be greeted by the “Customize Jenkins” page .. feel free to close it!

- On the Jenkins landing page, click the ```Manage Jenkins``` link, and then the ```Manage Plugins``` link. Switch to the ```Available``` tab, and search for the ```GitHub Plugin```. Click the ```Install``` checkbox, and then the ```Download now and install after restart button```.
- This will initiate the install sequence. The ```GitHub plugin``` has several dependencies, so multiple plugins will be installed. At the bottom of the page, check the ```Restart Jenkins when installation is complete``` and make sure no jobs are running - this will prompt Jenkins to restart once the installations are complete.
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

- Now, let's go back to Jenkins as it has restarted and let's add our project. Click the ```New Item``` button. Use ```hello-world-jenkins``` for the item name, choose ```Build a free-style software project```, and click ```OK```.
- Now you should be on the project's settings page
- Feel free to add some project description
- Add your project's GitHub URL to the GitHub project box:	
``` https://github.com/<your-github-name>/JavaHelloWorld/ ```

- After that, from ``` Source Code Management ``` choose the ``` Git ``` option
- New fields will appear, add the URL to our GitHub project repo to the Repository URL field (don't worry about the credentials):
``` https://github.com/<your-github-name>/JavaHelloWorlds.git ```

- From the check boxes below this, you need to tick ```Build when a change is pushed to GitHub```
- By doing this, our project will build each time we push to our GitHub repository.
- Always bear in mind, we need to tell Jenkins what to do when it runs a build
- To do this, click the ```Add build step``` drop-down, and select ```Execute shell```

- This will make a Command dialogue available, and what we put in this dialogue will be run when a build initiates. Add the following to it:
```javac HelloWorld.java```
```java HelloWorld```

- Click ```Save```

- Now go to your GitHub repository ```https://github.com/<your-github-name>/JavaHelloWorld/```
and click ```Settings```
- Click the ```Webhooks & Services``` tab, and then the ```Add service``` drop-down
- Select the Jenkins (GitHub plugin) service
- Add the following as the Jenkins hook url (the xxx.xxx.xxx.xxx should be your Jenkins servers IP address):
	``` http://xxx.xxx.xxx.xxx:8080/github-webhook/ ```

-Click ```Add``` service
- Your project is now ready

- Edit the java class by adding something to:
```System.out.println("Hello World .. Jenkins is here!"); ```

- Save the change and commit it (you can do this your web-browser of course):
- Now push your changes to GitHub and KEEP your eye on Jenkins
- Almost instantly you should see that a new job has been started for your hello-world-jenkins project in Jenkins
- Congrats .. your continuous integration works!
- On Jenkins’ main page, you'll see a list your projects (currently it has only one project) and there is a column called ```Last Success``` .. the name is self-explanatory .. and it displays build numbers
- Click on any number to see more details about this build
- You can view the output by clicking on ```Console Output```
- BTW, you can actually build manually by clicking the “Schedule a build” button next you your project on Jenkins’ main page (clock and green play symbols) 



## How to add Dockerfile from github ##
- To Install Docker, use:
``` sudo apt install docker.io ```

- Add the user to the docker group
- Add the docker group if it doesn't already exist:
 ```sudo groupadd docker```

- Add the connected user ```${USER}``` to the docker group:
    ```sudo gpasswd -a ${USER} docker```

- Restart the Docker daemon:
 ```sudo service docker restart```

- Either do a ```newgrp docker``` or log out/in to activate the changes to groups.


- In your Ubuntu terminal create a directory ```JavaHelloWorld``` and cd into it
- Make sure you have the HelloWorld.java file in this directory
- Create a file and name it ```Dockerfile```
- Add the following to the Dockerfile:
```
FROM java
MAINTAINER Noureddin Sadawi, noureddin@somemail.com

ADD HelloWorld.java /
ENTRYPOINT ["javac","HelloWorld.java"]
```
- This will instruct docker to use the java base image, register you as a maintainer
- It will add the HelloWorld.java to Docker's root directory
- And it will run: javac HelloWorld.java as soon as the docker image is run!
- Now the HelloWorld.class file will be in your docker image's root directory.
(More exciting and interesting things can be done with docker and I am only giving a very very basic intro here!)

- Build your docker image with:
``` docker build -t javahelloworld . ```
- Yeah, that dot needs to be there!

- Run it with:
``` docker run -it javahelloworld ```

- Congrats .. you've built and run a simple docker image
- Now add the Dockerfile and HelloWorld.java to github
- Create a new free style Jenkins project (see previous steps) and provide the git repository as we did before.
- The following steps are adapted from: ```https://github.com/phnmnl/workflow-demo```
- Check ```Build when a change is pushed to GitHub```

- Click on ```Add build step```, choose ```Execute Docker command```, and select the ```Create/build image``` command
- Add the ```Build context folder```, that is the folder where the Docker context is saved
- Setting this field to ```$WORKSPACE``` is enough if you saved the Docker context in the root of your github repository
- If you saved the Docker context in a different folder, you need to specify the path to it (e.g. ```$WORKSPACE/context```)
- It is also very important to name the ```Tag of the resulting docker image``` properly. In fact, to successfully push to DockerHub, the tag will have to be in the form: ```<dockerhub-user>/servicename```
- To push the resulting image to GitHub, add another build step, but this time select the ```Push image```
- Then, specify the ```Name of the image to push```, that is dockerhub-user/servicename, and the ```Docker registry URL: https://index.docker.io/v1/```
- You need to provide the credentials for the dockerhub-user that you specified
- In order to do that click on ```Add```, next to ```Registry credentials```, fill up the form that will show up, and finally select the credentials that you just created. 





Results will be automatically pushed to PhenoMeNal docker registry and will be available instantly for pulling / download

# How to add your software tool to Jenkins
step-by-step instructions
Important project configuration parameters in Jenkins (with screenshots!)
