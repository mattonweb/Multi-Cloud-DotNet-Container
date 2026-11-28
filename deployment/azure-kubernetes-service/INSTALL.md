# Install: Azure Kubernetes Service

Deploys the published container image, unchanged, to Azure Kubernetes Service (AKS). The deployment uses a one-node cluster, the Kubernetes files in `deployment/azure-kubernetes-service/`, and a gateway that gives the app a public address ([DECISIONS.md](../../DECISIONS.md), D15).

## Before you begin

These instructions use one placeholder:

- `<your-registry-name>` — The name of the Azure Container Registry you created in the Container Apps guide.

Replace it with your own value when following the instructions. Do not commit your registry's name, your subscription's ID or your app's address to this repository.

## Prerequisites

- **The Container Apps guide, done first.** Follow [the Azure Container Apps install guide](../azure-container-apps/INSTALL.md) through its Build section. That creates the `multi-cloud` resource group and your registry, with one image in it. This guide deploys an image from that registry and does not copy one.
- **An Azure subscription that allows 4 virtual CPU cores in one region.** A free trial allows exactly 4, and this cluster uses all of them in the region it is in.
- **Azure Cloud Shell.** Open it using the terminal icon in the Azure portal's top bar, and choose **Bash**. It includes the Azure CLI (`az`), `kubectl` and Git.

**All commands in this guide run in Cloud Shell**, from a clone of this repository, because the Run steps read the files in `deployment/azure-kubernetes-service/`. The first time, clone it:

```bash
git clone https://github.com/mattonweb/Multi-Cloud-DotNet-Container.git
```

```bash
cd Multi-Cloud-DotNet-Container
```

After that, open the directory with `cd Multi-Cloud-DotNet-Container` and run `git pull` to get the latest changes.

Shell variables are scoped to the current Cloud Shell session. Set this one at the start of every session, because most steps use it:

```bash
REGISTRY=<your-registry-name>
```

Cloud Shell disconnects after a while without use. Nothing in Azure is lost when it does, but every shell variable is, and so is `kubectl`'s link to the cluster. After you reconnect, open the repository directory, set `REGISTRY` again, and run One-time setup step 3 again.

**Cost.** The cluster's node is a virtual machine that runs, and costs money, for every hour the cluster exists, whether or not the app is busy. A free trial's credit covers it for a while; check Azure's pricing pages for current prices, and delete the cluster when you are done with it, with `az aks delete --name multi-cloud --resource-group multi-cloud`. Everything these steps create is in the `multi-cloud` resource group or in a second group AKS makes for the cluster's own machines, and deleting the cluster deletes that second group.

## One-time setup

1. **Turn on AKS.** This waits until the service is ready, which can take a minute or two.

   ```bash
   az provider register --namespace Microsoft.ContainerService --wait
   ```

2. **Create the cluster.** It has one node with 4 cores, the smallest AKS allows for a cluster's first node, on the free tier of the control plane. `--attach-acr` lets the cluster pull from your registry. The last two options add the gateway the app's public address comes from. It takes five to ten minutes.

   ```bash
   az aks create --name multi-cloud --resource-group multi-cloud --location centralus --tier free --node-count 1 --node-vm-size Standard_D4s_v7 --attach-acr $REGISTRY --enable-gateway-api --enable-app-routing-istio --generate-ssh-keys --query provisioningState --output tsv
   ```

   Expect `Succeeded`. A subscription can be refused a machine size in two ways: the size is barred for it in that region, or its family has too few cores of quota there. A free trial was barred from every older 4-core size in `centralus` and allowed the newest, which is why this step names `Standard_D4s_v7`. To see which sizes your subscription may use, run `az vm list-skus --location centralus --size Standard_D4 --all --output table`; a size with no restriction listed is open to you.

3. **Point `kubectl` at the cluster.**

   ```bash
   az aks get-credentials --name multi-cloud --resource-group multi-cloud
   ```

## Build

Nothing is built here. AKS runs an image that is already in your registry. Name that image by its tag. The tag below is an example, so replace it with a tag your registry holds:

1. **Name the tag.**

   ```bash
   TAG=2026.1127.7
   ```

2. **Name the image by its digest.** A digest is the image's fingerprint. It should be the digest the publish run reported for that tag.

   ```bash
   DIGEST=$(az acr repository show --name $REGISTRY --image multi-cloud-dotnet-container:$TAG --query digest --output tsv) && export IMAGE=$REGISTRY.azurecr.io/multi-cloud-dotnet-container@$DIGEST && echo $IMAGE
   ```

## Run

1. **Create the namespace.** A namespace is a folder inside the cluster for everything that belongs to this app.

   ```bash
   kubectl apply -f deployment/azure-kubernetes-service/namespace.yaml
   ```

2. **Create the app.** `envsubst` fills in `${IMAGE}`; the image's address holds your registry's name, so it is never written into the file.

   ```bash
   envsubst '$IMAGE' < deployment/azure-kubernetes-service/deployment.yaml | kubectl apply -f -
   ```

3. **Create the service and the gateway.** Expect four lines ending `created`: the service, the gateway's settings, the gateway and its route.

   ```bash
   kubectl apply -f deployment/azure-kubernetes-service/service.yaml -f deployment/azure-kubernetes-service/gateway.yaml
   ```

4. **Wait for the pod.** Expect `successfully rolled out`.

   ```bash
   kubectl rollout status deployment/multi-cloud -n multi-cloud --timeout=10m
   ```

5. **Wait for the gateway.** Azure creates a load balancer with a public address for it, which takes a few minutes. This repeats until that address answers `up`:

   ```bash
   until IP=$(kubectl get gateway multi-cloud -n multi-cloud -o jsonpath='{.status.addresses[0].value}') && [ -n "$IP" ] && [ "$(curl -s http://$IP/healthz/ping)" = "up" ]; do echo "waiting for the gateway..."; sleep 15; done; echo "ready at http://$IP"
   ```

The service answers on plain HTTP at that address. To deploy another image later, run the Build steps with its tag and repeat Run step 2; Kubernetes replaces the pod, and the old one writes its `Stopping` heartbeat.

To read the app's logs, run `kubectl logs deployment/multi-cloud -n multi-cloud --tail 20`.

## Deploy with GitHub Actions

Two GitHub Actions workflows automate the build and deployment process. Both are started manually from the repository's **Actions** tab ([workflows README](../../.github/workflows/README.md)).

1. **Publish image** — Builds and tests the solution, builds the container image once, and publishes it to GitHub Container Registry (`ghcr.io`) with a versioned tag, such as `2026.1127.7`.
2. **Deploy to Azure Kubernetes Service** — Copies the published image into your Azure Container Registry, keeping its digest. It then applies the files in `deployment/azure-kubernetes-service/` with that digest, waits for the rollout, and checks through the gateway that a new pod answers.

The cluster must already exist, as created in the one-time setup above. The workflow creates the namespace, deployment, service and gateway if they are missing.

> **Read the workflow files for the details.** Each one is a short YAML file with comments that explain every step:
>
> - [publish-image.yml](https://github.com/mattonweb/Multi-Cloud-DotNet-Container/blob/main/.github/workflows/publish-image.yml)
> - [deploy-azure-kubernetes-service.yml](https://github.com/mattonweb/Multi-Cloud-DotNet-Container/blob/main/.github/workflows/deploy-azure-kubernetes-service.yml)
>
> All of the workflows are in [.github/workflows](https://github.com/mattonweb/Multi-Cloud-DotNet-Container/tree/main/.github/workflows).
>
> The deploy workflow signs in to Azure the same way the Container Apps workflow does. It needs the same managed identity, `github-deployer`, and the same four repository secrets. This guide does not cover that setup.

---

## What is different here

- **The platform** is the Kubernetes row of the platform table in [the application's README](../../application/README.md#platform-detection): "Kubernetes", with the pod's name as the instance, and no cloud provider or platform, because nothing in a pod's environment says the cluster is Azure's. It is what GKE reports.
- **The cluster needs a 4-core node.** AKS does not allow a smaller machine, or a burstable one, for a cluster's first node. GKE's Autopilot asks for no node at all.
- **A Gateway, not an Ingress.** GKE's files use an Ingress. Microsoft supports its Ingress controller only through November 2026 and points to the Gateway API in its place, so `deployment/azure-kubernetes-service/` has a Gateway and a route.
- **HTTPS is not set up.** The gateway answers plain HTTP on a public address and forwards it to the pod; HTTPS would need a domain and a certificate.
- **The gateway's service is told to keep the caller's address.** By default Azure's load balancer hands a request to a node, and the node passes it on under its own address, so the application reports the node as every caller. `deployment/azure-kubernetes-service/gateway.yaml` sets the service's `externalTrafficPolicy` to `Local`, which keeps the caller's address. Nothing sets `ForwardedHeaders__ForwardLimit`; the default of 1 is right. On GKE the fix was the other way round: the caller's address arrived, and the limit had to be raised to 2 to reach it.
- **The gateway puts its own name on every answer.** It replaces the application's `Server: Kestrel` header with `Server: istio-envoy` and adds `x-envoy-upstream-service-time`. To tell the application's answer from the gateway's own, look for `X-Session-Id`, which only the application sets.
- **The port** is the image's own 8080; nothing sets `PORT`.
- **Kubernetes probes the application itself**: startup and liveness on `/healthz/ping`, readiness on `/healthz/ready`.
- **A stopped pod gets 30 seconds**, longer than the application's 8-second shutdown, so it writes its `Stopping` heartbeat.
- **The cluster pulls from the registry as its own identity**, which `--attach-acr` gives the pull role. The registry's admin password stays off.
