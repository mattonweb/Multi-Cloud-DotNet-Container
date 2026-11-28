# Install: Azure App Service

Deploys the published container image, unchanged, to Azure App Service, which runs it as a custom container. The app uses the resource group, the registry and the pull identity that the Container Apps guide creates ([DECISIONS.md](../../DECISIONS.md), D14).

## Before you begin

These instructions use two placeholders:

- `<your-registry-name>` — The name of the Azure Container Registry you created in the Container Apps guide.
- `<your-app-name>` — A name you choose for the web app. It becomes the app's address, `<your-app-name>.azurewebsites.net`, so it may hold only letters, numbers and hyphens, and no one else in Azure may be using it.

Replace each placeholder with your own value when following the instructions. Do not commit your registry's name, your app's name or your subscription's ID to this repository.

## Prerequisites

- **The Container Apps guide, done first.** Follow [the Azure Container Apps install guide](../azure-container-apps/INSTALL.md) through its Build section. That creates the `multi-cloud` resource group, your registry with one image in it, and the `multi-cloud-pull` identity. This guide deploys an image from that registry and does not copy one.
- **An Azure subscription.** A free trial is sufficient.
- **Azure Cloud Shell.** Open it using the terminal icon in the Azure portal's top bar, and choose **Bash**.

**All commands in this guide run in Cloud Shell.** None of them reads a file from this repository, so no clone is needed.

Shell variables are scoped to the current Cloud Shell session. Set these two at the start of every session, because most steps use them:

```bash
REGISTRY=<your-registry-name>
```

```bash
APP=<your-app-name>
```

Cloud Shell disconnects after a while without use. Nothing in Azure is lost when it does, but every shell variable is. After you reconnect, set both again, and run again any earlier step that set a variable a later step uses, such as `IMAGE`.

**Cost.** These steps use App Service's Free tier, which costs nothing and has daily limits; check Azure's pricing pages for what they are. A paid plan costs money for every hour it exists, whether or not the app is busy. Everything these steps create goes into the `multi-cloud` resource group, and deleting that group deletes all of it.

## One-time setup

1. **Turn on App Service.** This waits until the service is ready, which can take a minute or two.

   ```bash
   az provider register --namespace Microsoft.Web --wait
   ```

2. **Create the App Service plan.** A plan is the set of servers the app runs on. F1 is the Free tier. The plan does not have to be in the same region as your registry.

   ```bash
   az appservice plan create --name multi-cloud --resource-group multi-cloud --is-linux --sku F1 --location westus3
   ```

   If this answers "Operation cannot be completed without additional quota", your subscription allows no server of that tier in that region, and nothing was created. Run it again with another region after `--location`, such as `eastus2` or `westus2`, until one works. A free trial allows the Free tier in some regions and not in others.

## Build

Nothing is built here. App Service runs an image that is already in your registry. Name that image by its tag. The tag below is an example, so replace it with a tag your registry holds:

1. **Name the tag.**

   ```bash
   TAG=2026.1127.6
   ```

2. **Name the image by its digest.** A digest is the image's fingerprint. It should be the digest the publish run reported for that tag.

   ```bash
   DIGEST=$(az acr repository show --name $REGISTRY --image multi-cloud-dotnet-container:$TAG --query digest --output tsv) && IMAGE=$REGISTRY.azurecr.io/multi-cloud-dotnet-container@$DIGEST && echo $IMAGE
   ```

## Run

1. **Find the identity the app pulls its image as.**

   ```bash
   IDENTITY_ID=$(az identity show --name multi-cloud-pull --resource-group multi-cloud --query id --output tsv) && echo $IDENTITY_ID
   ```

2. **Create the app.** It runs the image, pulls it as that identity, and redirects plain HTTP to HTTPS. Expect the app's address, `<your-app-name>.azurewebsites.net`.

   ```bash
   az webapp create --name $APP --resource-group multi-cloud --plan multi-cloud --container-image-name $IMAGE --assign-identity $IDENTITY_ID --acr-use-identity --acr-identity $IDENTITY_ID --https-only true --query defaultHostName --output tsv
   ```

3. **Give the app its settings.** `WEBSITES_PORT` tells App Service the container listens on port 8080; without it, App Service tries port 80 and the app never starts. `WEBSITES_CONTAINER_STOP_TIME_LIMIT` gives a stopping container 30 seconds instead of 5. `Heartbeat__WaitInSeconds` writes a heartbeat every minute instead of every ten.

   ```bash
   az webapp config appsettings set --name $APP --resource-group multi-cloud --settings WEBSITES_PORT=8080 WEBSITES_CONTAINER_STOP_TIME_LIMIT=30 Heartbeat__WaitInSeconds=60 --query '[].name' --output tsv
   ```

4. **Tell App Service where to check the app's health.** Expect `/healthz/ready`.

   ```bash
   az webapp config set --name $APP --resource-group multi-cloud --generic-configurations '{"healthCheckPath": "/healthz/ready"}' --query '{healthCheckPath:healthCheckPath}' --output table
   ```

5. **Turn off App Service's own cookies.** By default App Service adds two cookies to every response, to keep a browser on the same server. This application keeps nothing between requests, so it does not need them. Expect `false`.

   ```bash
   az webapp update --name $APP --resource-group multi-cloud --client-affinity-enabled false --query clientAffinityEnabled
   ```

6. **Wait for the app to answer.** Each of the last three steps restarts the app, and the first start pulls the image, so this can take a few minutes. It repeats until the address answers `up`:

   ```bash
   URL=https://$(az webapp show --name $APP --resource-group multi-cloud --query defaultHostName --output tsv) && until [ "$(curl -s $URL/healthz/ping)" = "up" ]; do echo "waiting for the app..."; sleep 10; done; echo "ready at $URL"
   ```

To watch the logs as they are written, run `az webapp log tail --name $APP --resource-group multi-cloud`, and press Ctrl+C to stop.

To deploy another image later, copy it into your registry with the Container Apps guide's Build steps, run this guide's Build steps with its tag, then give the app the new image. App Service keeps the old container answering until the new one has started, which takes a few minutes; no restart is needed.

```bash
az webapp config container set --name $APP --resource-group multi-cloud --container-image-name $IMAGE --query "[?name=='DOCKER_CUSTOM_IMAGE_NAME'].value" --output tsv
```

## Publish and deploy with GitHub Actions

Two GitHub Actions workflows automate the build and deployment process. Both are started manually from the repository's **Actions** tab ([workflows README](../../.github/workflows/README.md)).

1. **Publish image** — Builds and tests the solution, builds the container image once, and publishes it to GitHub Container Registry (`ghcr.io`) with a versioned tag, such as `2026.1127.7`.
2. **Deploy to Azure App Service** — Copies the published image into your Azure Container Registry, keeping its digest, and gives it to the existing web app. It then waits until a new container answers.

The web app must already exist, as created in the manual steps above. The deploy workflow changes only the app's image; it does not create or reconfigure the app.

> **Read the workflow files for the details.** Each one is a short YAML file with comments that explain every step:
>
> - [publish-image.yml](https://github.com/mattonweb/Multi-Cloud-DotNet-Container/blob/main/.github/workflows/publish-image.yml)
> - [deploy-azure-app-service.yml](https://github.com/mattonweb/Multi-Cloud-DotNet-Container/blob/main/.github/workflows/deploy-azure-app-service.yml)
>
> All of the workflows are in [.github/workflows](https://github.com/mattonweb/Multi-Cloud-DotNet-Container/tree/main/.github/workflows).
>
> The deploy workflow signs in to Azure the same way the Container Apps workflow does. It needs the same managed identity, `github-deployer`, and the same four repository secrets, plus one more: `AZURE_APP_SERVICE_NAME`, the web app's name. This guide does not cover that setup.

---

## What is different here

- **The platform** is row 4 of the platform table in [the application's README](../../application/README.md#platform-detection): App Service sets `WEBSITE_SITE_NAME`, `REGION_NAME` and `WEBSITE_INSTANCE_ID`, so the application reports "Azure App Service", `azure`, `azure.app_service`, the app, the region and the instance, and no revision. An image published before this row was added, such as `2026.1127.6`, does not know it and reports "Container, platform not identified".
- **The app runs on a plan, not on its own.** The other platforms bill for what the app uses; App Service bills for the plan's servers, busy or not. The Free tier's plan costs nothing.
- **The port is a platform setting.** App Service expects port 80 unless `WEBSITES_PORT` says otherwise. Nothing sets `PORT`.
- **HTTPS ends at App Service's front end**, on a name and a certificate Azure provides. HTTPS Only redirects plain HTTP.
- **One forwarded entry.** The front end supplies the caller's address, so the default `ForwardedHeaders__ForwardLimit` of 1 applies and nothing sets it.
- **There is one health check, not three probes.** App Service calls `/healthz/ready` once a minute. With one instance it does not take the app out of service when the check fails; after an hour of failures it replaces the instance.
- **App Service adds cookies unless told not to.** Its front end sets `ARRAffinity` and `ARRAffinitySameSite` on every response by default. The application sets no cookie of its own, so the steps above switch them off.
- **The request log holds requests you did not send.** When a container starts, it shows `GET /robots933456.txt`, answered 404, and from time to time it shows `GET /`. They come from App Service or from elsewhere on the internet, not from you.
- **A stopping container gets 30 seconds**, set by `WEBSITES_CONTAINER_STOP_TIME_LIMIT`. App Service's own default is 5, shorter than the application's 8-second shutdown.
- **The Free tier has no Always On.** App Service may unload an app that gets no requests, and the heartbeat stops until the next request starts it again. A paid tier can switch Always On on.
- **The settings are options on commands.** There is no file in `deployment/` for App Service, as there is none for Cloud Run.
- **The logs** are kept in the app's own log files and read with `az webapp log tail`. Each line is the JSON the application wrote, behind App Service's own timestamp.
- **The app pulls its image as a managed identity.** The registry's admin password stays off.
- **The service is public**: anyone with its address can call every route.
