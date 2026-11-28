# Install: Oracle Kubernetes Engine

Deploys the published container image, unchanged, to Oracle Kubernetes Engine (OKE) on Oracle Cloud. The deployment uses a one-node cluster, the Kubernetes files in `deploy/oke/`, and an Oracle load balancer that gives the app a public address ([SDD.md](SDD.md), section 22).

**These steps have not been run yet.** They were written on 2026-11-28 from Oracle's documentation. The first run confirms them, and corrects this file and section 14 of [SDD.md](SDD.md) where it differs.

## Before you begin

These instructions use two placeholders:

- `<your-username>` — The name you sign in to Oracle Cloud with, as the console's profile menu shows it.
- `<your-auth-token>` — A password Oracle generates for you, used only to sign in to its container registry. You create it in the steps below.

The commands look up everything else for themselves. Do not commit your tenancy's namespace, your user name, your auth token or your app's address to this repository.

## Prerequisites

- **An Oracle Cloud account.** A free trial is sufficient, but it must allow AMD or Intel cores for a virtual machine. The free ARM machines cannot run this image, which is built for `linux/amd64` only.
- **OCI Cloud Shell.** Open it using the terminal icon at the top right of the Oracle console. It includes the OCI CLI (`oci`), `kubectl`, `skopeo` and Git, signed in as you. It runs Podman, not Docker; these steps need neither.
- **An image on `ghcr.io`** that the **Publish image** workflow pushed, such as `2026.1127.7`. The package is public, so Oracle copies it without signing in to GitHub.

**All commands in this guide run in Cloud Shell**, from a clone of this repository, because the Run steps read the files in `deploy/oke/`. The first time, clone it:

```bash
git clone https://github.com/mattonweb/Multi-Cloud-DotNet-Container.git
```

```bash
cd Multi-Cloud-DotNet-Container
```

After that, open the directory with `cd Multi-Cloud-DotNet-Container` and run `git pull` to get the latest changes.

Cloud Shell disconnects after an hour without use. Nothing in Oracle Cloud is lost when it does, but every shell variable is. After you reconnect, open the repository directory and run again any earlier step that set a variable a later step uses.

**Cost.** The cluster's node is a virtual machine that costs money for every hour it exists, whether or not the app is busy. A free trial's credit covers it; check Oracle's price list for current prices, and delete the cluster when you are done with it.

## One-time setup

1. **Create the cluster, in the Oracle console.** This is the one step that is not a command. Oracle's command line needs the cluster's network built by hand first; the console's **Quick create** builds the network, the cluster and the node together. In the console, open **Developer Services**, then **Kubernetes Clusters (OKE)**, select **Create cluster**, and choose **Quick create**. Choose these settings and leave the rest as they are:

   | Setting | Choose |
   |---|---|
   | Name | `multi-cloud` |
   | Kubernetes API endpoint | Public endpoint |
   | Node type | Managed |
   | Kubernetes worker nodes | Private workers |
   | Node shape | An AMD or Intel flexible shape your account has cores for, such as `VM.Standard.E5.Flex`, with 1 OCPU and 8 GB of memory |
   | Node count | 1 |

   On the review page, choose **Create a Basic cluster**; the console offers the enhanced kind first, which costs more. Creating the cluster takes about ten minutes.

2. **Point `kubectl` at the cluster.** Expect one node with status `Ready`.

   ```bash
   CLUSTER_ID=$(oci ce cluster list --compartment-id $OCI_TENANCY --name multi-cloud --lifecycle-state ACTIVE --query 'data[0].id' --raw-output) && oci ce cluster create-kubeconfig --cluster-id $CLUSTER_ID --file $HOME/.kube/config --region $OCI_REGION --token-version 2.0.0 --kube-endpoint PUBLIC_ENDPOINT && kubectl get nodes
   ```

3. **Create the image repository in Oracle's registry**, open to anyone to pull. The image is already public on `ghcr.io`, and a public repository lets the cluster pull it with no password.

   ```bash
   oci artifacts container repository create --compartment-id $OCI_TENANCY --display-name multi-cloud-dotnet-container --is-public true --query 'data."display-name"' --raw-output
   ```

4. **Generate an auth token.** In the console, open the profile menu at the top right, then **User settings**, then **Tokens and keys**, and under **Auth tokens** select **Generate token**. Copy the token when it is shown; Oracle does not show it again. It is a password: keep it out of files and out of this repository.

## Build

Nothing is built here. OKE runs a copy of the image **Publish image** pushed to `ghcr.io`, the same bytes. Name it by its tag. The tag below is an example, so use the newest tag you have:

1. **Name the tag and the registry.** The second command finds your tenancy's registry namespace.

   ```bash
   TAG=2026.1127.7
   ```

   ```bash
   REGISTRY=ord.ocir.io/$(oci os ns get --query data --raw-output) && echo $REGISTRY
   ```

   `ord.ocir.io` is the registry for the Chicago region. In another region, use that region's registry address.

2. **Sign in to the registry.** The user name is your tenancy's namespace, a slash, and `<your-username>`. It asks for a password: paste `<your-auth-token>`.

   ```bash
   skopeo login ord.ocir.io --username "$(oci os ns get --query data --raw-output)/<your-username>"
   ```

3. **Copy the image**, registry to registry. `skopeo` copies the image without running it, so it does not matter that Cloud Shell's processor differs from the image's.

   ```bash
   skopeo copy --preserve-digests docker://ghcr.io/mattonweb/multi-cloud-dotnet-container:$TAG docker://$REGISTRY/multi-cloud-dotnet-container:$TAG
   ```

4. **Name the image by its digest.** A digest is the image's fingerprint. It should be the digest the publish run reported for that tag.

   ```bash
   DIGEST=$(skopeo inspect --format '{{.Digest}}' docker://$REGISTRY/multi-cloud-dotnet-container:$TAG) && export IMAGE=$REGISTRY/multi-cloud-dotnet-container@$DIGEST && echo $IMAGE
   ```

## Run

1. **Create the namespace.** A namespace is a folder inside the cluster for everything that belongs to this app.

   ```bash
   kubectl apply -f deploy/oke/namespace.yaml
   ```

2. **Create the app.** `envsubst` fills in `${IMAGE}`; the image's address holds your tenancy's namespace, so it is never written into the file.

   ```bash
   envsubst '$IMAGE' < deploy/oke/deployment.yaml | kubectl apply -f -
   ```

3. **Create the service.** Oracle creates a load balancer with a public address for it.

   ```bash
   kubectl apply -f deploy/oke/service.yaml
   ```

4. **Wait for the pod.** Expect `successfully rolled out`.

   ```bash
   kubectl rollout status deployment/multi-cloud -n multi-cloud --timeout=10m
   ```

5. **Wait for the load balancer.** It takes a few minutes to get its address. This repeats until that address answers `up`:

   ```bash
   until IP=$(kubectl get service multi-cloud -n multi-cloud -o jsonpath='{.status.loadBalancer.ingress[0].ip}') && [ -n "$IP" ] && [ "$(curl -s http://$IP/healthz/ping)" = "up" ]; do echo "waiting for the load balancer..."; sleep 15; done; echo "ready at http://$IP"
   ```

The service answers on plain HTTP at that address. To deploy another image later, run the Build steps with its tag and repeat Run step 2; Kubernetes replaces the pod, and the old one writes its `Stopping` heartbeat.

To read the app's logs, run `kubectl logs deployment/multi-cloud -n multi-cloud --tail 20`.

---

## What is different here

Nothing below has been seen in a running cluster yet. It is what Oracle's documentation says to expect.

- **The platform** is the Kubernetes row of the table in [SDD.md](SDD.md) section 5: "Kubernetes", with the pod's name as the instance, and no cloud provider or platform, because nothing in a pod's environment says the cluster is Oracle's. It is what GKE and AKS report.
- **Oracle's simpler container service was not available.** Oracle Container Instances offers one shape in the Chicago region, and a free trial has no cores for it. Kubernetes runs on ordinary virtual machines, which the trial does allow.
- **The cluster is created in the console, not by a command.** The command-line route needs a network, three subnets, gateways and firewall rules built by hand first. Quick create builds them.
- **The service is the way in, with no Ingress or Gateway.** Oracle's load balancer can read HTTP itself, so a service with five annotations is enough. `deploy/oke/service.yaml` asks for the HTTP kind: left at Oracle's default, the load balancer only passes bytes along and adds no forwarded headers.
- **HTTPS is not set up.** The load balancer answers plain HTTP on a public address and forwards it to the pod; HTTPS would need a domain and a certificate.
- **The registry needs a password to push.** Oracle's registry has no sign-in from Cloud Shell without an auth token, where Azure's and Google's take the signed-in user. The repository is public, so pulling needs none.
- **The image is copied with `skopeo`.** Cloud Shell runs Podman on an ARM processor, and has no Docker; `skopeo` copies an image without running it.
- **The port** is the image's own 8080; nothing sets `PORT`.
- **Kubernetes probes the application itself**: startup and liveness on `/healthz/ping`, readiness on `/healthz/ready`.
- **A stopped pod gets 30 seconds**, longer than the application's 8-second shutdown, so it writes its `Stopping` heartbeat.
