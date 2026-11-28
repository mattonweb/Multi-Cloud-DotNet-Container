# How the parts fit together

Three pictures for someone who is new to containers. The first shows how code becomes a running application. The second shows what you do once and what you repeat. The third shows where to start.

Each name with a `/` or a file ending is a real folder or file in this repository.

## From code to a running application

```text
BUILD: once for each version of the application
================================================================

        application/  +  Dockerfile  +  .dockerignore
                               |
                               v
                +-----------------------------+
                |  BUILD THE IMAGE            |
                |                             |
                |  .github/workflows/         |
                |  publish-image.yml          |
                +-----------------------------+
                               |
                               |  publish
                               v
                +-----------------------------+
                |  GITHUB CONTAINER REGISTRY  |
                |                             |
                |  Tag:    2026.1128.9        |
                |  Digest: sha256:464a4590... |
                +-----------------------------+
                               |
                               |  the same image, the same digest
                               |
================================================================
DEPLOY: once for each platform, and again for each new version
================================================================
                               |
              +----------------+
              |  copy the image
              v
  +-----------------------+     +------------------------------+
  |  THE CLOUD'S REGISTRY |     |  PLATFORM CONFIGURATION      |
  |                       |     |                              |
  |  The same image.      |     |  deployment/<platform>/      |
  |  Digest unchanged.    |     |                              |
  +-----------------------+     |  - How many copies           |
              |                 |  - Memory and CPU            |
              |                 |  - Health checks             |
              |                 |  - Settings for the app      |
              |                 |  - How requests get in       |
              |                 +------------------------------+
              |                                |
              |  WHAT to run                   |  HOW to run it
              v                                v
  +------------------------------------------------------------+
  |  CLOUD PLATFORM                                            |
  |                                                            |
  |  Pulls the image, applies the configuration, and starts    |
  |  the application in a container.                           |
  +------------------------------------------------------------+
                               |
                               v
                +-----------------------------+
                |  RUNNING APPLICATION        |
                |                             |
                |  at a public address        |
                +-----------------------------+
```

The `Dockerfile` is done with as soon as the image exists. No platform ever sees it.

The image and the configuration reach the platform by two separate paths. The image carries what to run. The files in `deployment/` carry how to run it. Changing a setting needs no new image, and a new image needs no change to the settings.

## What happens once, and what repeats

```text
ONE TIME, BY HAND                         EVERY NEW VERSION, FROM THE ACTIONS TAB
deployment/<platform>/INSTALL.md          .github/workflows/

+------------------------------------+    +------------------------------------+
|  1. Set up the platform:           |    |  3. Publish image:                 |
|     its registry, its permissions, |    |     build, test, and publish       |
|     and its cluster or service.    |    |     a new tag.                     |
+------------------------------------+    +------------------------------------+
                  |                                         |
                  v                                         v
+------------------------------------+    +------------------------------------+
|  2. Deploy the application         |    |  4. Deploy to <platform>:          |
|     the first time, with its       |--->|     copy the image, deploy it,     |
|     settings.                      |    |     and check that it answers.     |
+------------------------------------+    +------------------------------------+

                                          Repeat 3 and 4 for every version.
```

A deploy workflow does not set a platform up. Steps 1 and 2 have to be done first, by hand.

## Where to start

```text
START HERE
    |
    v
1.  Run it on your own computer.

        deployment/local-docker/
    |
    v
2.  Pick the cloud you use. Then pick how much you want to manage.

                       A SERVICE THAT RUNS         KUBERNETES
                       THE CONTAINER FOR YOU       You get a cluster: more to
                       Less to learn               learn, and more control
                       -------------------------   --------------------------
    Google Cloud       google-cloud-run/           google-kubernetes-engine/

    Amazon             amazon-elastic-             amazon-elastic-
                       container-service/          kubernetes-service/

    Microsoft Azure    azure-container-apps/       azure-kubernetes-service/
                       azure-app-service/

    Oracle Cloud       none in this repository     oracle-kubernetes-engine/
    |
    v
3.  Open that folder under deployment/. Read README.md, then follow
    INSTALL.md one step at a time.
    |
    v
4.  When it works by hand, automate it.

        .github/workflows/README.md
```

## Which file does what

| File | What it is | Read when | Read by |
|---|---|---|---|
| `Dockerfile`, `.dockerignore` | The instructions for building the image | A new version is built | Docker, inside the **Publish image** workflow |
| `.github/workflows/publish-image.yml` | The steps that build, test, and publish the image | You start it from the Actions tab | GitHub Actions |
| `deployment/<platform>/*.yaml` | The settings one platform needs to run the image | The application is first deployed, or a setting changes | The platform |
| `.github/workflows/deploy-<platform>.yml` | The steps that put a published image on one platform | You start it from the Actions tab | GitHub Actions |
| `deployment/<platform>/INSTALL.md` | The same steps, written for a person | You set a platform up for the first time | You |

Two of these are easy to mix up, because both end in `.yml` or `.yaml`. A file in `.github/workflows/` is a list of steps for GitHub to carry out. A file in `deployment/` is a list of settings for a cloud platform to apply.

## Common questions

**Does a deploy rebuild the application?** No. A deploy copies an image that already exists and starts it. Only **Publish image** builds.

**Can two platforms run different versions?** Yes. Each deploy workflow takes a tag, so each platform runs whichever published image it was last given.

**How do I know a platform runs the image I published?** Compare digests. **Publish image** reports the digest it pushed, and each deploy checks that the copy in the cloud's registry has the same one.

## Words used in the pictures

| Word | Meaning |
|---|---|
| Image | The packaged application: its files, the runtime it needs, and the command that starts it. It is built once |
| Container | One running copy of an image |
| Registry | A store for images. A platform pulls an image from a registry when it starts a container |
| Tag | A name for an image that a person can read, such as `2026.1128.9` |
| Digest | An image's fingerprint, worked out from its contents. Two images with the same digest are the same image |
| Platform | A cloud service that runs containers |
| Kubernetes | A system that runs containers on a group of machines called a cluster |
| Workflow | A list of steps that GitHub Actions runs |
