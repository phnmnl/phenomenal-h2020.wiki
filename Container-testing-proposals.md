# Unit-testing like (individual container testing)

## Quickstart

For the different proposals, keep reading this document. Implementation guides for some of these proposals are [here](Container-testing-guides). 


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

# Deprecated proposals

Here are the [deprecated proposals](deprecated-proposals).

# Integration testing (multiple containers working together)
