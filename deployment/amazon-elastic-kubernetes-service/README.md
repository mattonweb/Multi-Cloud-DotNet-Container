# Amazon Elastic Kubernetes Service

These five files tell an Amazon Elastic Kubernetes Service (EKS) cluster how to run the container image. The [install guide](INSTALL.md) applies them in the order below.

A request from the internet arrives at the load balancer that `ingress.yaml` asks for. The load balancer uses the service from `service.yaml` to find the pod from `deployment.yaml`, and sends the request to it.

## nodepool.yaml

Says which machines the cluster may start. A node is a machine that runs pods. This cluster uses EKS Auto Mode, where AWS starts a node when a pod needs one and removes it when none does.

The file allows two machine sizes, `c7i-flex.large` and `m7i-flex.large`, each with two CPU cores. It also caps this pool at four cores in total. Both limits keep the cost known.

## namespace.yaml

Creates a namespace named `multi-cloud`. A namespace is a named group inside a cluster. The deployment, the service, and the Ingress go in this group, so deleting the namespace removes all three at once.

## deployment.yaml

Runs the application. It tells Kubernetes to keep one pod running from the container image, and to start a new one if that pod stops. A pod is one running copy of a container.

The file also sets:

- **The port** the container listens on, 8080.
- **One setting for the application**, passed as an environment variable. It writes a heartbeat line to the log every 60 seconds.
- **The CPU and memory** the pod asks for: one tenth of a CPU core and 256 MiB.
- **Three health checks.** Kubernetes calls `/healthz/ping` to learn when the application has started and whether it is still running. It calls `/healthz/ready` to learn whether to send it requests.
- **30 seconds to stop.** A pod that is being replaced gets that long to finish its work. It keeps answering requests for the first 15 of them, because AWS's load balancer needs a few seconds to stop sending requests to a pod that is going away.
- **A user without root rights.** The container runs as an ordinary user, and every extra Linux permission is removed.

`${IMAGE}` in this file is a blank. The install steps fill it in with the image's address. That address contains the AWS account's ID, so it is never written into this repository.

## service.yaml

Gives the pod a fixed name and port inside the cluster. A pod gets a new address each time it is replaced. The service keeps one name, `multi-cloud`, and passes requests on port 80 to the pod's port 8080.

The service cannot be reached from the internet. AWS's load balancer uses it to find the pod.

## ingress.yaml

Opens the application to the internet. The file creates three objects:

- **An Ingress.** It asks the cluster for a load balancer. AWS creates an Application Load Balancer with a public name and sends every request it receives to the pod.
- **An Ingress class.** It names the part of EKS Auto Mode that creates the load balancer.
- **The class's settings.** One setting: the load balancer faces the internet.

Two lines on the Ingress adjust the load balancer. One makes it check `/healthz/ready` to decide whether the pod is healthy. The other gives requests already in progress 30 seconds to finish when a pod is being replaced.

The load balancer serves plain HTTP. HTTPS would need a domain name and a certificate.
