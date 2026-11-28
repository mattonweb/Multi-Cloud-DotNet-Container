# Multi-Cloud DotNet Container

A single .NET MVC application, packaged as one container image that deploys unchanged to Google Cloud Run, Google Kubernetes Engine (GKE), AWS ECS on Fargate, AWS Elastic Kubernetes Service (EKS), Azure Container Apps, Azure App Service, Azure Kubernetes Service (AKS) and Oracle Kubernetes Engine (OKE). Each platform has a step-by-step install guide.

This is a lightweight deployment verification application, designed to validate cloud infrastructure and container configuration before deploying a production workload. It provides a set of endpoints and logging behaviors that let you verify connectivity, health checks, HTTP traffic, and error handling without introducing the complexity of a real application.

For what the application does, its HTTP API, its settings and the stack it is built on, see the [application's README](application/README.md).

## Project status

**The same container image runs on every platform in the plan:** locally, on Google Cloud Run, on Google Kubernetes Engine (GKE), on AWS ECS on Fargate, on AWS Elastic Kubernetes Service (EKS), on Azure Container Apps, on Azure App Service, on Azure Kubernetes Service (AKS), and on Oracle Kubernetes Engine (OKE). Every cloud deployment works by hand and through GitHub Actions.

**Every platform is complete.**

|Platform|Status|
|---|---|
|Local development and container execution|Complete|
|Google Cloud Run|Complete|
|Google Kubernetes Engine|Complete|
|AWS ECS on Fargate|Complete|
|Azure Container Apps|Complete|
|Azure App Service|Complete|
|Azure Kubernetes Service|Complete|
|Oracle Kubernetes Engine|Complete|
|AWS Elastic Kubernetes Service|Complete|

## Repository contents

### Start here

- [How deployment works](docs/HOW-DEPLOYMENT-WORKS.md) — How the image is built once and deployed to each platform, and what each file is for.

### Install guides

- [Local development with Docker](deployment/local-docker/INSTALL.md)
- [Local development with Podman](deployment/local-podman/INSTALL.md) (written, not yet tested)
- [Google Cloud Run](deployment/google-cloud-run/INSTALL.md)
- [Google Kubernetes Engine](deployment/google-kubernetes-engine/INSTALL.md)
- [AWS ECS on Fargate](deployment/amazon-elastic-container-service/INSTALL.md)
- [Azure Container Apps](deployment/azure-container-apps/INSTALL.md)
- [Azure App Service](deployment/azure-app-service/INSTALL.md)
- [Azure Kubernetes Service](deployment/azure-kubernetes-service/INSTALL.md)
- [Oracle Kubernetes Engine](deployment/oracle-kubernetes-engine/INSTALL.md)
- [AWS Elastic Kubernetes Service](deployment/amazon-elastic-kubernetes-service/INSTALL.md)

### Source, design, and license

- [`application/`](application/) — The .NET solution: the web application, two adapters, the heartbeat, and the unit tests. Its [README](application/README.md) covers the HTTP API, the settings and the stack.
- [Solution design](docs/SDD.md) — What was built, and why.
- [Decisions](DECISIONS.md) — The choices that shape this repository, and the reason for each.
- [LICENSE](LICENSE) — MIT.

### Container and deployment assets

- `Dockerfile` and `.dockerignore` — The container image definition and build exclusions.
- [`deployment/`](deployment/) — One folder per platform. Each has a README that explains its files.
- `deployment/google-cloud-run/` — No settings file. Cloud Run takes its settings as options on the deploy command.
- `deployment/google-kubernetes-engine/` — Kubernetes manifests for Google Kubernetes Engine.
- `deployment/amazon-elastic-container-service/` — ECS task definition for AWS Fargate.
- `deployment/azure-container-apps/` — Container app definition for Azure Container Apps.
- `deployment/azure-app-service/` — No settings file. App Service takes its settings as options on its commands.
- `deployment/azure-kubernetes-service/` — Kubernetes manifests for Azure Kubernetes Service.
- `deployment/oracle-kubernetes-engine/` — Kubernetes manifests for Oracle Kubernetes Engine.
- `deployment/amazon-elastic-kubernetes-service/` — Kubernetes manifests for AWS Elastic Kubernetes Service.
- [`.github/workflows/`](https://github.com/mattonweb/Multi-Cloud-DotNet-Container/tree/main/.github/workflows) — GitHub Actions workflows:
    - **Publish image** — Builds the application once and publishes the container image to GitHub Container Registry (GHCR).
    - **Deploy to Google Cloud Run** — Deploys the published image to Cloud Run.
    - **Deploy to Google Kubernetes Engine** — Deploys the published image to GKE.
    - **Deploy to AWS ECS** — Deploys the published image to ECS on Fargate.
    - **Deploy to Azure Container Apps** — Deploys the published image to Azure Container Apps.
    - **Deploy to Azure App Service** — Deploys the published image to Azure App Service.
    - **Deploy to Azure Kubernetes Service** — Deploys the published image to AKS.
    - **Deploy to Oracle Kubernetes Engine** — Deploys the published image to OKE.
    - **Deploy to AWS EKS** — Deploys the published image to EKS.

All nine workflows are currently started manually from the GitHub Actions tab. The deployment workflows consume the image published by the build workflow rather than rebuilding it.
