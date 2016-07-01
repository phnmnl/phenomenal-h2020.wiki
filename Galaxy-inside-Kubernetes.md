# DISCLAIMER: haven't added yet the dockerfile to jenkins, as this is done I will update the docker container name and this should work. Will remove this notice then.

# Running Galaxy inside Kubernetes

In this installation, the Galaxy server runs as a Kubernetes Pod (controlled by a Replication Controller) inside Kubernetes, and uses the Service Account to communicate to the master nodes to send jobs to run. This simplifies greatly the installation of Galaxy as compared to the other schema, as in this case Galaxy runs inside a container and we only need to specify this the cluster.

Given that the PVC has already been created, the only necessary thing to do is to create a Service (for access) and Replication Controller that invokes the desired Galaxy docker image previously configured to run inside Kubernetes. The service looks like this:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: galaxy-svc-k8s
  labels:
    app: galaxy-k8s
spec:
  type: NodePort
  ports:
   - 
     port: 8080
  selector:
    app: galaxy-k8s
```

Put this in a file named `galaxy-k8s-service.yaml` and issue `kubectl create -f galaxy-k8s-service.yaml`

And the Replication Controller:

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
      nodeSelector:
        node: worker1
      containers:
      - name: galaxy-k8s
        image: phnmnl/galaxy-k8s
        imagePullPolicy: IfNotPresent
        ports:
          - containerPort: 8080
        volumeMounts:
          - mountPath: "/opt/galaxy-data"
            name: galaxy-pvc
      volumes:
        - name: galaxy-pvc
          persistentVolumeClaim:
              claimName: galaxy-pvc
```

again, save this file as `galaxy-k8s-rc.yaml` and execute `kubectl create -f galaxy-k8s-rc.yaml`.

# TL;DR

Copy paste this:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: galaxy-svc-k8s
  labels:
    app: galaxy-k8s
spec:
  type: NodePort
  ports:
   - 
     port: 8080
  selector:
    app: galaxy-k8s
--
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
      nodeSelector:
        node: worker1
      containers:
      - name: galaxy-k8s
        image: phnmnl/galaxy-k8s
        imagePullPolicy: IfNotPresent
        ports:
          - containerPort: 8080
        volumeMounts:
          - mountPath: "/opt/galaxy-data"
            name: galaxy-pvc
      volumes:
        - name: galaxy-pvc
          persistentVolumeClaim:
              claimName: galaxy-pvc
```
into a file called `galaxy-k8s-sv-rc.yaml` and execute `kubectl create -f galaxy-k8s-sv-rc.yaml`. A message will indicate on which port of any of the node's IPs you can access Galaxy.


