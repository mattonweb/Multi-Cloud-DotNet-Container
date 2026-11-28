# Decisions

This file lists the choices that shape this repository, and the reason for each. Read it before you change the application, a settings file, or a workflow. If a change goes against a decision here, change the decision in the same commit, or do not make the change.

Each decision has an identifier, such as D11. Code comments and settings files point here by identifier. An identifier is never reused, so a missing number means a decision was removed.

## The rule the others follow

### D19. One image, the same everywhere

The application and its container image are identical on every platform. Anything that differs between platforms is an environment variable or a platform setting.

**Why:** The repository exists to show one image running unchanged in many places. A code change made to suit one cloud would break that.

## The application

### D1. Five small projects

The solution has five projects: the web application, an adapter that detects the hosting platform, an adapter that holds the Notes database, the heartbeat, and the unit tests.

**Why:** Each project does one job. Platform detection reads values an outside system sets, and the heartbeat is a background task. Keeping each in its own project keeps the web application free of both.

### D2. The heartbeat depends on no other project

The heartbeat project is given one value, the time the session started. It references no other project in the solution.

**Why:** That value is all it needs. The session identifier and the platform are added to every log line by the logging setup, not by the heartbeat.

### D3. Platform names in logs follow a standard

Each log line names the cloud in two fields, `cloud.provider` and `cloud.platform`. They hold the values OpenTelemetry defines, such as `aws` and `aws_ecs`, or they are left out. The name a person reads, such as "AWS ECS", appears in the answer from `GET /` and in the `X-Platform` response header.

**Why:** Log systems recognize the standard values. An invented value would be read as something it is not.

### D4. The version has no source-control suffix

The application reports the version its project file sets, and nothing more.

**Why:** The .NET build adds the current commit to the version by default. The image is built without the git history, so the image and a local run of the same code would report different versions.

### D5. Readiness adds no delay of its own

`/healthz/ready` answers "not ready" as soon as the application begins to stop. The application does not wait before stopping. A platform that needs more time to move traffic away sets that time itself.

**Why:** How long traffic takes to move differs by platform. A delay in code would be the same everywhere, which goes against D19.

### D7. No web pages

The application is a JSON API. It returns no HTML, and `GET /` answers JSON.

**Why:** Page support in ASP.NET Core creates an encryption key when the application starts. Nothing here would use that key, and the container logged two warnings about it. Without pages, there is no key and no warning.

### D8. Every log line carries `severity` and `message`

Each log line is one JSON object with a `severity` field and a `message` field. The format is written once, in code, so a unit test checks it.

**Why:** Log systems such as Google Cloud Logging read a line's level from a field named `severity`. Without it, a search or an alert for errors misses them. No cloud's own logging package is used, because of D19.

### D11. How the application finds the caller's address

Every platform puts a proxy, such as a load balancer, in front of the container. Each proxy adds the caller's address to the `X-Forwarded-For` request header. The setting `ForwardedHeaders:ForwardLimit` says how many entries of that header to trust, counted from the right: one for each proxy in front. The default is 1. Google Kubernetes Engine sets 2, because Google's load balancer adds two entries.

**Why:** It is a setting, and the application does not try to work the number out. Any entries to the left of the platform's own are whatever the caller sent. Counting them cannot tell a real proxy from a forged entry.

## The image and the workflows

### D9. Build the image once, and start every workflow by hand

One workflow builds the image and publishes it to GitHub Container Registry. One workflow for each platform copies that image into the cloud's own registry and deploys it. The copy keeps the image's digest, which is its fingerprint. No workflow runs on a push. A person starts each one.

**Why:** Every platform running the same digest is what shows D19 holds. Starting by hand makes each deploy a deliberate act.

### D20. Each platform is deployed by hand first, then automated

Every platform has an `INSTALL.md` with the commands to deploy by hand. A platform's workflow was written only after those commands worked, and it automates the same steps.

**Why:** When a workflow fails, the steps are already known to be right. The fault is in the automation.

### D21. No cloud key is stored

A workflow signs in to a cloud with a short-lived token that GitHub issues for that run. Each cloud is set to trust that token for this repository's `main` branch only. D17 is the one exception.

**Why:** A stored key can leak, and it works until someone deletes it. A short-lived token expires by itself.

### D17. Oracle's workflow signs in with a stored key

The workflow for Oracle Kubernetes Engine uses a key stored as a repository secret. The key belongs to a user made for the workflow. That user may use clusters and manage registry repositories, and nothing else.

**Why:** Oracle's way to sign in without a key needs an identity domain, two applications, and a trust rule, and it still leaves a secret stored in GitHub.

### D22. Nothing private is in the repository or the logs

Account identifiers, project identifiers, registry names, and service addresses stay out of every file. A settings file leaves a blank, such as `${IMAGE}`, and the deploy step fills it in. Workflows hold these values as repository secrets, which GitHub hides in its logs.

**Why:** The repository and its workflow logs are public.

### D23. Plain commands, no infrastructure as code

Each platform is set up with command-line steps a person can run one at a time. Nothing uses Terraform or a similar tool.

**Why:** A reader can follow each step and see what it creates.

### D24. Every GitHub Action is pinned to a commit

A workflow names each action it uses by an exact commit, with the version in a comment beside it.

**Why:** A version tag can be moved to different code. A commit cannot.

## The platforms

### D10. Google Kubernetes Engine

The image runs on an Autopilot cluster. The way in is an Ingress, which Google turns into an HTTP load balancer. The settings are plain Kubernetes files, with no packaging tool such as Helm.

**Why:** On Autopilot, Google runs the machines and bills for what each pod asks for. Plain files show a reader every setting.

### D12. Amazon Elastic Container Service

The image runs on ECS with Fargate: one task behind an Application Load Balancer, in the default network's public subnets. The steps run in a terminal on your own computer, signed in with `aws login`.

**Why:** With Fargate, AWS provides the machine. AWS CloudShell, the terminal in AWS's website, stays closed to a new account until AWS has verified it, which can take weeks.

### D13. Azure, on three platforms

The image runs on Azure Container Apps, Azure App Service, and Azure Kubernetes Service. All three share one resource group and one container registry. The Container Apps app always keeps exactly one copy running.

**Why:** Deleting the one resource group removes everything Azure created. An app that scales down to zero copies would stop writing its heartbeat.

### D14. Azure App Service

App Service takes its settings as options on commands, so it has no settings file. The time a stopping container is given is raised from 5 seconds to 30. The guide uses the Free tier, in the `westus3` region.

**Why:** App Service's own file format for a whole app is infrastructure as code, which D23 rules out. The application takes up to 8 seconds to shut down, longer than the 5-second default. A free trial subscription could not create a paid plan in `centralus`, the region the other Azure platforms use.

### D15. Azure Kubernetes Service

The way in is a Gateway and a route, from the Kubernetes Gateway API, where Google Kubernetes Engine uses an Ingress. The load balancer in front of the gateway is set to keep the caller's address.

**Why:** Microsoft supports its Ingress controller for this service only through November 2026. Without the setting, the application sees the address of a machine in the cluster in place of the caller's.

### D16. Oracle Kubernetes Engine

On Oracle Cloud the image runs on Kubernetes, in a cluster created in Oracle's website with Quick create. That is the one step in any guide that is not a command. The way in is a Kubernetes service of type `LoadBalancer`, set to read HTTP, with no Ingress or Gateway. The registry repository is public.

**Why:** Oracle's simpler service, Container Instances, has no capacity on a free trial. Oracle's load balancer can read HTTP by itself, and reading HTTP is what makes it pass on the caller's address. A public repository lets the cluster pull the image with no stored password.

### D18. Amazon Elastic Kubernetes Service

The cluster runs in EKS Auto Mode. A node pool file allows two machine sizes. The way in is an Ingress, which Auto Mode turns into an Application Load Balancer. The workflow's role is the cluster's administrator.

**Why:** In Auto Mode, AWS starts and patches the machines, and the part that creates load balancers is built in. The other kinds of cluster need that part installed by hand with extra tools. Naming the sizes keeps the cost known, and both sizes are ones a new AWS account on the Free plan may start. The workflow applies objects that belong to the whole cluster, so it needs an administrator's rights.

## The repository

### D25. Names are written in full

File and folder names spell out what they are, such as `deploy-amazon-elastic-kubernetes-service.yml` and `deployment/google-kubernetes-engine/`. None uses an acronym.

**Why:** A reader does not have to look up an abbreviation.

### D26. One folder for each platform

Everything about one platform is in its folder under `deployment/`: a `README.md` that explains the settings files, an `INSTALL.md` with the steps, and the settings files. A platform with no settings file still has a folder, and its `README.md` says why.

**Why:** A reader finds everything about a platform in one place.

### D27. Documents describe the repository as it is

No document records who made a change, when it was made, or the order the work was done in.

**Why:** The git history holds that. A document that mixes history with description goes out of date.
