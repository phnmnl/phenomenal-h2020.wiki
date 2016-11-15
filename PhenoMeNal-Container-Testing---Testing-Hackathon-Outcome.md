# Testing Hackathon

During 15 and 16 of November 2016, the PhenoMeNal consortium held the first container testing hackathon at EMBL-EBI in Cambridge. During this meeting we discussed how to test our container and how to implement that testing. Here we document the final agreement reached within the consortium for testing.

## Quickstart

For the different proposals, keep reading this document. Implementation guides for some of these proposals are [here](Testing-Guide-Proposal-3). 

# Testing specification

We recommend to have to levels of testing; a first lightweight test that happens after the container being built and before is being pushed to the docker registry, and a second set of more CPU/IO intensive tests that run on the container orchestrator (or wherever other infrastructures would consider relevant) after the image has been pushed to the registry.

## Lightweight tests before container push

Right after building the container, we propose to execute simple tests, like for instance check that the binary is available, can be executed, and/or that running it without arguments doesn't produce an error code. All the binaries required for testing should be specified on a yaml file, which the jenkins jobs will aim to execute using the container. An example of this can be see on the [lcmsmatching job](http://phenomenal-h2020.eu/jenkins/job/container-lcmsmatching/) in the PhenoMeNal Jenkins.

Once this test is successful, we push the image to the docker registry, and proceed with the second test on the container orchestrator.

## Run tests as container orchestrator jobs (run based)

For the detailed guide go [here](Testing-Guide-Proposal-3).

Create tests as container orchestrator runs, using the ability of the container orchestrator to treat the container as an environment (hence, you can run multiple commands). Based on the idea of proposal 5, we inject the testing logic into the original container (but this is not executed when building, hence doesn't increase the size of the container) as bash scripts.

```
FROM ubuntu:16.04
MAINTAINER PhenoMeNal-H2020 Project ( phenomenal-h2020-users@googlegroups.com )

# install packages required to run app
RUN apt-get update && apt-get install -y \
    "<app runtime=""> and <dependencies>" \  # add app runtime and required packages
    && rm -rf /var/lib/apt/lists/*

# copy app files
COPY app app
COPY run.sh run.sh

# copy test logic
ADD runTest1.sh /usr/local/bin/runTest1.sh
RUN chmod +x /usr/local/bin/runTest1.sh
ADD runTest1.sh /usr/local/bin/runTest2.sh
RUN chmod +x /usr/local/bin/runTest2.sh

# main app entrypoint
...
```

Then after this has been built and pushed to the docker registry, it can be run in the container orchestrator executing the `runTest1.sh` and `runTest2.sh`, possibly through separate Jenkins jobs for granularity.
![testing-containers-in-the-orchestrator](images/testing-guide/testing-in-k8s.png)

### Pros
- Can be naturally outsourced to the container orchestrator for heavy computation.
- It tests the container very much in the same context that it should see on a production environment (being pulled from a registry, run inside the container orchestration, receiving a command and possibly mounting volumes if needed).
- Doesn't require extra Dockefile (as in the build based cases) nor repos.

### Cons
- Might require additional effort to add as a job in the CI.

# Deprecated proposals

Here are the [deprecated proposals](deprecated-proposals).

# Integration testing (multiple containers working together)
