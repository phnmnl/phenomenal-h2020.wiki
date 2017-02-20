As you are aware at this point, at PhenoMeNal we have a versioning strategy for containers, which requires setting certain labels with the tool and the container version, and the usage of certain branches on the PhenoMeNal GitHub repo for the container. These are explained in the [Dockerfile creation guide](Dockerfile-Guide). 

In order to do a release of the tool's container that you're maintaining, what you need is simply to merge the current status of the develop branch to the master branch (don't do this yet!). Our CI will then builds the new state available on the master branch, and will tag the new docker image with a release tag that uses the current version. This allows us to discriminate between development builds (stemming from the develop branch, with a `dev_` prefix on the docker image tag) and release/production builds (stemming from the master branch, with no `dev_` prefix). In PhenoMeNal we use develop branch for everyday work/coding (and hopefully feature branches that merge to develop) and master for release versions of the containers.

## Pre-requisites for making a release

* The container needs to be tested to work with data correctly. This means a job [here](http://phenomenal-h2020.eu/jenkins/view/Container%20data%20tests/) configured to run the `runTest1.sh` or equivalent script that you provisioned in your container. This Jenkins jobs shouldn't be failing.
* The container needs to work with Galaxy or another workflow runtime environment that we support.
* If the tool is part of a workflow, then this should have been tested, at least manually, in that workflow setting.
* Needless to say, the container needs to be adequately versioned, compliant with the (Dockerfile creation guide)[Dockerfile-Guide]. But if you are at this point, this is probably the case.
  * This compliancy means that the git repo has a `master` and a `develop` branch.


## Making the release

There are basically two ways of making a release (the merge develop to master operation):

* Make a `git flow` release: this is the recommended way, as it will handle the branching pattern for you and create useful tags for later reference.
* Manually merge to master: alternative if you don't want to use git flow, but it might require more manual steps and making sure that develop is completely ready for merging.

For both cases, make sure that your local git repo is up-to-date with the remote repository at GitHub, both at the master and develop branches. You can make sure that this is the case by changing to each branch and running a `git pull` command.

### Git flow based release

The git flow release process is nicely explained diagrammatically [here](http://danielkummer.github.io/git-flow-cheatsheet/#release). It can be done both through command line calls to `git flow` or through many git GUI clients, such as Atlassian SourceTree and Git Kraken among many others. Basically the idea is that you start a release 

```
git flow release start <release-name>
```

this creates a new `release/<release-name>` branch. As `<release-name>` you should use the current version tag for your container, which will look as an example, like `c0.4.3_cv1.2`, where we omit the patch number for the container version (the third number after `_cv`) as this varies when we commit. You make then any necessary adjustments there (make sure that README.md and container version labels are in sync with the version numbers, make sure that the galaxy wrapper has the correct version on it, etc), commit those changes to that branch, and then finish the release with:

```
git flow release finish <release-name>
```

This will trigger a merge from the release branch to master, master will be tagged with the `<release-name>` and the same merge from release will be done to the develop branch. As you push the changes to master on GitHub

```
git checkout master
git push
git checkout develop
git push
```

the CI server will build a new version from the master branch, with an appropiate tag. 

On Atlassian SourceTree, this process can be triggered by using the menus on the GUI:
* Repository -> Git flow / Hg flow -> Start release
* Make any changes, commit, and then to finish
* Repository -> Git flow / Hg flow -> Finish release
  * GUI might ask if you want to delete the the release branch (say no) and if you want to push straight away (choose no as well). This is to simplify matters if something in the process doesn't go well (such as merge conflicts with master).
* Push both master and develop branches.

### Manually

Supposing that you're standing on the develop branch:

* Make any changes needed in terms of version numbers, make sure that README.md and labels in dockerfile file are in sync, etc. Commit those changes locally to develop.
* Make the merge to master and push changes: 

```
git checkout master
git merge --no-ff develop
git tag -a <release-name>
git push
git checkout develop
git push
```

Note that on the above commands, we are not using a transitory release branch. You could as well use a transitory `release/<release-name>` branch on this manual approach, but you would need to adapt the steps above to merge from that branch, merge from that branch to develop as well, and push both develop and master and delete that feature branch if desired.
