# Install: Oracle Kubernetes Engine

Deploys the published container image, unchanged, to Oracle Kubernetes Engine (OKE) on Oracle Cloud. The deployment uses a one-node cluster, the Kubernetes files in `deployment/oracle-kubernetes-engine/`, and an Oracle load balancer that gives the app a public address ([DECISIONS.md](../../DECISIONS.md), D16).

## Before you begin

These instructions use two placeholders:

- `<your-username>` — The name you sign in to Oracle Cloud with, as the console's profile menu shows it.
- `<your-auth-token>` — A password Oracle generates for you, used only to sign in to its container registry. You create it in the steps below.

The commands look up everything else for themselves. Do not commit your tenancy's namespace, your user name, your auth token or your app's address to this repository.

## Prerequisites

- **An Oracle Cloud account.** A free trial is sufficient, but it must allow AMD or Intel cores for a virtual machine. The free ARM machines cannot run this image, which is built for `linux/amd64` only.
- **OCI Cloud Shell.** Open it using the terminal icon at the top right of the Oracle console. It includes the OCI CLI (`oci`), `kubectl`, `skopeo` and Git, signed in as you. It runs Podman, not Docker; these steps need neither.
- **An image on `ghcr.io`** that the **Publish image** workflow pushed, such as `2026.1128.9`. The package is public, so Oracle copies it without signing in to GitHub.

**All commands in this guide run in Cloud Shell**, from a clone of this repository, because the Run steps read the files in `deployment/oracle-kubernetes-engine/`. The first time, clone it:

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
   | Node count | 1. The form offers 3; each node is billed by the hour |

   On the review page, choose **Create a Basic cluster**; the console offers the enhanced kind first, which costs more. Creating the cluster takes about ten minutes, and the node a few minutes more.

2. **Point `kubectl` at the cluster.** Wait until the console shows the cluster as **Active**: until then, this command answers that the cluster "has been deleted", which only means it is not ready yet. Expect one node with status `Ready`; if there is none yet, wait a few minutes and run `kubectl get nodes` again.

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
   TAG=2026.1128.9
   ```

   ```bash
   REGISTRY=ord.ocir.io/$(oci os ns get --query data --raw-output) && echo $REGISTRY
   ```

   `ord.ocir.io` is the registry for the Chicago region. In another region, use that region's registry address.

2. **Put the auth token in a variable.** It asks for the token: paste `<your-auth-token>` and press Enter. Nothing is shown as you paste, and the token is not saved in the shell's history.

   ```bash
   read -s -p "Auth token: " TOKEN; echo
   ```

3. **Tell `skopeo` where to look for a saved sign-in.** Cloud Shell does not let `skopeo` read its usual sign-in file, and without this every `skopeo` command fails with `permission denied`. Nothing is written to the file named here.

   ```bash
   export REGISTRY_AUTH_FILE=/tmp/skopeo-auth.json
   ```

4. **Copy the image**, registry to registry. `skopeo` copies the image without running it, so it does not matter that Cloud Shell's processor differs from the image's. The user name is your tenancy's namespace, a slash, and `<your-username>`.

   ```bash
   skopeo copy --preserve-digests --dest-creds "$(oci os ns get --query data --raw-output)/<your-username>:$TOKEN" docker://ghcr.io/mattonweb/multi-cloud-dotnet-container:$TAG docker://$REGISTRY/multi-cloud-dotnet-container:$TAG
   ```

5. **Name the image by its digest.** A digest is the image's fingerprint. It should be the digest the publish run reported for that tag. The repository is public, so this needs no token.

   ```bash
   DIGEST=$(skopeo inspect --format '{{.Digest}}' docker://$REGISTRY/multi-cloud-dotnet-container:$TAG) && export IMAGE=$REGISTRY/multi-cloud-dotnet-container@$DIGEST && echo $IMAGE
   ```

6. **Clear the token from the session.**

   ```bash
   unset TOKEN
   ```

## Run

1. **Create the namespace.** A namespace is a folder inside the cluster for everything that belongs to this app.

   ```bash
   kubectl apply -f deployment/oracle-kubernetes-engine/namespace.yaml
   ```

2. **Create the app.** `envsubst` fills in `${IMAGE}`; the image's address holds your tenancy's namespace, so it is never written into the file.

   ```bash
   envsubst '$IMAGE' < deployment/oracle-kubernetes-engine/deployment.yaml | kubectl apply -f -
   ```

3. **Create the service.** Oracle creates a load balancer with a public address for it.

   ```bash
   kubectl apply -f deployment/oracle-kubernetes-engine/service.yaml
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

## Deploy with GitHub Actions

Two GitHub Actions workflows automate the build and deployment process. Both are started manually from the repository's **Actions** tab ([workflows README](../../.github/workflows/README.md)).

1. **Publish image** — Builds and tests the solution, builds the container image once, and publishes it to GitHub Container Registry (`ghcr.io`) with a versioned tag, such as `2026.1128.9`.
2. **Deploy to Oracle Kubernetes Engine** — Copies the published image into Oracle's registry, keeping its digest. It then applies the files in `deployment/oracle-kubernetes-engine/` with that digest, waits for the rollout, and checks through the load balancer that a new pod answers.

The cluster and the registry repository must already exist, as created in the steps above. The workflow creates the namespace, deployment and service if they are missing.

> **Read the workflow files for the details.** Each one is a short YAML file with comments that explain every step:
>
> - [publish-image.yml](https://github.com/mattonweb/Multi-Cloud-DotNet-Container/blob/main/.github/workflows/publish-image.yml)
> - [deploy-oracle-kubernetes-engine.yml](https://github.com/mattonweb/Multi-Cloud-DotNet-Container/blob/main/.github/workflows/deploy-oracle-kubernetes-engine.yml)
>
> All of the workflows are in [.github/workflows](https://github.com/mattonweb/Multi-Cloud-DotNet-Container/tree/main/.github/workflows).
>
> This deploy workflow signs in to Oracle with a stored key, where the Google and Azure workflows store none. It needs an Oracle user named `github-deployer` that may use clusters and manage registry repositories, and five repository secrets. The top of the workflow file lists what must exist. This guide does not cover that setup.

---

## What is different here

- **The platform** is the Kubernetes row of the platform table in [the application's README](../../application/README.md#platform-detection): "Kubernetes", with the pod's name as the instance, and no cloud provider or platform, because nothing in a pod's environment says the cluster is Oracle's. It is what GKE and AKS report.
- **Oracle's simpler container service was not available.** Oracle Container Instances offers one shape in the Chicago region, and a free trial has no cores for it. Kubernetes runs on ordinary virtual machines, which the trial does allow.
- **The cluster is created in the console, not by a command.** The command-line route needs a network, three subnets, gateways and firewall rules built by hand first. Quick create builds them.
- **The service is the way in, with no Ingress or Gateway.** Oracle's load balancer can read HTTP itself, so a service with five annotations is enough. `deployment/oracle-kubernetes-engine/service.yaml` asks for the HTTP kind, and with it the application reports the caller's own address. Nothing sets `ForwardedHeaders__ForwardLimit`; the default of 1 is right.
- **HTTPS is not set up.** The load balancer answers plain HTTP on a public address and forwards it to the pod; HTTPS would need a domain and a certificate.
- **The load balancer removes the `Server` header.** The application sends `Server: Kestrel`, and the answer that reaches a caller has no `Server` header. To tell the application's answer from the load balancer's own, look for `X-Session-Id`, which only the application sets.
- **The registry needs a password to push.** Oracle's registry has no sign-in from Cloud Shell without an auth token, where Azure's and Google's take the signed-in user. The token is handed to the one command that copies the image and is saved nowhere. The repository is public, so pulling needs none.
- **The image is copied with `skopeo`.** Cloud Shell runs Podman on an ARM processor, and has no Docker; `skopeo` copies an image without running it, and the copy has the digest the publish run reported.
- **The port** is the image's own 8080; nothing sets `PORT`.
- **Kubernetes probes the application itself**: startup and liveness on `/healthz/ping`, readiness on `/healthz/ready`.
- **A stopped pod gets 30 seconds**, longer than the application's 8-second shutdown, so it writes its `Stopping` heartbeat.
