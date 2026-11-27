# Install: Azure App Service

Deploys the published container image, unchanged, to Azure App Service, which runs it as a custom container. The app uses the resource group, the registry and the pull identity that the Container Apps guide creates ([SDD.md](SDD.md), section 20).

**These steps have not been run yet.** They were written on 2026-11-27 from Microsoft's documentation. The first run confirms them, and corrects this file and section 14 of [SDD.md](SDD.md) where it differs.

## Before you begin

These instructions use two placeholders:

- `<your-registry-name>` — The name of the Azure Container Registry you created in the Container Apps guide.
- `<your-app-name>` — A name you choose for the web app. It becomes the app's address, `<your-app-name>.azurewebsites.net`, so it may hold only letters, numbers and hyphens, and no one else in Azure may be using it.

Replace each placeholder with your own value when following the instructions. Do not commit your registry's name, your app's name or your subscription's ID to this repository.

## Prerequisites

- **The Container Apps guide, done first.** Follow [INSTALL-azure-container-apps.md](INSTALL-azure-container-apps.md) through its Build section. That creates the `multi-cloud` resource group, your registry with one image in it, and the `multi-cloud-pull` identity. This guide deploys an image from that registry and does not copy one.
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

**Cost.** An App Service plan costs money for every hour it exists, whether or not the app is busy. A free trial's credit covers it; check Azure's pricing pages for current prices. Everything these steps create goes into the `multi-cloud` resource group, and deleting that group deletes all of it.

## One-time setup

1. **Turn on App Service.** This waits until the service is ready, which can take a minute or two.

   ```bash
   az provider register --namespace Microsoft.Web --wait
   ```

2. **Create the App Service plan.** A plan is the set of servers the app runs on. B1 is the smallest size on the Basic tier.

   ```bash
   az appservice plan create --name multi-cloud --resource-group multi-cloud --is-linux --sku B1 --location centralus
   ```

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

4. **Keep the app running, and tell App Service where to check its health.** Always On stops App Service from unloading the app when no requests arrive.

   ```bash
   az webapp config set --name $APP --resource-group multi-cloud --always-on true --generic-configurations '{"healthCheckPath": "/healthz/ready"}' --query '{alwaysOn:alwaysOn, healthCheckPath:healthCheckPath}' --output table
   ```

5. **Switch on the container's logs.** It prints nothing when it works.

   ```bash
   az webapp log config --name $APP --resource-group multi-cloud --docker-container-logging filesystem --output none
   ```

6. **Wait for the app to answer.** Each of the last three steps restarts the app, and the first start pulls the image, so this can take a few minutes. It repeats until the address answers `up`:

   ```bash
   URL=https://$(az webapp show --name $APP --resource-group multi-cloud --query defaultHostName --output tsv) && until [ "$(curl -s $URL/healthz/ping)" = "up" ]; do echo "waiting for the app..."; sleep 10; done; echo "ready at $URL"
   ```

To watch the logs as they are written, run `az webapp log tail --name $APP --resource-group multi-cloud`, and press Ctrl+C to stop.

To deploy another image later, run the Build steps with its tag, then give the app the new image. App Service starts the new container before it stops the old one.

```bash
az webapp config container set --name $APP --resource-group multi-cloud --container-image-name $IMAGE
```

---

## What is different here

Nothing below has been seen in a running app yet. It is what Microsoft's documentation says to expect.

- **The platform** is row 4 of the table in [SDD.md](SDD.md) section 5: App Service sets `WEBSITE_SITE_NAME`, `REGION_NAME` and `WEBSITE_INSTANCE_ID`, so the application reports "Azure App Service", `azure`, `azure.app_service`, the app, the region and the instance, and no revision. An image published before this row was added, such as `2026.1127.6`, does not know it and reports "Container, platform not identified".
- **The app runs on a plan you pay for by the hour.** The other platforms bill for what the app uses; App Service bills for the plan's servers, busy or not.
- **The port is a platform setting.** App Service expects port 80 unless `WEBSITES_PORT` says otherwise. Nothing sets `PORT`.
- **HTTPS ends at App Service's front end**, on a name and a certificate Azure provides. HTTPS Only redirects plain HTTP.
- **There is one health check, not three probes.** App Service calls `/healthz/ready` once a minute. With one instance it does not take the app out of service when the check fails; after an hour of failures it replaces the instance.
- **A stopping container gets 30 seconds**, set by `WEBSITES_CONTAINER_STOP_TIME_LIMIT`. App Service's own default is 5, shorter than the application's 8-second shutdown.
- **Always On keeps the heartbeat going.** Without it, App Service unloads an app that gets no requests.
- **The settings are options on commands.** There is no file in `deploy/` for App Service, as there is none for Cloud Run.
- **The logs** are kept in the app's own log files and read with `az webapp log tail`.
- **The app pulls its image as a managed identity.** The registry's admin password stays off.
- **The service is public**: anyone with its address can call every route.
