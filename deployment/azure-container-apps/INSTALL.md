# Install: Azure Container Apps

Deploys the published container image, unchanged, to Azure Container Apps. The image is copied from GitHub Container Registry (`ghcr.io`) into Azure Container Registry, and the app is created from the file in `deployment/azure-container-apps/` ([DECISIONS.md](../../DECISIONS.md), D13).

## Before you begin

These instructions use one placeholder:

- `<your-registry-name>` — A name you choose for your Azure Container Registry. It must be 5 to 50 lowercase letters and numbers, and no one else in Azure may be using it.

Replace it with your own value when following the instructions. Do not commit your registry's name, your subscription's ID or your app's address to this repository. The commands look up the subscription's ID for themselves, so you never type it.

## Prerequisites

- **An Azure subscription.** A free trial is sufficient.
- **Azure Cloud Shell.** Open it using the terminal icon in the Azure portal's top bar, and choose **Bash**. It includes the Azure CLI (`az`) and Git, signed in as you, so nothing needs to be installed on your local machine.
- **An image on `ghcr.io`** that the **Publish image** workflow pushed, such as `2026.1128.8`. The package is public, so Azure copies it without signing in to GitHub.

**All commands in this guide run in Cloud Shell**, from a clone of this repository. The first time, clone it:

```bash
git clone https://github.com/mattonweb/Multi-Cloud-DotNet-Container.git
```

```bash
cd Multi-Cloud-DotNet-Container
```

After that, open the directory with `cd Multi-Cloud-DotNet-Container` and run `git pull` to get the latest changes.

The clone is for one settings file, `deployment/azure-container-apps/container-app.yaml`, which tells Azure how to run the image. Nothing is built in Cloud Shell, and the source code in the clone is not used. [DIAGRAM.md](../../DIAGRAM.md) shows how the pieces fit together.

Shell variables are scoped to the current Cloud Shell session. Set this one at the start of every session, because most steps use it:

```bash
REGISTRY=<your-registry-name>
```

Cloud Shell disconnects after a while without use. Nothing in Azure is lost when it does, but every shell variable is. After you reconnect, open the repository directory again, set `REGISTRY` again, and run again any earlier step that set a variable a later step uses, such as `TAG` and `DIGEST`.

**Cost.** The registry and the running app both cost money while they exist. A free trial's credit covers them; check Azure's pricing pages for current prices. Everything these steps create goes into one resource group, `multi-cloud`, and deleting that group deletes all of it.

## One-time setup

1. **Turn on the services.** A new subscription has them switched off. Each command waits until the service is ready, which can take a minute or two.

   ```bash
   az provider register --namespace Microsoft.App --wait
   ```

   ```bash
   az provider register --namespace Microsoft.OperationalInsights --wait
   ```

   ```bash
   az provider register --namespace Microsoft.ContainerRegistry --wait
   ```

   ```bash
   az provider register --namespace Microsoft.ManagedIdentity --wait
   ```

2. **Create the resource group.** A resource group is a folder for everything that belongs together. `centralus` is in Iowa; any region works if it is used throughout.

   ```bash
   az group create --name multi-cloud --location centralus
   ```

3. **Create the image registry.** Basic is the smallest size.

   ```bash
   az acr create --name $REGISTRY --resource-group multi-cloud --sku Basic
   ```

4. **Create the identity the app pulls its image as**, and let it pull from the registry. The identity can do nothing else, and no password is stored anywhere.

   ```bash
   az identity create --name multi-cloud-pull --resource-group multi-cloud
   ```

   ```bash
   az role assignment create --role AcrPull --assignee-object-id $(az identity show --name multi-cloud-pull --resource-group multi-cloud --query principalId --output tsv) --assignee-principal-type ServicePrincipal --scope $(az acr show --name $REGISTRY --query id --output tsv)
   ```

5. **Create the Container Apps environment.** An environment is the place apps run in. Creating it also creates a Log Analytics workspace, where the app's logs go. It takes a few minutes.

   ```bash
   az containerapp env create --name multi-cloud --resource-group multi-cloud --location centralus
   ```

## Build

Nothing is built here. Azure runs a copy of the image **Publish image** pushed to `ghcr.io`, the same bytes. Name it by its tag. The tag below is an example, so use the newest tag you have:

```bash
TAG=2026.1128.8
```

1. **Copy the image**, registry to registry.

   ```bash
   az acr import --name $REGISTRY --source ghcr.io/mattonweb/multi-cloud-dotnet-container:$TAG --image multi-cloud-dotnet-container:$TAG
   ```

2. **Read the copy's digest.** A digest is the image's fingerprint. It should be the digest the publish run reported for that tag; for `2026.1128.8` it starts with `sha256:023afde9`.

   ```bash
   DIGEST=$(az acr repository show --name $REGISTRY --image multi-cloud-dotnet-container:$TAG --query digest --output tsv) && echo $DIGEST
   ```

## Run

1. **Name the four values the app's file needs.** The file is `deployment/azure-container-apps/container-app.yaml`. It leaves out the image, the registry, the identity and the environment, because your registry's name is yours and the others hold your subscription's ID.

   ```bash
   export IMAGE=$REGISTRY.azurecr.io/multi-cloud-dotnet-container@$DIGEST
   ```

   ```bash
   export REGISTRY_SERVER=$REGISTRY.azurecr.io
   ```

   ```bash
   export IDENTITY_ID=$(az identity show --name multi-cloud-pull --resource-group multi-cloud --query id --output tsv)
   ```

   ```bash
   export ENVIRONMENT_ID=$(az containerapp env show --name multi-cloud --resource-group multi-cloud --query id --output tsv)
   ```

2. **Create the app.** `envsubst` fills the four values into a copy of the file in your home directory, and Azure creates the app from that copy. Run both commands from the repository directory. The second prints a warning that other options are ignored, which is expected, then the app's address and the name of the first revision, such as `multi-cloud--abc1234`.

   ```bash
   envsubst '$IMAGE $REGISTRY_SERVER $IDENTITY_ID $ENVIRONMENT_ID' < deployment/azure-container-apps/container-app.yaml > ~/container-app.yaml
   ```

   ```bash
   az containerapp create --name multi-cloud --resource-group multi-cloud --yaml ~/container-app.yaml --query properties.latestRevisionName --output tsv
   ```

3. **Wait for the app to answer.** Azure gives the app a public HTTPS address. This repeats until that address answers `up`:

   ```bash
   URL=https://$(az containerapp show --name multi-cloud --resource-group multi-cloud --query properties.configuration.ingress.fqdn --output tsv) && until [ "$(curl -s $URL/healthz/ping)" = "up" ]; do echo "waiting for the app..."; sleep 10; done; echo "ready at $URL"
   ```

To deploy another image later, run the Build steps with its tag, set `IMAGE` again, and give the app the new image. Azure starts a new revision, and the old one writes its `Stopping` heartbeat.

```bash
az containerapp update --name multi-cloud --resource-group multi-cloud --image $IMAGE --query properties.latestRevisionName --output tsv
```

## Publish and deploy with GitHub Actions

Two GitHub Actions workflows automate the build and deployment process. Both are started manually from the repository's **Actions** tab ([workflows README](../../.github/workflows/README.md)).

1. **Publish image** — Builds and tests the solution, builds the container image once, and publishes it to GitHub Container Registry (`ghcr.io`) with a versioned tag, such as `2026.1128.8`.
2. **Deploy to Azure Container Apps** — Copies the published image into your Azure Container Registry, keeping its digest, and gives it to the existing `multi-cloud` app as a new revision. It then waits until the new revision answers.

The app must already exist, as created in the manual steps above. The deploy workflow changes only the app's image; it does not create or reconfigure the app.

> **Read the workflow files for the details.** Each one is a short YAML file with comments that explain every step:
>
> - [publish-image.yml](https://github.com/mattonweb/Multi-Cloud-DotNet-Container/blob/main/.github/workflows/publish-image.yml)
> - [deploy-azure-container-apps.yml](https://github.com/mattonweb/Multi-Cloud-DotNet-Container/blob/main/.github/workflows/deploy-azure-container-apps.yml)
>
> All of the workflows are in [.github/workflows](https://github.com/mattonweb/Multi-Cloud-DotNet-Container/tree/main/.github/workflows).
>
> The deploy workflow signs in to Azure without a stored key. Before it can run, your resource group needs a managed identity named `github-deployer` that trusts this repository's `main` branch, and your GitHub repository needs four secrets: `AZURE_CLIENT_ID`, `AZURE_TENANT_ID`, `AZURE_SUBSCRIPTION_ID` and `AZURE_REGISTRY_NAME`. The top of the workflow file lists what must exist. This guide does not cover that setup.

---

## What is different here

- **The platform** is row 3 of the platform table in [the application's README](../../application/README.md#platform-detection): Container Apps sets `CONTAINER_APP_NAME`, `CONTAINER_APP_REVISION` and `CONTAINER_APP_REPLICA_NAME`, so the application reports "Azure Container Apps", `azure`, `azure.container_apps`, the app, the revision and the replica, and no region. An image published before 2026-11-27, such as `2026.1111.5`, does not know this row. It reports "Kubernetes", because Container Apps runs on Kubernetes and sets Kubernetes's variable too.
- **HTTPS ends at Azure's ingress**, on a name and a certificate Azure provides, as on Cloud Run. The container gets plain HTTP on port 8080. A caller who uses plain HTTP is redirected to HTTPS.
- **One forwarded entry.** The ingress supplies one entry of `X-Forwarded-For`, the caller's address, so the default `ForwardedHeaders__ForwardLimit` of 1 applies and nothing sets it.
- **The port** is the image's own 8080; nothing sets `PORT`.
- **Container Apps probes the application itself**: startup and liveness on `/healthz/ping`, readiness on `/healthz/ready`. None of them appears in the request log.
- **One replica, always.** The app never scales to zero, so the heartbeat never stops. Container Apps' own default is to scale to zero when no requests arrive.
- **The logs** go to the Log Analytics workspace the environment created, in the table `ContainerAppConsoleLogs_CL`. Each JSON line is in the column `Log_s`, as the application wrote it, and a query reads a field with `parse_json(Log_s)`. To watch the logs as they are written, run `az containerapp logs show --name multi-cloud --resource-group multi-cloud --follow`; there each line has a two-character marker, `F `, in front.
- **A replaced replica stops politely.** A new revision starts first and takes over, and then the old replica writes its `Stopping` heartbeat.
- **The settings file spells out one of Azure's defaults.** `allowInsecure: false` is in the file because `az containerapp create --yaml` sends a setting the file leaves out as `null`, and Azure refuses the request.
- **The app pulls its image as a managed identity.** The registry's admin password stays off.
- **The service is public**: anyone with its address can call every route.
