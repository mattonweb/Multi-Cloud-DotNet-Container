# Deployment

One folder for each place the container image runs. The image is the same in all of them. The settings are not.

## What each folder holds

- **`README.md`** explains what each settings file creates and what it is for.
- **`INSTALL.md`** has the commands to deploy by hand, one step at a time.
- **Settings files**, ending in `.yaml`, on the platforms that use them.

## The platforms

Four of the cloud platforms are Kubernetes services. Kubernetes is a system that runs containers on a group of machines called a cluster. Their settings files look alike, and comparing them shows what each cloud does differently. The other four are services that run a container for you.

| Platform | What it is | Where the settings are | How a request arrives |
|---|---|---|---|
| [Local, with Docker](local-docker/) | Your own computer | Options on `docker run` | `http://localhost:8080` |
| [Local, with Podman](local-podman/) | Your own computer | Options on `podman run` | `http://localhost:8080` |
| [Google Cloud Run](google-cloud-run/) | A service that runs a container | Options on `gcloud run deploy` | Google's front end, on HTTPS |
| [Google Kubernetes Engine](google-kubernetes-engine/) | Kubernetes | Four files | An Ingress, which becomes Google's load balancer, on HTTP |
| [Amazon Elastic Container Service](amazon-elastic-container-service/) | A service that runs a container | One file | A load balancer created with commands, on HTTP |
| [Amazon Elastic Kubernetes Service](amazon-elastic-kubernetes-service/) | Kubernetes | Five files | An Ingress, which becomes Amazon's load balancer, on HTTP |
| [Azure Container Apps](azure-container-apps/) | A service that runs a container | One file | Azure's own front end, on HTTPS |
| [Azure App Service](azure-app-service/) | Web hosting that runs a container | Options on Azure CLI commands | App Service's front end, on HTTPS |
| [Azure Kubernetes Service](azure-kubernetes-service/) | Kubernetes | Four files | A Gateway, on HTTP |
| [Oracle Kubernetes Engine](oracle-kubernetes-engine/) | Kubernetes | Three files | A service of type `LoadBalancer`, on HTTP |

The Podman steps were written from Podman's documentation and have not been run.

Where the table says HTTP, the platform gives the application a public address with no certificate. HTTPS there would need a domain name and a certificate.

## What is the same everywhere

- **The image.** Every platform runs the one image the publish workflow built.
- **The port.** The container listens on port 8080.
- **The health checks.** A platform that checks the application's health calls the application's own routes, `/healthz/ping` and `/healthz/ready`. The Google Cloud Run steps set no health check, so Cloud Run uses its own default.
- **The heartbeat.** On every cloud platform, one setting makes the application write a heartbeat line to its log every 60 seconds.

The reason behind each platform's choices is in [DECISIONS.md](../DECISIONS.md).
