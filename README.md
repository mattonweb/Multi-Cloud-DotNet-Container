# Multi-Cloud DotNet Container

One MVC application, packaged as a single container image, runs on eight cloud platforms.

```text
+-----+   +-----+   +-----+
| CR  |   | GKE |   | ECS |
+-----+   +-----+   +-----+
        \    |    /
+-----+   +-----+   +-----+
| OKE |---| APP |---| EKS |
+-----+   +-----+   +-----+
        /    |    \
+-----+   +-----+   +-----+
| AAS |   | AKS |   | ACA |
+-----+   +-----+   +-----+
```

| Abbreviation | Meaning |
|---|---|
| APP | [MVC Application](application/README.md) (one container image) |
| CR | [Google Cloud Run](deployment/google-cloud-run/README.md) |
| GKE | [Google Kubernetes Engine](deployment/google-kubernetes-engine/README.md) |
| ECS | [Amazon Elastic Container Service](deployment/amazon-elastic-container-service/README.md) |
| EKS | [Amazon Elastic Kubernetes Service](deployment/amazon-elastic-kubernetes-service/README.md) |
| OKE | [Oracle Kubernetes Engine](deployment/oracle-kubernetes-engine/README.md) |
| AAS | [Azure App Service](deployment/azure-app-service/README.md) |
| AKS | [Azure Kubernetes Service](deployment/azure-kubernetes-service/README.md) |
| ACA | [Azure Container Apps](deployment/azure-container-apps/README.md) |

**Key takeaway:** Build once, package once, and choose where to deploy.

A container packages an application with everything it needs to run, so it runs the same way on any machine. This repository follows one application through the five parts of a container project:

1. **[Application](#application)** — the code.
2. **[Container Image Definition](#container-image-definition)** — the instructions that package the code into an image.
3. **[Container Deployment Configuration](#container-deployment-configuration)** — the settings that tell each platform how to run the image.
4. **[Container Registry](#container-registry)** — where the image is stored.
5. **[Continuous Delivery (CD) Workflows](#continuous-delivery-cd-workflows)** — the automation that publishes the image and deploys it.

The application and the image are the same on every platform. Only the deployment configuration changes. [DIAGRAM.md](DIAGRAM.md) shows how the parts fit together, and where to start.

## Application

This is a lightweight deployment verification application, designed to validate cloud infrastructure and container configuration before deploying a production workload. It provides a set of endpoints and logging behaviors that let you verify connectivity, health checks, HTTP traffic, and error handling without introducing the complexity of a real application.

The code is in [`application/`](application/). Its [README](application/README.md) covers the HTTP API, the settings, and the stack it is built on.

## Container Image Definition

The [`Dockerfile`](Dockerfile) is a text file of build instructions. A build follows them and produces an image: the application's files, the .NET runtime they need, and the command that starts the application. A container is one running copy of an image.

This `Dockerfile` builds the application, then keeps only the published application and the runtime. It names the port the application listens on, 8080, and runs it as an ordinary user, not as root. The file beside it, `.dockerignore`, lists what to leave out of the build, such as build output and the git history.

The image is built once. Every platform runs that same image.

## Container Deployment Configuration

An image says what to run. Each platform also has to be told how: how much memory to give it, how to check that it is healthy, and how requests reach it from the internet. These settings differ on every platform, and they are the only part of this repository that does.

[`deployment/`](deployment/) has one folder for each platform. A folder holds the platform's settings files, a README that explains them, and an `INSTALL.md` with the steps to deploy by hand. The [deployment README](deployment/README.md) lists every platform and compares them.

## Container Registry

A registry stores images. A platform pulls the image from a registry each time it starts a container.

This project publishes its image to GitHub Container Registry, `ghcr.io`. Each cloud also has a registry of its own, and its platforms pull from there. So a deploy first copies the image from GitHub Container Registry into that cloud's registry. The copy keeps the image's digest, which is its fingerprint, so every platform runs the image that was published.

## Continuous Delivery (CD) Workflows

A workflow is a list of steps that GitHub Actions runs. This repository has nine, in [`.github/workflows/`](.github/workflows/):

- **Publish image** builds and tests the application, builds the image once, and publishes it to GitHub Container Registry.
- **Eight deploy workflows**, one for each cloud platform. Each copies the published image into the cloud's registry, deploys it, and checks that the application answers.

A person starts each workflow from the repository's **Actions** tab. None runs by itself. The [workflows README](.github/workflows/README.md) describes each one.

---

The reason behind each choice is in [DECISIONS.md](DECISIONS.md). The code is under the [MIT license](LICENSE).
