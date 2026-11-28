# Install: Amazon EKS

Deploys the published container image, unchanged, to Amazon Elastic Kubernetes Service (EKS). The deployment uses a cluster in EKS Auto Mode, the Kubernetes files in `deployment/amazon-elastic-kubernetes-service/`, and an Application Load Balancer that gives the app a public address ([DECISIONS.md](../../DECISIONS.md), D18).

## Before you begin

These instructions have no placeholders to fill in. The commands look up your AWS account's ID for themselves. Do not commit your account's ID or your app's address to this repository.

## Prerequisites

- **Part of the AWS ECS guide, done first.** Follow [the AWS ECS install guide](../amazon-elastic-container-service/INSTALL.md) in these parts only: **Prerequisites**, **Sign in**, **Every terminal session**, step 1 of **One-time setup**, and **Build**. That signs you in, creates your image repository in ECR, and copies one image into it. This guide deploys an image from that repository and does not copy one. You do not need the load balancer, the cluster or the service that guide creates.
- **`kubectl`**, the Kubernetes command-line tool. Docker Desktop includes it. Check with `kubectl version --client`.
- **The same bash terminal as the ECS guide.** On Windows that is **Git Bash**, opened from the Start menu; that guide's prerequisites say how to paste into it.

**All commands in this guide run in that bash terminal, on your own computer**, from your clone of this repository, because the Run steps read the files in `deployment/amazon-elastic-kubernetes-service/`. Open the directory with `cd Multi-Cloud-DotNet-Container` and run `git pull` to get the latest changes.

Shell variables are lost when you close the terminal. At the start of every session, run the four commands under **Every terminal session** in the ECS guide. This guide uses the variables they set: `ACCOUNT_ID`, `REGISTRY` and `SUBNETS`.

**Cost.** The cluster costs money for every hour it exists, whether or not the app is running. So do the node EKS starts for the app, the load balancer, and their public addresses. Together they cost about $5.50 a day when this was written, most of it the cluster and the node. Check AWS's price lists for current prices, and delete everything when you are done with it.

## One-time setup

1. **Create the role the cluster acts as.** EKS uses it to start nodes and make load balancers in your account. Expect `multi-cloud-eks-cluster`.

   ```bash
   aws iam create-role --role-name multi-cloud-eks-cluster --assume-role-policy-document '{"Version":"2012-10-17","Statement":[{"Effect":"Allow","Principal":{"Service":"eks.amazonaws.com"},"Action":["sts:AssumeRole","sts:TagSession"]}]}' --query 'Role.RoleName' --output text
   ```

2. **Give that role AWS's own five policies for the job.** Expect `5`.

   ```bash
   for POLICY in AmazonEKSClusterPolicy AmazonEKSComputePolicy AmazonEKSBlockStoragePolicyV2 AmazonEKSLoadBalancingPolicy AmazonEKSNetworkingPolicy; do aws iam attach-role-policy --role-name multi-cloud-eks-cluster --policy-arn arn:aws:iam::aws:policy/$POLICY; done; aws iam list-attached-role-policies --role-name multi-cloud-eks-cluster --query 'length(AttachedPolicies)' --output text
   ```

3. **Create the role a node acts as.** A node uses it to join the cluster and to pull the image from ECR. Expect `multi-cloud-eks-node`.

   ```bash
   aws iam create-role --role-name multi-cloud-eks-node --assume-role-policy-document '{"Version":"2012-10-17","Statement":[{"Effect":"Allow","Principal":{"Service":"ec2.amazonaws.com"},"Action":"sts:AssumeRole"}]}' --query 'Role.RoleName' --output text
   ```

4. **Give that role AWS's own two policies for the job.** Expect `2`.

   ```bash
   for POLICY in AmazonEKSWorkerNodeMinimalPolicy AmazonEC2ContainerRegistryPullOnly; do aws iam attach-role-policy --role-name multi-cloud-eks-node --policy-arn arn:aws:iam::aws:policy/$POLICY; done; aws iam list-attached-role-policies --role-name multi-cloud-eks-node --query 'length(AttachedPolicies)' --output text
   ```

5. **Mark the two subnets as places for a public load balancer.** EKS puts a load balancer only in subnets that carry this tag. Expect `tagged`.

   ```bash
   aws ec2 create-tags --resources ${SUBNETS//,/ } --tags Key=kubernetes.io/role/elb,Value=1 && echo tagged
   ```

6. **Create the cluster**, in EKS Auto Mode, in the two subnets. In Auto Mode AWS starts and patches the nodes, and makes the load balancer. The cluster is created without AWS's general-purpose node pool; a Run step adds a pool that names the node's size. Expect `CREATING`.

   ```bash
   aws eks create-cluster --name multi-cloud --role-arn arn:aws:iam::$ACCOUNT_ID:role/multi-cloud-eks-cluster --resources-vpc-config subnetIds=$SUBNETS,endpointPublicAccess=true,endpointPrivateAccess=true --compute-config "enabled=true,nodeRoleArn=arn:aws:iam::$ACCOUNT_ID:role/multi-cloud-eks-node,nodePools=system" --kubernetes-network-config "elasticLoadBalancing={enabled=true}" --storage-config "blockStorage={enabled=true}" --access-config authenticationMode=API --query 'cluster.status' --output text
   ```

7. **Wait for the cluster.** It takes about 15 minutes, and this command prints nothing until then. Expect `ACTIVE` and the Kubernetes version.

   ```bash
   aws eks wait cluster-active --name multi-cloud && aws eks describe-cluster --name multi-cloud --query 'cluster.[status, version]' --output text
   ```

8. **Point `kubectl` at the cluster.** This is saved on your computer, so a new terminal session does not need it again. Expect a line that starts `Added new context`.

   ```bash
   aws eks update-kubeconfig --name multi-cloud
   ```

9. **Check that `kubectl` reaches the cluster.** Expect one node pool, `system`. There are no nodes yet.

   ```bash
   kubectl get nodepools
   ```

## Build

Nothing is built here. EKS runs an image that is already in your ECR repository. Name that image by its tag. The tag below is an example, so replace it with a tag your repository holds:

1. **Name the tag.**

   ```bash
   TAG=2026.1128.9
   ```

2. **Name the image by its digest.** A digest is the image's fingerprint. It should be the digest the publish run reported for that tag.

   ```bash
   DIGEST=$(aws ecr describe-images --repository-name multi-cloud-dotnet-container --image-ids imageTag=$TAG --query 'imageDetails[0].imageDigest' --output text) && export IMAGE=$REGISTRY/multi-cloud-dotnet-container@$DIGEST && echo $DIGEST
   ```

## Run

1. **Create the node pool**, the rule that says which machines the cluster may start. Expect a line ending `created`.

   ```bash
   kubectl apply -f deployment/amazon-elastic-kubernetes-service/nodepool.yaml
   ```

2. **Create the namespace.** A namespace is a folder inside the cluster for everything that belongs to this app.

   ```bash
   kubectl apply -f deployment/amazon-elastic-kubernetes-service/namespace.yaml
   ```

3. **Create the app.** `envsubst` fills in `${IMAGE}`; the image's address holds your account's ID, so it is never written into the file.

   ```bash
   envsubst '$IMAGE' < deployment/amazon-elastic-kubernetes-service/deployment.yaml | kubectl apply -f -
   ```

4. **Create the service and the way in.** Expect four lines ending `created`: the service, the two objects that describe the load balancer, and the Ingress that asks for it.

   ```bash
   kubectl apply -f deployment/amazon-elastic-kubernetes-service/service.yaml -f deployment/amazon-elastic-kubernetes-service/ingress.yaml
   ```

5. **Wait for the pod.** The first time, the cluster has no node, so EKS starts one, which takes a few minutes. Expect `successfully rolled out`.

   ```bash
   kubectl rollout status deployment/multi-cloud -n multi-cloud --timeout=10m
   ```

6. **Wait for the load balancer.** AWS creates it with a public name under `elb.amazonaws.com`, which takes a few minutes. This repeats until that name answers `up`:

   ```bash
   until HOST=$(kubectl get ingress multi-cloud -n multi-cloud -o jsonpath='{.status.loadBalancer.ingress[0].hostname}') && [ -n "$HOST" ] && [ "$(curl -s http://$HOST/healthz/ping)" = "up" ]; do echo "waiting for the load balancer..."; sleep 15; done; echo "ready at http://$HOST"
   ```

The service answers on plain HTTP at that address. To deploy another image later, copy it with the ECS guide's Build steps, run this guide's Build steps with its tag, and repeat Run step 3; Kubernetes replaces the pod, and the old one writes its `Stopping` heartbeat.

To read the app's logs, run `kubectl logs deployment/multi-cloud -n multi-cloud --tail 20`.

## Deploy with GitHub Actions

Two GitHub Actions workflows automate the build and deployment process. Both are started manually from the repository's **Actions** tab ([workflows README](../../.github/workflows/README.md)).

1. **Publish image** — Builds and tests the solution, builds the container image once, and publishes it to GitHub Container Registry (`ghcr.io`) with a versioned tag, such as `2026.1128.9`.
2. **Deploy to AWS EKS** — Copies the published image into ECR, keeping its digest. It then applies the files in `deployment/amazon-elastic-kubernetes-service/` with that digest, waits for the rollout, and checks through the load balancer that a new pod answers.

The cluster must already exist, as created in the one-time setup above. The workflow creates the node pool, namespace, deployment, service and Ingress if they are missing.

> **Read the workflow files for the details.** Each one is a short YAML file with comments that explain every step:
>
> - [publish-image.yml](https://github.com/mattonweb/Multi-Cloud-DotNet-Container/blob/main/.github/workflows/publish-image.yml)
> - [deploy-amazon-elastic-kubernetes-service.yml](https://github.com/mattonweb/Multi-Cloud-DotNet-Container/blob/main/.github/workflows/deploy-amazon-elastic-kubernetes-service.yml)
>
> All of the workflows are in [.github/workflows](https://github.com/mattonweb/Multi-Cloud-DotNet-Container/tree/main/.github/workflows).
>
> The deploy workflow signs in to AWS the same way the ECS workflow does, with the same IAM role, `github-deployer`, and the same repository secret. That role also needs leave to look up the cluster, and an access entry in the cluster. The top of the workflow file lists what must exist. This guide does not cover that setup.

---

## What is different here

- **The platform** is the Kubernetes row of the platform table in [the application's README](../../application/README.md#platform-detection): "Kubernetes", with the pod's name as the instance, and no cloud provider or platform, because nothing in a pod's environment says the cluster is Amazon's. It is what GKE, AKS and OKE report.
- **AWS runs the nodes.** In EKS Auto Mode there is no node to create, size or patch: the cluster starts one when a pod needs it, as GKE's Autopilot does. AKS and OKE each needed a node chosen by hand.
- **The node's size is named in a file.** `deployment/amazon-elastic-kubernetes-service/nodepool.yaml` allows two small sizes, and the cluster is created without AWS's general-purpose pool, which may pick others. A new AWS account on the Free plan may start only a short list of sizes, and both of these are on it.
- **The cluster makes the load balancer.** On ECS the load balancer, its target group and its listener were three commands. Here the Ingress in `deployment/amazon-elastic-kubernetes-service/ingress.yaml` asks for one, and the cluster creates the same kind of load balancer from it.
- **The subnets need a tag.** EKS places a public load balancer only in subnets tagged `kubernetes.io/role/elb`.
- **HTTPS is not set up.** The load balancer answers plain HTTP on its public name and forwards it to the pod; HTTPS would need a domain and a certificate.
- **One forwarded entry.** The load balancer appends the caller's address to `X-Forwarded-For`, one entry, as on ECS, so nothing sets `ForwardedHeaders__ForwardLimit`; the default of 1 applies.
- **The port** is the image's own 8080; nothing sets `PORT`.
- **Kubernetes probes the application itself**: startup and liveness on `/healthz/ping`, readiness on `/healthz/ready`, which the load balancer's own health check also calls.
- **A stopped pod gets 30 seconds**, longer than the application's 8-second shutdown, so it writes its `Stopping` heartbeat.
- **The node pulls from ECR as its own role**, which holds AWS's pull-only policy. No password is stored.
- **You are the cluster's administrator because you created it.** EKS gives the identity that creates a cluster full access to it; anyone else needs an access entry.
- **A stopping pod keeps answering for 15 seconds.** AWS's load balancer needs a few seconds to stop sending requests to a pod that is going away. Without the wait, a rollout lost a request: with `/healthz/ping` called once a second while the pod was replaced, 1 call in 150 got no answer, and a deploy workflow's check once got `504`. With the wait, the same test got 150 answers out of 150. The setting is `preStop` in `deployment.yaml`.
- **The node does not show in a plain list of machines.** `aws ec2 describe-instances` with no filter returns nothing while the node runs. The node answers when asked for by its ID, which `kubectl get nodeclaims` shows. An empty list does not mean the account runs no machine.
