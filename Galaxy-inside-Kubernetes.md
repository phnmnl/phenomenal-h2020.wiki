# Running Galaxy inside Kubernetes

In this installation, the Galaxy server runs as a Kubernetes Pod (controlled by a Replication Controller) inside Kubernetes, and uses the Service Account to communicate to the master nodes to send jobs to run. This simplifies greatly the installation of Galaxy as compared to the other schema, as in this case Galaxy runs inside a container and we only need to specify this the cluster.

## Access to filesystem

Given that Jobs in Galaxy will be run as containers within the same Kubernetes cluster, we need a filesystem access that looks the same for all pods running jobs, and the same for the Pod running the Galaxy server. For this we create a Persistent Volume Claim (PVC) that makes use of an existing Persistent Volume (in this case, we don't care how that was generated, as long as it exists). The PVC is created using the following yaml file:
