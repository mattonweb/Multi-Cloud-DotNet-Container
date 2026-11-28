# Google Kubernetes Engine

These four files tell a Google Kubernetes Engine cluster how to run the container image. The [install guide](INSTALL.md) applies them in the order below.

A request from the internet arrives at the load balancer that `ingress.yaml` asks for. The load balancer uses the service from `service.yaml` to find the pod from `deployment.yaml`, and sends the request to it.

## namespace.yaml

Creates a namespace named `multi-cloud`. A namespace is a named group inside a cluster. The other three files put what they create in this group, so deleting the namespace removes all of it at once.

## deployment.yaml

Runs the application. It tells Kubernetes to keep one pod running from the container image, and to start a new one if that pod stops. A pod is one running copy of a container.

The file also sets:

- **The port** the container listens on, 8080.
- **Two settings for the application**, passed as environment variables. One writes a heartbeat line to the log every 60 seconds. The other tells the application how to find the caller's address, because Google's load balancer adds two addresses to each request.
- **The CPU and memory** the pod asks for: one tenth of a CPU core and 256 MiB.
- **Three health checks.** Kubernetes calls `/healthz/ping` to learn when the application has started and whether it is still running. It calls `/healthz/ready` to learn whether to send it requests.
- **30 seconds to stop.** A pod that is being replaced gets that long to finish its work. It keeps answering requests for the first 15 of them, because Google's load balancer needs a few seconds to stop sending requests to a pod that is going away.
- **A user without root rights.** The container runs as an ordinary user, and every extra Linux permission is removed.

`${IMAGE}` in this file is a blank. The install steps fill it in with the image's address. That address contains the Google project's ID, so it is never written into this repository.

## service.yaml

Gives the pod a fixed name and port inside the cluster. A pod gets a new address each time it is replaced. The service keeps one name, `multi-cloud`, and passes requests on port 80 to the pod's port 8080.

The service cannot be reached from the internet. One line in the file lets Google's load balancer send requests straight to the pod.

## ingress.yaml

Opens the application to the internet. An Ingress asks the cluster for a load balancer. Google creates one with a public IP address and sends every request it receives to the service.

The load balancer serves plain HTTP. HTTPS would need a domain name and a certificate.
