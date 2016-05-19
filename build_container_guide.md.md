# Building Docker containers for PhenoMeNal

PhenoMeNal aims to isolate bioinformatics tools as micro services through the use of [Docker](https://www.docker.com/) containers. If you haven't used Docker containers in the past, the official [Docker guide](https://docs.docker.com/engine/userguide/) is an excellent starting point.

A Dockerfile aims to capture all the necessary steps to provision a starting Linux distribution with all the dependencies and configuration needed to run a software of choice. An example Dockerfile is:
```dockerfile
FROM ubuntu:14.04
MAINTAINER Payam Emami, payam.emami@medsci.uu.se
RUN apt-get update && apt-get install --yes openms
ENTRYPOINT ["FeatureLinkerLabeled"]
```
This portrays the ability to embed code easily on these markdown documents.

Once you have gained practice with writing Dockerfiles, the main way of defining of a Docker image, you should consider some best practices to improve your Dockerfiles and, consequently, Docker images. The official [Docker Best Practices](https://docs.docker.com/engine/userguide/eng-image/dockerfile_best-practices/) is an excellent resource to read.