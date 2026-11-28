# Oracle Kubernetes Engine

These three files tell an Oracle Kubernetes Engine cluster how to run the container image. The [install guide](../../docs/INSTALL-oracle-oke.md) applies them in the order below.

A request from the internet arrives at the load balancer that `service.yaml` asks for, which sends it to the pod from `deployment.yaml`.

## namespace.yaml

Creates a namespace named `multi-cloud`. A namespace is a named group inside a cluster. The other two files put what they create in this group, so deleting the namespace removes all of it at once.

## deployment.yaml

Runs the application. It tells Kubernetes to keep one pod running from the container image, and to start a new one if that pod stops. A pod is one running copy of a container.

The file also sets:

- **The port** the container listens on, 8080.
- **One setting for the application**, passed as an environment variable. It writes a heartbeat line to the log every 60 seconds.
- **The CPU and memory** the pod asks for: one tenth of a CPU core and 256 MiB.
- **Three health checks.** Kubernetes calls `/healthz/ping` to learn when the application has started and whether it is still running. It calls `/healthz/ready` to learn whether to send it requests.
- **30 seconds to stop.** A pod that is being replaced gets that long to finish its work.
- **A user without root rights.** The container runs as an ordinary user, and every extra Linux permission is removed.

`${IMAGE}` in this file is a blank. The install steps fill it in with the image's address. That address contains your Oracle tenancy's registry namespace, so it is never written into this repository.

## service.yaml

Does two jobs. It gives the pod a fixed name and port inside the cluster, and it opens the application to the internet.

The file asks for a service of type `LoadBalancer`. Oracle creates a load balancer with a public IP address and sends every request on port 80 to the pod's port 8080. The other Kubernetes folders need a separate Ingress or Gateway file. This one does not.

Three settings in the file shape that load balancer:

- **Its kind.** Oracle offers two. This file picks the one that reads HTTP.
- **Its size.** 10 Mbps, the smallest, which Oracle's free tier covers.
- **How it reads traffic.** As HTTP, so it adds the caller's address to each request. Without this setting the application cannot tell who called.

The load balancer serves plain HTTP. HTTPS would need a domain name and a certificate.
