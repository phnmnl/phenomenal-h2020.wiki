# Adding the tool to `job_conf.xml`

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

# Adding the tool to `tool_conf.xml`

This decides where the tool is shown in the left sidebar where all Galaxy tools are shown. You need to pick the correct location in terms of `<section>...</section>`, or add a new section if needed. As an example for the same tool used above, it was added within the Fluxomics section:

```
<section name="Fluxomics" id="pheno-fluxomics">
  <tool file="phenomenal/fluxomics/ramid/ramid.xml"/>
...
```

Note that `<tool file="..."/>` points to the path for the tool wrapper, within the Galaxy tools folder.
