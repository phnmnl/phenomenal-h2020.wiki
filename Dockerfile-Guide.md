Besides reading the [Docker best practices for writing a Dockerfile](https://docs.docker.com/engine/userguide/eng-image/dockerfile_best-practices/) we recommend the following minimum:

## From and Maintainer

```
FROM ubuntu:16.04

MAINTAINER PhenoMeNal-H2020 Project ( phenomenal-h2020-users@googlegroups.com )
```

- If possible, try to use ubuntu:16.04 as the base image. If this doesn't work, use what works. 
- Set the maintainer as advised and add your email to that Google group, so that it someone contacts us regarding the container, you can answer.

## Reduce image size by multiple-line runs.

```
RUN apt-get update && apt-get install -y --no-install-recommends r-base r-base-dev \
                              libcurl4-openssl-dev libssl-dev git && \
    echo 'options("repos"="http://cran.rstudio.com", download.file.method = "libcurl")' >> /etc/R/Rprofile.site && \
    R -e "install.packages(c('doSNOW','plotrix','devtools','getopt','optparse'))" && \
    R -e "library(devtools); install_github('jianlianggao/batman/batman',ref='c02ac5cf9206373d2dde1b8e12548964f8379627'); remove.packages('devtools')" && \
    apt-get purge -y r-base-dev git libcurl4-openssl-dev libssl-dev && \
    apt-get -y clean && apt-get -y autoremove && rm -rf /var/lib/{cache,log}/ /tmp/* /var/tmp/*
```

While this reduces readability, it also reduces massively the size of the resulting image. The idea is that you only install packages that you need, but also for the time that you need them. So, if for instance you need some package to be able to compile something on installation, but then that is no longer needed afterwards on for runtime, then this approach avoids that that package adds any weight to your image. In this example, we need `git` and `r-base-dev` (and their dependencies) to install a package, but not for running later on. If the installation `apt-get install ...` and removal `apt-get purge ...` would be on separate `RUN` statements, then the image won't reclaim the space of these packages and their dependencies.

## Don'ts

- Do not upgrade the base image, that is to be done by the maintainer of the image: don't do `apt-get upgrade` or `apt-get dist-upgrade`. This is a docker best practice (not to do upgrades of the base image).






