This page describes how to build and deploy Corda 5 to a local Kubernetes cluster for the purposes of Corda development.

# Create a Kubernetes cluster

To create a cluster, do one of the following:
* macOS and Windows users — [follow the installation for Docker Desktop](#install-and-configure-Docker-Desktop-\(macOs-and-Windows\)). 
* Linux users — [follow the installation for minikube](#install-minikube-\(Linux\)). 

## Install and configure Docker Desktop (macOS and Windows)

1. Install Docker Desktop.
   * [macOS](https://docs.docker.com/desktop/mac/install/)
   * [Windows](https://docs.docker.com/desktop/windows/install/)
2. [Enable Kubernetes](https://docs.docker.com/desktop/kubernetes/#enable-kubernetes) in Preferences.
3. It is recommended to configure your Kubernetes cluster with at least 6 CPU and 8 GB RAM.
   * For macOS, configure the [resources](https://docs.docker.com/desktop/mac/#resources) in the Docker Desktop Preferences.
   * For Windows, the WSL settings are controlled in [.wslconfig](https://docs.microsoft.com/en-us/windows/wsl/wsl-config#example-wslconfig-file) file.

## Install minikube (Linux) 

1. Install [minikube](https://minikube.sigs.k8s.io/docs/start/)
2. Start minikube with 8 GB memory and 6 CPUs:
    ```bash
    minikube start --memory 8000 --cpus 6
    ```
3. You may additionally want to add (and/or check you haven’t already aliased kubectl):
    ```
    alias kubectl="minikube kubectl --"
    ```

# Setup for Helm installation

## Install Helm

If you don’t have it already, [install](https://helm.sh/docs/intro/install/) the Helm CLI.

## Create a Kubernetes namespace

If you have multiple Kubernetes clusters, ensure that you are targeting the correct context. You can list contexts you have defined with:

```
kubectl config get-contexts
```

The current context is marked with an asterisk. You can switch context, for example:

```
kubectl config use-context docker-desktop
```

If you are using Docker Desktop, you can also switch context via the Kubernetes sub-menu.

Create a namespace to contain your Corda deployment:

```
kubectl create namespace corda
```

The commands that follow all explicitly specify the namespace to use but you can save yourself some typing by switching the Kubernetes context to use the newly created namespace:

```
kubectl config set-context --current --namespace=corda
```

Install the [kubectx and kubens](https://github.com/ahmetb/kubectx) tools for an easy way to switch context and namespace from the command line.

# Install Corda pre-requisites

Corda requires a PostgreSQL and Kafka instance as pre-requisites. One option to obtain these in a non-production environment is via the umbrella Helm chart in the `corda/corda-dev-helm` GitHub repository. Clone the repository and change to that directory. Then execute the following commands:

Bash:

```
helm repo add bitnami https://charts.bitnami.com/bitnami
helm dependency build charts/corda-dev
helm upgrade --install prereqs -n corda \
  charts/corda-dev \
  --set kafka.replicaCount=1,kafka.zookeeper.replicaCount=1 \
  --render-subchart-notes \
  --timeout 10m \
  --wait 
```

PowerShell:

```
helm repo add bitnami https://charts.bitnami.com/bitnami
helm dependency build charts/corda-dev
helm upgrade --install prereqs -n corda `
  charts/corda-dev `
  --set kafka.replicaCount=1,kafka.zookeeper.replicaCount=1 `
  --render-subchart-notes `
  --timeout 10m `
  --wait
```

The `helm repo add` and `helm dependency build` commands pull the child Kafka and PostgreSQL charts provided by Bitnami.

On the `helm install`, the `--wait` option ensures all the pods are ready before returning and the `--render-subchart-notes` option gives you a brief overview of the connection details. By default, the chart installs three Zookeeper nodes and three Kafka brokers. The `--set` overrides this to use just one of each. The timeout is set to 10 minutes to allow time to pull the images. It should take significantly less time than this on subsequent installs.

# Build the Corda Docker images

If you’re using minikube, configure your shell to use the Docker daemon inside minikube so that built images are available directly to the cluster:

```
eval $(minikube docker-env)
```

Assuming you are in the top level of the cloned repo `corda/corda-runtime-os`, run the following command to rebuild all of the images:

```
./gradlew publishOSGiImage
```

# Install Corda

Create a file `values.yaml` at the root of this repository to override the default values in the Corda Helm chart. These tell the chart to use the images you just built and where to find the Kafka and PostgreSQL instances created by the `corda-dev` Helm chart:

```
imagePullPolicy: IfNotPresent
image:
  registry: corda-os-docker-dev.software.r3.com
  tag: latest-local

kafka:
  bootstrapServers: prereqs-kafka:9092

db:
  cluster:
    host: prereqs-postgresql.corda # NOTE: corda here is the current namespace, change in case you are deploying to a different 
    existingSecret: prereqs-postgresql
```

Then install the chart as follows by running from the root of this repository:

Bash:

```
helm upgrade --install corda -n corda \
  charts/corda \
  --values values.yaml \
  --wait
```

PowerShell:

```
helm upgrade --install corda -n corda `
  charts/corda `
  --values values.yaml `
  --wait
```

## Troubleshooting

If the install times out, it indicates that not all of the worker pods reached ready state. Use the following command to list the pods and their current state:

```
kubectl get pods -n corda
```

If a particular pod is failing to start, use the following command to get more details (where the name of the pod is taken from the previous output):

```
kubectl describe pod -n corda corda-rpc-worker-8f9f5565-wkzgq
```

If the pod is continually restarting, it is likely that Kubernetes is killing it because it does not reach a healthy state. Check the pod logs, for example:

```
kubectl logs -n corda corda-rpc-worker-8f9f5565-wkzgq
```

# View worker logs

You can follow the logs for a specific worker pod as follows:

```
kubectl logs -f -n corda corda-rpc-worker-69f9dbcc97-ndllq
```

You can get a list of the pods using:

```
kubectl get pods -n corda
```

Or enable command completion to allow tab-completion of the pod name. See the following for more information:

```
kubectl completion -h
```

You can also view the logs for the pods for a deployment (which has the advantage that the name does not change from one release to the next). For example:

```
kubectl logs -f -n corda deploy/corda-rpc-worker
```

You can get a list of all of the deployments using:

```
kubectl get deployments -n corda
```

You can also follow the logs for all the pods in the release using labels:

```
kubectl logs -f -n corda -l app.kubernetes.io/instance=corda --prefix=true
```

For more power (and colour), install [stern](https://github.com/wercker/stern).

If you are using minikube, you can use the following command to bring up the Kubernetes dashboard and then navigate to the logs via namespaces > pods > pod logs:

```
minikube dashboard --url
```

# Access the Corda cluster and run the E2E Tests

To access the RPC endpoint, forward the port to `localhost:8888`:

Bash:
```
kubectl port-forward -n corda deploy/corda-rpc-worker 8888 &
```

PowerShell:
```
Start-Job -ScriptBlock {kubectl port-forward -n corda deploy/corda-rpc-worker 8888}
```

Assuming that you're in the root directory of the `corda/corda-runtime-os` repository, run the Gradle task to execute the E2E tests:

```
./gradlew :applications:workers:release:rpc-worker:e2eTest
```

# Redeploying a single work image

If you wish to make a change to a single worker image, it is possible to redeploy the worker without recreating the entire installation. 
For example, to rebuild the RPC worker image:

```
./gradlew :applications:workers:release:rpc-worker:publishOSGiImage
```

List the pods as above and then use the name of the current RPC worker pod to kill it.
For example:

```
kubectl delete pod -n corda corda-rpc-worker-69f9dbcc97-ndllq
```

When Kubernetes restarts the pod, it will pick up the newly built Docker image.

# Attach a remote Java debugging session to a worker

We will be connecting the IntelliJ debugger to the `corda-rpc-worker` pod for this example.

By default, debug is not enabled for any of the pods. We also want to ensure we only have a single replica of the worker so that we can guarantee that work is being handled by the pod we’re attached to. Create a `dev.yaml` file and copy the following configuration into it:

```
workers:
  rpc:
    replicaCount: 1
    debug:
      enabled: true
```

Then (re)install the Helm chart specifying both the `values.yaml` and `dev.yaml` as follows:

Bash:

```
helm upgrade --install corda -n corda \
  charts/corda \
  --values values.yaml \
  --values dev.yaml \
  --wait
```

PowerShell:

```
helm upgrade --install corda -n corda `
  charts/corda `
  --values values.yaml `
  --values dev.yaml `
  --wait
```

Expose port 5005 from the pod to localhost:

Bash:

```
kubectl port-forward -n corda deploy/corda-rpc-worker 5005 &
```

PowerShell:

```
Start-Job -ScriptBlock {kubectl port-forward -n corda deploy/corda-rpc-worker 5005}
```

We’ve used the name of the deployment in the above command as, unlike the pod name, it stays the same between one Helm release and the next. It does, however, just pick one pod in the deployment at random and attach the debugger to that. That’s fine here as we set the number of replicas to 1.

Connect IntelliJ to the debug port:

1. At the top of the IntelliJ window, click the *Select/Run Debug Configuration* drop-down menu. Click Edit Configurations….
2. In the *Run/Debug Configurations* window, click the plus (+) symbol and select *Remote JVM Debug*.
3. Provide a name for your *Remote JVM Debug* and enter the port number in the *Port* window. Click *OK*.

Note: to permit debugging without the process being restarted, startup, liveness, and readiness probes are disabled when debug is enabled.

IntelliJ users may also be interested in the [Cloud Code plugin](https://github.com/GoogleCloudPlatform/cloud-code-intellij) which means you don’t have to leave your IDE to interact with Kubernetes.

# Connect to the cluster DB

In order to connect to the cluster DB from tooling on your local environment, you have to port forward the PostgreSQL pod, e.g.

Bash:

```
kubectl port-forward -n corda statefulset/prereqs-postgresql 5434:5432 &
```

PowerShell:

```
Start-Job -ScriptBlock {kubectl port-forward -n corda statefulset/prereqs-postgresql 5434:5432}
```

Fetch the superuser’s password from the Kubernetes secret:

Bash:
```
kubectl get secret prereqs-postgresql -n corda \
  -o go-template='{{ index .data "postgres-password" | base64decode }}'
```

PowerShell:
```
kubectl get secret prereqs-postgresql -n corda `
  -o go-template='{{ index .data \"postgres-password\" | base64decode }}'
```

Then connect to the DB using your favourite database administration tool with the following properties:
* *Host:* `localhost`
* *Port:* `5434`
* *Database:* `cordacluster`
* *User:* `postgres`
* *Password:* as determined above

If using Telepresence, you don’t need the port forwarding; simply connect using the hostname `prereqs-postgresql.corda`. 

# Connect to Kafka (e.g. to run a worker outside of the Kubernetes cluster)

In this example we will connect a Kafka client from outside the cluster, to Kafka running under Kubernetes. 

We cannot simply port forward from the Kafka pods to localhost as the bootstrap servers will advertise the internal cluster addresses. We present two options here:

1. Use the Telepresence tool to route traffic from your local machine to the Kubernetes cluster using the internal cluster addresses.
2. Reconfigure Kafka to expose an external listener.

## Using Telepresence

1. Install telepresence
   * [macOS and Linux](https://www.telepresence.io/docs/latest/install/)
   * [Windows](https://www.getambassador.io/resources/getting-started-with-telepresence-on-windows/)

2. Connect Telepresence and check you are connected to the right cluster:
   ```
   telepresence connect
   telepresence status
   ```

Kafka can now be accessed using the Kubernetes service name `prereqs-kafka.corda`. For example, to create a test connection from a Kafka producer outside the cluster:

```
kafka-console-producer --bootstrap-server prereqs-kafka.corda:9092 --topic test
```

To stop the Telepresence connection:
```
telepresence quit
```

## Expose an external listener via a load balancer

Create a file `expose.yaml` containing the necessary configuration for the Kafka sub-chart to expose an external listener:

```
kafka:
  externalAccess:
    enabled: true
    service:
      type: LoadBalancer
      ports:
        external: 9094
    autoDiscovery:
      enabled: true
  serviceAccount:
    create: true
  rbac:
    create: true
```

If using minikube with the Docker driver, run the following command in another terminal to allow resolution of the IP address for the load balancer:

```
minikube tunnel
```

Install/upgrade the prereqs Helm release with the new overrides, from your `corda/corda-dev-helm` directory:

Bash:

```
helm upgrade --install prereqs -n corda \
  charts/corda-dev \
  --set kafka.replicaCount=1,kafka.zookeeper.replicaCount=1 \
  --values expose.yaml \
  --render-subchart-notes \
  --timeout 10m \
  --wait 
```

PowerShell:

```
helm install prereqs -n corda `
  charts/corda-dev `
  --set kafka.replicaCount=1,kafka.zookeeper.replicaCount=1 `
  --values expose.yaml `
  --render-subchart-notes `
  --timeout 10m `
  --wait
```

For minikube and Kubernetes under Docker Desktop, you should now be able to access Kafka via the bootstrap server `localhost:9094`. For example, to create a test connection from a Kafka producer outside the cluster :

```
kafka-console-producer --bootstrap-server localhost:9094 --topic test
```

# Clean up

The quickest route to clean up is to delete the entire Kubernetes namespace:

```
kubectl delete ns corda
```

Alternatively, you can clean up the Helm releases and the persistent volumes created by the pre-requisites as follows:

```
helm delete corda -n corda
helm delete prereqs -n corda  
kubectl delete pvc --all -n corda
```

Usually the above delete pvc command will delete the persistent volumes as well, but not always. You can check with:
```
kubectl get pv
```
You may find you have to delete some volumes explicitly.  Assuming that this is the only K8S cluster you are running you can delete all (THINK CAREFULLY!) persistent volumes with this command:
```
kubectl delete pv --all
```
  

If the pre-install job that creates the Kafka topics failed, you will also need to clean this up:

```
kubectl delete job corda-create-topics -n corda
```

# Other recommended Kubernetes tooling

* [Cloud Code plugin](https://github.com/GoogleCloudPlatform/cloud-code-intellij) for Kubernetes in IntelliJ
* [stern](https://github.com/wercker/stern) for following logs in multiple containers
* [kubectx and kubens](https://github.com/ahmetb/kubectx) for switching Kubernetes context and namespace
* [Lens](https://k8slens.dev/) for a shiny UI for interacting with your cluster
* [k9s](https://k9scli.io/) for a shiny CLI for interacting with your cluster