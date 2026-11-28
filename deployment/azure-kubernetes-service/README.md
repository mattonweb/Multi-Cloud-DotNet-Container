# Azure Kubernetes Service

These four files tell an Azure Kubernetes Service cluster how to run the container image. The [install guide](../../docs/INSTALL-azure-aks.md) applies them in the order below.

A request from the internet arrives at the gateway that `gateway.yaml` asks for. The gateway uses the service from `service.yaml` to find the pod from `deployment.yaml`, and sends the request to it.

## namespace.yaml

Creates a namespace named `multi-cloud`. A namespace is a named group inside a cluster. The other three files put what they create in this group, so deleting the namespace removes all of it at once.

## deployment.yaml

Runs the application. It tells Kubernetes to keep one pod running from the container image, and to start a new one if that pod stops. A pod is one running copy of a container.

The file also sets:

- **The port** the container listens on, 8080.
- **One setting for the application**, passed as an environment variable. It writes a heartbeat line to the log every 60 seconds.
- **The CPU and memory** the pod asks for: one tenth of a CPU core and 256 MiB.
- **Three health checks.** Kubernetes calls `/healthz/ping` to learn when the application has started and whether it is still running. It calls `/healthz/ready` to learn whether to send it requests.
- **30 seconds to stop.** A pod that is being replaced gets that long to finish its work.
- **A user without root rights.** The container runs as an ordinary user, and every extra Linux permission is removed.

`${IMAGE}` in this file is a blank. The install steps fill it in with the image's address. That address contains the name of your Azure container registry, so it is never written into this repository.

## service.yaml

Gives the pod a fixed name and port inside the cluster. A pod gets a new address each time it is replaced. The service keeps one name, `multi-cloud`, and passes requests on port 80 to the pod's port 8080.

The service cannot be reached from the internet.

## gateway.yaml

Opens the application to the internet. The file creates three objects:

- **A Gateway.** It asks the cluster for a proxy that listens for HTTP on port 80. Azure creates one with a public IP address.
- **A route.** It sends every request the gateway receives to the service.
- **A ConfigMap**, which is a small set of settings. These change how Azure's load balancer hands a request to the gateway, so the application sees the caller's real address. Without them it sees the address of a machine in the cluster.

The gateway serves plain HTTP. HTTPS would need a domain name and a certificate.
