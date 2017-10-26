# Adding the tool to `tool_conf.xml`

This decides where the tool is shown in the left sidebar where all Galaxy tools are shown. You need to pick the correct location in terms of `<section>...</section>`, or add a new section if needed. As an example for the same tool used above, it was added within the Fluxomics section:

```
<section name="Fluxomics" id="pheno-fluxomics">
  <tool file="phenomenal/fluxomics/ramid/ramid.xml"/>
...
```

Note that `<tool file="..."/>` points to the path for the tool wrapper, within the Galaxy tools folder.

# New scheme with CPU/Memory usage limitation per tool

Besides the previous step, the following are needed to make use of memory and CPU limitation for scheduled jobs. This works with builds of our Galaxy container from build [111](http://phenomenal-h2020.eu/jenkins/job/container-galaxy-k8s-runtime/111/) and on. The last number of the tag reflects the build.

## Add tool to container mapping

**If your tool existed in the previous scheme that didn't consider resources, it might be already added here, search by id the in the file mentioned below.**

Within the `config/phenomenal_tools2container.yaml` yaml file you need to add the association of the tool to the container that it should be used to run it. In this yaml file, more than one tool can be assigned to the same container (for instance, many XCMS Galaxy tools will probably use the same XCMS container). Either add a new entry (if the desired container is not available) 

```yaml
...
- tools_id:
   - my-tool-id
  docker_repo_override: container-registry.phenomenal-h2020.eu
  docker_owner_override: phnmnl
  docker_image_override: my-tool-id-container
  docker_tag_override: v0.4_cv0.3.11
  max_pod_retrials: 3
...
```

or add your tool id to an existing container definition if it applies:

```yaml
...
- tools_id:
   - other-tool-id, my-tool-id
  docker_repo_override: container-registry.phenomenal-h2020.eu
  docker_owner_override: phnmnl
  docker_image_override: many-tools-container
  docker_tag_override: v0.4_cv0.3.11
  max_pod_retrials: 3
...
```


## Add the tool to `job_conf.xml`

In order for the tool to be operational and make use of the Galaxy-Kubernetes ability to constrain the execution in terms of maximum amount of CPU/memory being used, the setup for adding the tool is as follows on the `job_conf.xml` file.

1.- Decide the resource allocation size/category that you want to use. This should come from your knowledge on how much CPU and memory are required for a standard run of the tool, which could of course change from dataset to dataset depending on how is the approach of your tool when dealing with data (for example, are files read sequentially, with a smaller memory and more constant fingerprint, or is the whole input file read at once, requiring more memory as the file grows). However, also considering that requiring too much memory or CPU might delay (or even make impossible) the execution of a tool depending on how busy the Kubernetes cluster is, or how big the cluster is in hardware terms. As a general advice, try to decide on memory and CPU size that it is only slightly larger than minimally needed for an adequate execution. Users will have the ability to change CPU and memory usage in the interface if needed, but ideally, that should be avoided. Currently, we have the following flavours of resource allocation:

| Category | CPU Request | CPU Limit | RAM Request | RAM Limit | 
| -------- | ----------- | --------- | ----------- | --------- |
| tiny     | 0.1         | 0.5       | 300 MB      | 600 MB    |
| small    | 0.4         | 0.8       | 500 MB      | 900 MB    |
| medium   | 0.7         | 2         | 800 MB      | 2 GB      |
| large    | 1.5         | 4         | 1.8 GB      | 5 GB      |
| xlarge   | 4           | 8         | 8 GB        | 16 GB     |

To understand how CPU/Memory requests and limits work, you can read [the Kubernetes documentation of the topic](https://kubernetes.io/docs/concepts/configuration/manage-compute-resources-container/#resource-requests-and-limits-of-pod-and-container). In a nutshell, the request part is considered at node allocation time (so if your tool requests 500 MB RAM, it will only be assigned to nodes that have at least that amount of available memory not compromised to other jobs), and the limit used to constrain the job (so if a limit of 2 vCPUs is used, then the process will be throttled to only use that amount of CPU, potentially to be killed if trespassing; CPU throttling normally works well, memory throttling sometimes fails depending on where you run).

2.- Add the line to assign the tool a dynamic destination bound to a resource usage category

So, for a tool that you want to allocate to the `small` category, you would write in the `job_conf.xml` file the following line inside the `<tools>...</tools>` section:

```
<tool id="my-tool-id" destination="dynamic-k8s-small" resources="all"/>
```

Where the key parts are the tool_id to match what is in the id defined in the tool's XML wrapper, and the destination name. If for a change, you would need to assign the tool to a large resource category, such as `medium`, then the value for destination would be `dynamic-k8s-medium`. Please note that any other `<tool id="my-tool-id"../>` for the same `tool-id` need to be removed/replaced by the one being inserted. 

## Deprecated: original scheme

These are the indications for adding tools to the job_conf file valid until the Bucetin release 17.08. Past that date, the newer implementation explained above should be used. This approach is now deprecated and left here only for reference.

There are two pieces that are added to the file `job_conf.xml` residing on `config/` on the [container-galaxy-k8s-runtime](https://github.com/phnmnl/container-galaxy-k8s-runtime) setup:

1.- container destination: this is the container where the tool wrapped expects to run, to be added within the `<destinations>...</destinations>` place holder.

An example of this would be, for a tool called ramid using a container named `container-registry.phenomenal-h2020.eu/phnmnl/ramid:latest`:

```
<destination id="ramid-container" runner="k8s">
   <param id="docker_repo_override">container-registry.phenomenal-h2020.eu</param>
   <param id="docker_owner_override">phnmnl</param>
   <param id="docker_image_override">ramid</param>
   <param id="docker_tag_override">latest</param>
   <param id="max_pod_retrials">3</param>
   <param id="docker_enabled">true</param>
</destination>
```

2.- tool to destination binding: this matches the tool, through its ID, to the previously added container.

An example for the same ramid tool would be (within the `<tools>...</tools>` placeholder):

```
<tool id="ramid" destination="ramid-container"/>
```
