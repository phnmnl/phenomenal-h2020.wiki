# Unit-testing like (individual container testing)

## Quickstart

For the different proposals, keep reading this document. Implementation guides for some of these proposals are [here](Container-testing-guides). 

## Proposal 1: FROM tool_image (build based)

Tests are written in subsequent Dockerfiles that start `FROM tool_image`, which is the original image for the tool. Each subsequent Dockerfile contains all the necessary arrangements (additional testing dependencies, pull data, run commands, possibly compare with expected output, or simple call a defined test suite). Testing is done when you do `docker build -t tool_test1 Dockerfile.test1`, image is deleted upon test completion, CI reports success or failure per test, including build log. Tests are triggered when the docker image building & pushing is successful at the CI, on the “latest” image, as a chained job.

### Example

Consider a docker image built and tagged as:

```bash
docker build -t container-registry.phenomenal-h2020.eu/phnmnl/myapp .
docker push container-registry.phenomenal-h2020.eu/phnmnl/myapp
```

Then we would have a second image for test 1:

```docker
FROM container-registry.phenomenal-h2020.eu/phnmnl/myapp:latest
MAINTAINER PhenoMeNal-H2020 Project ( phenomenal-h2020-users@googlegroups.com )

# We get the data
RUN wget http://url/to/my/data.test1.tar.gz
# We run the test command
RUN exec_myapp -i data.test1.tar.gz
```

A real example of this is available at the [midcor testing job](http://phenomenal-h2020.eu/jenkins/view/Tests/job/test-midcor-t1t1/) on the PhenoMeNal Jenkins. Container for that test is available [here](https://github.com/phnmnl/container-test-midcor/tree/develop).

### Pros
- The `tool_image` only keeps  whatever is necessary for the tool and is not augmented in size by any testing dependencies/data.
- You could have even one separate container per unit test if wanted.
- These tests can be naturally chained in any hierarchical way within the CI (although if this hierarchy gets very complicated, this becomes an issue).
- One Test, one Jenkins jobs (so you can make it very granular).

### Cons
- You have one or more additional dockerfiles per tool.
- Test dependency hierarchy could become complicated and require a CI plugin on its own.
- Since these are build processes and not run processes, is difficult to outsource them to a container orchestrator (as you probably want to outsource these builds to some sort of cluster, because they might entails some heavy computation in some cases)

## Proposal 2: Multiple CMDs on a single Dockerfile (build based)

I found very recently as well that you could use several `CMD` lines in the dockerfile, and then when it is built, it generates separate images at once (so the first one is the "production" one, and all the subsequents ones are tests). See details [here](http://blog.terranillius.com/post/docker_testing/), on the comment by Dimitri Toubelis from Alkeron Multimedia. He proposes something like:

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

# main app command
CMD ["run.sh", "<app arguments="">"]

#--- add tests after this line ---

# install packages required to run tests   
RUN apt-get update && apt-get install -y \
           "<test tools=""> and <dependencies>"    \     # add testing tools and required packages
           && rm -rf /var/lib/apt/lists/*

COPY tests tests
COPY test.sh test.sh
VOLUME "/var/tests/results"

# main test command
CMD ["test.sh", "<test arguments="">"]
``` 

### Pros
- This avoids having more than a Dockerfile per tool.
- The `tool_image` only keeps  whatever is necessary for the tool and is not augmented in size by any testing dependencies/data.
- You could have even one separate container per unit test if wanted.

### Cons
- It might complicate things at the CI level as you need to recognise the different images being created and tag them.
- What happens when the first test fails? probably build process stops there and no other tests are not run.
- Lose granularity of the tests probably, as the CI will see them as a single entity.

## Proposal 3: Run tests as container orchestrator jobs (run based)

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

## Proposal 4: Mixed build-run tests

This would entail a combination of (proposals 1 or 2) and proposal 3. It means, generate a separate Docker image for the test (through its own Dockerfile, based on the proposal 1; provision data and dependencies), yet execute the test commands itself as a run in the container orchestration.

### Pros
- Can be naturally outsourced to the container orchestrator for heavy computation.
- The `tool_image` only keeps  whatever is necessary for the tool and is not augmented in size by any testing dependencies/data.
- You could have even one separate container per unit test if wanted.

### Cons
- You have one or more additional dockerfiles per tool.
- Test dependency hierarchy could become complicated and require a CI plugin on its own.
- Might require additional effort to add as a job in the CI, specially since we have now both build and run jobs chained.

## Proposal 5: Separate run-tests

We only have one Dockerfile without any test environment and test data. Thus, we build the docker containers as we would without testing. **However, in github we create a test.sh script alongside where the Dockerfile is located.** The test.sh script contains all the commands needed for running the tests from within the docker. Needed input and output files are supplied via the `-v` at the commandline when starting the docker alongside the test.sh script which is executed instead of the `CMD`. For testing, the docker is started with a custom but formalized command.

### Example
`docker run -v phnmnl-test:/test-in:ro -v /tmp/phnmnl-test:/test-out:rw -ti phnmnl/msconvert test.sh`

test.sh
```
#!/bin/sh
msconvert -i /test-in/raw-file.bruker -o /test-out/output.mzml --mzml
if [[ $(cat /test-in/raw-file.check.mzml) != $(cat /test-out/output.mzml) ]]; then
    echo "test failed"
    exit 1
else
    echo "test ok"
fi
```

### Pros
- We only have one Dockerfile which does not need any modifications.
- We could have separate test1.sh and test2.sh files for different types of tests.
- We could easily have different tests for integration testing.
- Different test1.sh and test2.sh could be run in parallel.

### Cons
- The docker is being started with a rather lengthy command which could be hard to handle with CI.
- The volumes have to be managed somehow (where are the test-data located and how do we get them to the docker?).

# Deprecated proposals

Here are the [deprecated proposals](deprecated-proposals).

# Integration testing (multiple containers working together)
