# Download requirements

Open the PowerShell.

Download `kubectl` from [here](https://storage.googleapis.com/kubernetes-release/release/v1.3.1/bin/windows/amd64/kubectl.exe).

```
wget https://storage.googleapis.com/kubernetes-release/release/v1.3.1/bin/windows/amd64/kubectl.exe -OutFile kubectl.exe
```

Download `mini-kube`.

Please install a recent version of VirtualBox for Windows.

# Run mini-kube and deploy galaxy runtime

If you already have VirtualBox (otherwise, please install it, it might be good to have a recent version, so you might want to update yours), start mini-kube (standing on the same directory where the executable is):

```
.\minikube-windows-amd64.exe start
```

Check that you can access the cluster

```
.\kubectl.exe cluster-info
```

if you get an error, or don't see something like this
```
Kubernetes master is running at...
```
then set the the `$KUBECONFIG` environment variable by issuing

```
$env:KUBECONFIG = "C:\Users\<your_username\.kube\config
```
which should have been created by `mini-kube`. Try the `cluster-info` command again to check that you can get to it. 

## Deploy Galaxy with PhenoMeNal tools

Follow [this tutorial](Galaxy inside Kubernetes), keeping in mind that when the tutorial says `kubectl` you might need to write `.\kubectl.exe`. Always stay in the same directory where the executables where downloaded, or othwerwise add them to your windows `$Path`.


