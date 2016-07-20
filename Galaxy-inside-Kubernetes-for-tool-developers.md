The following setup will allow developers to run Galaxy inside Kubernetes, but injecting into it key files/folders that a developer might want to change:
* Galaxy `config/config.ini`: general Galaxy settings configurations.
* Galaxy `config/job_conf.xml`: where tools need to be associated to the Kubernetes runner. 
* Galaxy `config/tool_conf.xml`: where tools order in the sidebar of galaxy is decided. Paths need to be coherent what what is used in the following option.
* Galaxy `tools/phenomenal`: folder where we will add tools (the developer can populate this as desired, but needs to be coherent with `config/job_conf.xml`).

Provided that the Persistent Volume, Persistent Volume Claim and the service have been created, we can take the following `.yaml` template file for the replication controller:
```yaml
apiVersion: v1
kind: ReplicationController
metadata:
  name: galaxy-k8s 
spec:
  replicas: 1
  template:
    metadata:
      labels:
         app: galaxy-k8s
    spec:
      containers:
      - name: galaxy-k8s
        image: docker-registry.phenomenal-h2020.eu/phnmnl/galaxy-k8s-runtime
        ports:
          - containerPort: 8080
        volumeMounts:
          - mountPath: "/opt/galaxy_data"
            name: galaxy-pvc
          - mountPath: "/galaxy/config/galaxy.ini"
            name: galaxy-ini-file
          - mountPath: "/galaxy/config/job_conf.xml"
            name: galaxy-job-conf 
          - mountPath: "/galaxy/config/tool_conf.xml"
            name: galaxy-tool-conf
          - mountPath: "/galaxy/tools/phenomenal"
            name: phenomenal-tools 
      volumes:
        - name: galaxy-pvc
          persistentVolumeClaim:
              claimName: galaxy-pvc
        - name: galaxy-ini-file
          hostPath:
            path: [PATHTODEVFILES]/config/galaxy.ini
        - name: galaxy-job-conf
          hostPath:
            path: [PATHTODEVFILES]/config/job_conf.xml
        - name: galaxy-tool-conf
          hostPath:
            path: [PATHTODEVFILES]/config/tool_conf.xml
        - name: phenomenal-tools
          hostPath:
            path: [PATHTODEVFILES]/tools/phenomenal
```

and replace all the `[PATHTODEVFILES]` with the path which would allow us to reach the `config/galaxy.ini`, `config/job_conf.xml`, `config/tool_conf.xml` and the `tools/phenomenal` folder.
