# Workflows

Nine GitHub Actions workflows publish the container image and deploy it. A person starts each one from the repository's **Actions** tab. None runs on a push.

## Publish image

[`publish-image.yml`](publish-image.yml) builds and tests the application, builds the container image once, and publishes it to GitHub Container Registry, `ghcr.io`. The image gets a tag made from the date and the run number, such as `2026.1127.7`. This workflow needs no cloud account.

## The deploy workflows

| File | Name in the Actions tab | Deploys to |
|---|---|---|
| [`deploy-google-cloud-run.yml`](deploy-google-cloud-run.yml) | Deploy to Google Cloud Run | [Google Cloud Run](../../deployment/google-cloud-run/) |
| [`deploy-google-kubernetes-engine.yml`](deploy-google-kubernetes-engine.yml) | Deploy to Google Kubernetes Engine | [Google Kubernetes Engine](../../deployment/google-kubernetes-engine/) |
| [`deploy-amazon-elastic-container-service.yml`](deploy-amazon-elastic-container-service.yml) | Deploy to AWS ECS | [Amazon Elastic Container Service](../../deployment/amazon-elastic-container-service/) |
| [`deploy-amazon-elastic-kubernetes-service.yml`](deploy-amazon-elastic-kubernetes-service.yml) | Deploy to AWS EKS | [Amazon Elastic Kubernetes Service](../../deployment/amazon-elastic-kubernetes-service/) |
| [`deploy-azure-container-apps.yml`](deploy-azure-container-apps.yml) | Deploy to Azure Container Apps | [Azure Container Apps](../../deployment/azure-container-apps/) |
| [`deploy-azure-app-service.yml`](deploy-azure-app-service.yml) | Deploy to Azure App Service | [Azure App Service](../../deployment/azure-app-service/) |
| [`deploy-azure-kubernetes-service.yml`](deploy-azure-kubernetes-service.yml) | Deploy to Azure Kubernetes Service | [Azure Kubernetes Service](../../deployment/azure-kubernetes-service/) |
| [`deploy-oracle-kubernetes-engine.yml`](deploy-oracle-kubernetes-engine.yml) | Deploy to Oracle Kubernetes Engine | [Oracle Kubernetes Engine](../../deployment/oracle-kubernetes-engine/) |

Each deploy workflow does the same four steps:

1. **Choose the image.** You may type a tag when you start the workflow. Left blank, it takes the newest image that was published.
2. **Sign in to the cloud.**
3. **Copy the image** from GitHub Container Registry into the cloud's own registry, and check that its digest did not change. A digest is the image's fingerprint.
4. **Deploy, then check.** The workflow waits for the new copy of the application and calls it through its public address. The run fails if the application does not answer.

A deploy workflow automates the steps in its platform's `INSTALL.md`. It builds nothing.

## Signing in

Seven of the eight deploy workflows store no cloud key. GitHub issues a short-lived token for each run, and the cloud is set to trust that token for this repository's `main` branch only. The workflow for Oracle Kubernetes Engine is the exception and uses a stored key. [DECISIONS.md](../../DECISIONS.md) gives the reason, under D17 and D21.

## Before the first run

The platform has to exist first. Follow its `INSTALL.md` once by hand. The comment at the top of each workflow file lists what else the workflow needs, including the repository secrets that hold the cloud account's identifiers.

## What has not been tested

Every workflow has passed. Two cases have not been shown on every platform:

- **A newly published image.** On six of the eight platforms, the passing run redeployed an image the platform already held: Amazon Elastic Container Service, Amazon Elastic Kubernetes Service, Azure Container Apps, Azure App Service, Azure Kubernetes Service, and Oracle Kubernetes Engine.
- **A failed deploy.** No run has had to stop a bad image or roll one back.
