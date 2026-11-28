# How deployment works

This page explains how the application gets from source code to a running service, and what each file in this repository does along the way. It is the same on every cloud. The commands for one platform are in that platform's install guide; this page is the map.

## The short version

- **The image is built once.** A `Dockerfile` turns the source code into one container image. Every platform runs that same image.
- **Each platform is told how to run it.** The image says *what* to run. A small settings file, or a few options on a command, says *how*: how big, how many copies, which port, which health checks.
- **Setup is done once, by hand.** After that, a new version is two clicks in the GitHub **Actions** tab: publish, then deploy.

## The files and when each one is read

| File | What it is | Read when | Read by |
|---|---|---|---|
| `Dockerfile`, `.dockerignore` | The recipe for the image | A new version is built | Docker, inside the **Publish image** workflow |
| `.github/workflows/publish-image.yml` | The steps that build, test and publish the image | You start it from the Actions tab | A GitHub runner |
| `deployment/<platform>/*.yaml` | The settings one platform needs to run the image | The app is created, or a setting changes | The platform |
| `.github/workflows/deploy-<platform>.yml` | The steps that put a published image on one platform | You start it from the Actions tab | A GitHub runner |
| `docs/INSTALL-<platform>.md` | The same steps written for a person | You set a platform up for the first time | You |

Two of these are easy to mix up because both end in `.yml` or `.yaml`. A file in `.github/workflows/` is a list of steps for GitHub to carry out. A file in `deployment/` is a list of settings for a cloud platform to apply.

## From source code to a running service

```
  BUILD: once for each version
  ----------------------------------------------------------------------

  application/  +  Dockerfile  +  .dockerignore
                         |
                         |   Publish image
                         |   .github/workflows/publish-image.yml
                         v
               +-------------------+
               |     the image     |   stored on ghcr.io
               |   one tag and     |   tag:    2026.1111.5
               |   one digest      |   digest: sha256:1632bb0b...
               +-------------------+
                         |
  DEPLOY: once for each platform, and again for each new version
  ----------------------------------------------------------------------
                         |
                         |   copy, digest unchanged
                         v
               +-------------------+      +--------------------------+
               |  the cloud's own  |      | deployment/<platform>/*.yaml |
               |  registry         |      | size, copies, port,      |
               +-------------------+      | health checks, settings  |
                         |                +--------------------------+
                         |  WHAT to run                |  HOW to run it
                         v                             v
               +----------------------------------------------------+
               |                    the platform                    |
               |      pulls the image and starts the container      |
               +----------------------------------------------------+
                         |
                         v
               the running application, at a public address
```

A **tag** is a name for an image that a person can read, such as `2026.1111.5`. A **digest** is the image's fingerprint, worked out from its bytes. Two images with the same digest are the same image. Every deploy in this repository copies the image without changing its digest, and then runs it by digest, so every platform is known to run the same bytes.

The `Dockerfile` is finished with as soon as the image exists. No platform ever sees it, and no deploy reads it.

## What happens once and what repeats

```
  ONE TIME, BY HAND                      EVERY NEW VERSION, FROM THE ACTIONS TAB
  docs/INSTALL-<platform>.md             .github/workflows/

  +--------------------------------+     +--------------------------------+
  | 1. Set up the platform:        |     | 3. Publish image               |
  |    registry, permissions,      |     |    build, test, push a new tag |
  |    cluster or environment      |     +--------------------------------+
  +--------------------------------+                     |
                  |                                      v
                  v                      +--------------------------------+
  +--------------------------------+     | 4. Deploy to <platform>        |
  | 2. Create the app the first    |     |    copy the tag, deploy its    |
  |    time, with its settings     | --> |    digest, check it answers    |
  +--------------------------------+     +--------------------------------+

                                         Repeat 3 and 4 for every version.
```

| Step | How often | Who does it |
|---|---|---|
| Set up the platform: the registry, the permissions, and the cluster or environment | Once | You, by hand, from the install guide |
| Create the app the first time, with its settings | Once | You, by hand, from the install guide |
| Publish a new image | Once for each version | The **Publish image** workflow |
| Deploy that image | Once for each version, on each platform | That platform's deploy workflow |
| Change a setting, such as the number of copies | Only when you want to | Edit the file in `deployment/`, then apply it again. No new image is needed |

The deploy workflows do not set a platform up. Each one expects the registry, the permissions, and the cluster or service to exist already, and then replaces the running image with a newer one. Each workflow file says at its top what must exist before it runs.

## Why each platform is done by hand first

A deploy workflow is the install guide's steps, automated. A platform gets its workflow only after its steps have been run by hand and found to work ([DECISIONS.md](../DECISIONS.md), D9). When a workflow fails, there are two things that could be wrong: the steps, or the automation. Running the steps by hand first rules out the first one.

## Why the settings are not inside the image

The platform needs the settings before it starts the container, and some of them are not the container's to decide.

- **Which image to pull, and who may pull it.** An image cannot hold the instructions for fetching itself.
- **How much CPU and memory, and how many copies.** The platform hands these out. A program cannot give itself a bigger machine from the inside.
- **Whether the service is public, and which paths to check for health.** These are settings on the platform's front door, outside the container.

Keeping them outside also keeps the image the same everywhere, which is this repository's one rule: the code and the image are identical in every environment, and everything that differs is an environment variable or a platform setting ([SDD.md](SDD.md), section 1). Changing from one copy to two is a settings change. It should not need a new image, and here it does not.

What is the same on every platform does live in the image. The `Dockerfile` names the port, the user the process runs as, and the command that starts it.

## Where each platform keeps its settings

The idea is the same everywhere. The form differs.

| Platform | Where the settings are | When they are applied |
|---|---|---|
| Google Cloud Run | Options on the `gcloud run deploy` command; there is no file, and the README in `deployment/google-cloud-run/` says so | When the service is first created. A later deploy changes only the image |
| Google Kubernetes Engine | `deployment/google-kubernetes-engine/` | Every deploy applies the files again, with the new image filled in |
| AWS ECS on Fargate | `deployment/amazon-elastic-container-service/` | Every deploy registers the file again, with the new image filled in |
| Azure Container Apps | `deployment/azure-container-apps/` | When the app is first created. A later deploy changes only the image |
| Azure App Service | Options on the `az webapp` commands; there is no file, and the README in `deployment/azure-app-service/` says so | When the app is first created. A later deploy changes only the image |
| Azure Kubernetes Service | `deployment/azure-kubernetes-service/` | Every deploy applies the files again, with the new image filled in |
| Oracle Kubernetes Engine | `deployment/oracle-kubernetes-engine/` | Every deploy applies the files again, with the new image filled in |
| AWS Elastic Kubernetes Service | `deployment/amazon-elastic-kubernetes-service/` | Every deploy applies the files again, with the new image filled in |

Some settings files have blanks in them, written like `${IMAGE}`. A blank stands for a value that must stay out of a public repository, such as an account's ID, or one that changes with every version, such as the image's digest. A tool named `envsubst` fills the blanks in just before the file is applied.

## Common questions

**Why do the install guides clone this repository in the cloud's own terminal?** For the settings file in `deployment/`, and nothing else. The cloud's terminal is a separate computer that has none of your files, and the command that creates the app reads the settings file from disk. The source code comes along with the clone and is never used there. Nothing is built in the cloud's terminal.

**Does a deploy rebuild the application?** No. A deploy copies an image that already exists and starts it. Only **Publish image** builds.

**Can two platforms run different versions?** Yes. Each deploy workflow takes a tag, so each platform runs whichever published image it was last given.

**How do I know a platform runs the image I published?** Compare digests. **Publish image** reports the digest it pushed, and each deploy checks that the copy in the cloud's registry has the same one.

## Where to go next

- [Run it on your own machine with Docker](../deployment/local-docker/INSTALL.md)
- [Google Cloud Run](../deployment/google-cloud-run/INSTALL.md)
- [Google Kubernetes Engine](../deployment/google-kubernetes-engine/INSTALL.md)
- [AWS ECS on Fargate](../deployment/amazon-elastic-container-service/INSTALL.md)
- [Azure Container Apps](../deployment/azure-container-apps/INSTALL.md)
- [Azure App Service](../deployment/azure-app-service/INSTALL.md)
- [Azure Kubernetes Service](../deployment/azure-kubernetes-service/INSTALL.md)
- [Oracle Kubernetes Engine](../deployment/oracle-kubernetes-engine/INSTALL.md)
- [AWS Elastic Kubernetes Service](../deployment/amazon-elastic-kubernetes-service/INSTALL.md)
- [The solution design](SDD.md), for why each choice was made
