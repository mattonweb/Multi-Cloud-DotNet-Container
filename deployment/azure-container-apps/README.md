# Azure Container Apps

One file tells Azure Container Apps how to run the container image. The [install guide](../../docs/INSTALL-azure-container-apps.md) fills in its blanks and creates the app from it with one command.

## container-app.yaml

Describes the whole app. Container Apps calls one running copy of the container a replica.

The file sets:

- **The region**, `centralus`.
- **The way in.** The app gets a public name and a certificate from Azure. Callers use HTTPS, and Azure passes each request to the container's port 8080. Plain HTTP is redirected to HTTPS.
- **The registry** the image is pulled from, and the identity the app pulls it as. An identity is an account for a program. This one may pull images and do nothing else.
- **The size**: a quarter of a CPU core and 0.5 GiB of memory, the smallest Container Apps offers.
- **One setting for the application**, passed as an environment variable. It writes a heartbeat line to the log every 60 seconds.
- **Three health checks.** Container Apps calls `/healthz/ping` to learn when the application has started and whether it is still running. It calls `/healthz/ready` to learn whether to send it requests.
- **One replica, always.** The app never scales down to zero, so the heartbeat never stops.

The file has four blanks: `${IMAGE}`, `${REGISTRY_SERVER}`, `${IDENTITY_ID}`, and `${ENVIRONMENT_ID}`. The install steps fill them in. Each one contains the name of your registry or the Azure subscription's ID, so none is written into this repository.
