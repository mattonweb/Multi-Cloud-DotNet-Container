# CLAUDE.md — Multi-Cloud DotNet Container

## Recent changes (attended edits to this file — read, then carry on)

- **2026-11-10 (attended session with Matt): this file was written and the repository set up.** Nothing here has
  run yet. The solution does not exist until the first session creates it from `docs/SDD.md`; the layout section
  below says where.
- **2026-11-10 (attended session with Matt): the design's open questions were decided** (`docs/SDD.md` section 15).
  Five projects, and the heartbeat Orchestrator references no other project. The solution architecture paragraph
  below now says so.
- **2026-11-10 (attended session with Matt): the first build created the solution**, the `Dockerfile` and
  `docs/INSTALL-local.md`. The layout section below is now what exists, not a plan. `docs/SDD.md` section 14 says
  which unverified items the build confirmed and which still wait on the container.
- **2026-11-10 (attended session with Matt): no views; the application is a JSON API** (`docs/SDD.md`, decision
  D7). `GET /` answers JSON, and the Stack section below says controllers without views.
- **2026-11-11 (attended session with Matt): GitHub Actions workflows, started only by hand** (`docs/SDD.md`
  section 16, decision D9). The working agreement and the layout below now say so.
- **2026-11-11 (attended session with Matt): phase 3 is Google Kubernetes Engine, before AWS** (`docs/SDD.md`
  section 17, decision D10). The layout below adds `deployment/google-kubernetes-engine/`, and the scope list adds `deploy`.
- **2026-11-11 (attended session with Matt): phase 4 is AWS ECS on Fargate behind a load balancer** (`docs/SDD.md`
  section 18, decision D12). The layout below adds `deployment/amazon-elastic-container-service/`, which the `deploy` scope covers.
- **2026-11-16 (attended session with Matt): `docs/INSTALL-local.md` is now `docs/INSTALL-local-docker.md`**, and
  `docs/INSTALL-local-podman.md` is new: the same image with Podman, written from Podman's documentation and not run
  yet (`docs/SDD.md` section 14). Docker stays the tool the image is built with; the layout below names both files.
- **2026-11-16 (attended session with Matt): what the documents are for, ruled by Matt.** An install file shows an
  intern-level developer how to get the application running, and nothing more: no Verify section, no Tear down
  section, and no log of what our own runs showed. It links to the workflow files in `.github/workflows/` instead of
  repeating their steps. `README.md` is a marketing page that is precise and links out to other files; it holds no
  version table. Write every document at an 8th-grade reading level, in precise words, with each paragraph on one
  line (no line breaks inside a paragraph). Do not add those sections back. `docs/INSTALL-aws-ecs.md` has not been
  rewritten this way yet.
- **2026-11-27 (attended session with Matt): Azure is next, on three platforms** (`docs/SDD.md` section 19, decision D13): Container Apps (phase 5), then App Service (phase 6), then Azure Kubernetes Service (phase 7). Phase 5 is designed and its row is in the platform table and the code. Phase 5 is done: Matt ran `docs/INSTALL-azure-container-apps.md` the same day, the app answered and named Azure, and Deploy to Azure Container Apps passed (`docs/SDD.md` section 14). Phase 6, App Service, is done too (`docs/SDD.md` section 20, decision D14): Matt deployed it by hand the same day, the app answered and named App Service, and Deploy to Azure App Service passed. It runs on the Free tier in `westus3` because the free trial had no quota for a plan in `centralus`. It has no folder in `deployment/`; its settings are options on commands. Phase 7, Azure Kubernetes Service, is designed (`docs/SDD.md` section 21, decision D15) and Matt deployed it by hand the same day: the app answered through the gateway and reports the caller's address, once the gateway's service was set to keep it (`deployment/azure-kubernetes-service/gateway.yaml`). Its way in is a Gateway, not an Ingress. Deploy to Azure Kubernetes Service passed too, so phase 7 is done and Azure is finished. Matt's order from here: finish Azure, then Oracle Cloud (phase 8, not designed), then AWS; every platform's resources stay running until all are proven, then everything is torn down together. The `deploy` scope covers `deployment/azure-container-apps/`. AWS (phase 4) stays in progress. The design now names the Kubernetes, container and local process rows of the platform table instead of numbering them, because the new row moved them down.
- **2026-11-27 (attended session with Matt): `docs/HOW-DEPLOYMENT-WORKS.md` is new**, asked for by Matt: a page for every cloud that shows, with two diagrams, how the image is built once and deployed per platform, which file is read when, and what is done once by hand against what a workflow repeats. Keep it free of any one cloud's commands, and update its tables when a platform or a workflow is added.
- **2026-11-28 (attended session with Matt): phase 8 is Oracle Kubernetes Engine** (`docs/SDD.md` section 22, decision D16), and Matt deployed and verified it by hand the same day from `deployment/oracle-kubernetes-engine/` and `docs/INSTALL-oracle-oke.md`. Oracle's simpler container service is closed to the free trial, and the cluster is created in the console, the one install step that is not a command. Matt decided the same day that Oracle gets a deploy workflow signing in with a stored key, the one exception to the no-stored-key rule (decision D17): Matt made the Oracle user `github-deployer`, its key and the five repository secrets the same day, and `.github/workflows/deploy-oracle-kubernetes-engine.yml` passed on its first run (`docs/SDD.md` section 14), so phase 8 is done by hand and by workflow. The key and the auth token are Matt's: never ask to see either. AWS (phase 4) is the one phase left. Pushing to Oracle's registry needs an auth token, a password that stays with Matt: never ask for it, and never write it into a file.
- **2026-11-28 (attended session with Matt): `docs/INSTALL-aws-ecs.md` is rewritten**, in the document style of 2026-11-16 and for a bash terminal on one's own computer (Git Bash on Windows), signed in with `aws login`. AWS CloudShell was still closed to the account 17 days after it was made (`docs/SDD.md` sections 14 and 18, decision D12 as changed). Matt ran the whole file the same day in Git Bash: every step passed, the app answered through the load balancer and named AWS ECS, and a replaced task wrote its `Stopping` line (`docs/SDD.md` section 14). So phase 4 is done by hand. Matt decided the same day that its deploy workflow signs in without a stored key, and the account created the OpenID Connect provider that needs; `.github/workflows/deploy-amazon-elastic-container-service.yml` passed on its second run, once the role's trust policy held the subject with GitHub's numeric IDs, the finding Azure's first run had already given (`docs/SDD.md` sections 14, 16 and 18). So phase 4 is done by hand and by workflow, and every phase is done. Before writing any trust for GitHub's token, read the note at the top of `deploy-azure-container-apps.yml`. What is left is the teardown of every cloud together. On Windows, Docker's password store refuses ECR's password, so the file's Build steps keep that sign-in in a throwaway folder, `docker-config.tmp`. The AWS CLI put 27 skill folders of its own under the user's home `.claude/skills` when it first ran; they are not this repository's. Matt ruled the same day that they stay while this project runs and are deleted when it is complete, with the rest of the teardown.
- **2026-11-28 (attended session with Matt): a ninth phase, Amazon EKS, added by Matt once the eight were done.** It is designed (`docs/SDD.md` section 23, decision D18) and its files are written, `deployment/amazon-elastic-kubernetes-service/` and `docs/INSTALL-aws-eks.md`, from AWS's pages and from read-only answers from the account. Matt decided D18's three choices the same day, taking the recommendations, and then ran the install file by hand: every step ran as written, and the app is confirmed running on EKS (verbs, error routes, logs, the `Stopping` heartbeat). Its deploy workflow, `.github/workflows/deploy-amazon-elastic-kubernetes-service.yml`, passed on its first run the same day, so phase 9 is done both ways. The choices: EKS Auto Mode with one node pool of our own, an Ingress that becomes an Application Load Balancer, and the role `github-deployer` given an access entry for the workflow. The account is on AWS's Free plan, and AWS's printed policy for that plan is not what the account enforces: read the account, not the page (`docs/SDD.md` section 14). All nine phases are now proven, so the teardown of every cloud comes next, one cloud at a time, each starting with a read-only inventory. `README.md` and `docs/HOW-DEPLOYMENT-WORKS.md` list EKS.
- **2026-11-28 (attended session with Matt): file and folder names are written in full, never as an acronym**, by Matt's decision, so a reader months later knows what each one is. Six workflow files and five platform folders were renamed, such as `deploy-aws-ecs.yml` to `deploy-amazon-elastic-container-service.yml` and the folder `gke` to `google-kubernetes-engine` (`docs/SDD.md` section 16 lists them all). The two top folders were renamed too, to say what they hold: `src` became `application/` and `deploy` became `deployment/`. `application/.editorconfig` is still the verbatim house copy and was not edited, so the comment inside it names the house path, `src/.editorconfig`; that is the house file's wording, not a mistake here. The commit scope `deploy` keeps its name. Every platform has a folder under `deployment/`; `google-cloud-run` and `azure-app-service` are empty on purpose and hold only a `.gitkeep`. The labels inside the workflow files, `name:` and the concurrency group, were left as they were. Name a new file or folder the same way. The install files under `docs/` still carry the short names.
- **2026-11-28 (attended session with Matt): this file and the `.claude/` folder are no longer in the repository**, by Matt's decision: GitHub holds only the files that belong to the demo project. Both are listed in `.gitignore` and live only on Matt's computer, so they have no history and no copy elsewhere from that day on. Never add either back with `git add -f`. A change to this file is no longer a commit, so the `charter` and `skills` scopes have nothing left to commit; everything else in this file still binds.

Orientation for Claude Code sessions in this repository. It is **public** and exists for one purpose: one small
ASP.NET Core MVC application, built into one container image, deployed unchanged to several clouds, with a
step-by-step install file for each. It is a placeholder application for checking that a platform is wired correctly:
health probes, log delivery, error handling, and every HTTP verb. Build it so that a stranger can read it: small,
conventional, and explained by its own code, comments and documents.

**`docs/SDD.md` is the design.** Read it in full before writing code. Where this file and the design disagree about
what to build, the design wins and you say so in your final message. Where the design is wrong or silent, stop and
ask; do not fill the gap with a guess. Section 14 of the design lists what was not verified when it was written:
confirm each item as you reach it, and correct the design in the same change.

## Working agreement — Matt commits; you never do

All work happens on `main`, with no feature branches and no pull requests; the workflows in `.github/workflows/`
run only when Matt starts them (`docs/SDD.md` section 16), and you never run them. You change files in the
working tree, build and test, and stop. **Matt reviews the tree and makes every commit himself, under his own
identity.** A hook (`.claude/hooks/git-guardrail`, `handback` profile) denies `git commit`, `git push`, `git merge`,
`git rebase`, `git reset`, forced or destructive forms of the other git commands, and anything that rewrites history.
If it denies a command you were about to run, that is the agreement working, not a defect: do not look for another
way to make the same change.

- **End every session with a drafted commit message** in the form the `devops-git-conventions` skill gives
  (`.claude/skills/devops-git-conventions/references/commit-messages.md`): a Conventional Commits subject of at most
  72 characters, a body that says why, and a last line that names the verification you ran. Put it in your final
  message so Matt can paste it. A drafted message with no verification line means the work was not verified, and
  say so plainly if that is the case.
- **Leave the tree in a state that builds.** If you must stop midway, say exactly which files are half done.
- **Never touch files you did not change.** No reformatting passes, no `dotnet format` across the solution unless the
  session asks for it.
- **Read-only git is always fine:** `status`, `diff`, `log`, `show`, `branch`.

**This repository is public: nothing private goes into it.** No keys, no credentials, no connection strings, no
cloud account identifiers, no project or account numbers, no personal data, no reference to any other person's or
company's internal systems, and nothing copied from a private repository. Sample data is invented and obviously so.
An install file shows a placeholder such as `<your-project-id>` wherever a real value would go. If a request would
put anything of that kind into the tree, decline it and say why.

**You never create, change or delete a cloud resource.** The install files are steps Matt runs himself in his own
accounts. You write and correct the steps from what he reports. Running the application and the container on this
machine is yours to do.

## The one rule of the design

**The code and the image are identical in every environment.** Everything that differs between a developer machine,
a local container and each cloud is an environment variable or a platform setting. A change to `Program.cs`, or a
branch in code on which cloud it is running in, to make one platform work is a defect in the design: raise it before
making it. The platform Adapter reports where the application is running; nothing else in the code decides anything
from it.

## Stack

- .NET 10 SDK (10.0.x is installed on this machine) and C# 14, the versions the house C# skill is written for.
- ASP.NET Core MVC: controllers without views, a JSON API that returns no HTML page. Errors are Problem Details
  (RFC 9457). No views, no Razor Pages, no Blazor, no minimal-API endpoints.
- Logging through `ILogger<T>`, with Serilog as the provider writing one JSON object per line to the console.
- Entity Framework Core over an in-memory SQLite database, created and seeded when the application starts.
- Tests: MSTest, written as the `code-csharp-mstest` skill describes.
- Docker for the image. One `Dockerfile` at the repository root.
- Every package and base image is pinned to one exact version, in the project files, `application/Directory.Build.props`,
  the `Dockerfile` and the workflows. `README.md` lists none of them.

## Layout

```
Dockerfile                                 the one image definition
.dockerignore                              keeps bin, obj, .git, .vs and .claude out of the build context
.github/workflows/
  publish-image.yml                        builds the image once, publishes it to ghcr.io; started by hand
  deploy-<cloud>.yml                       one per cloud: copies the image by digest, deploys it; started by hand
deployment/                                one folder per cloud platform, named in full, never by acronym
  google-cloud-run/                        empty on purpose: the settings are options on a command
  google-kubernetes-engine/                Kubernetes manifests for GKE; the image is filled in when applied
  amazon-elastic-container-service/        the ECS task definition; the image and the role are filled in when applied
  amazon-elastic-kubernetes-service/       Kubernetes manifests for Amazon EKS; the image is filled in when applied
  azure-container-apps/                    the container app's definition; four values are filled in when applied
  azure-app-service/                       empty on purpose: the settings are options on commands
  azure-kubernetes-service/                Kubernetes manifests for AKS; the image is filled in when applied
  oracle-kubernetes-engine/                Kubernetes manifests for Oracle's OKE; the image is filled in when applied
docs/
  SDD.md                                   the solution design
  HOW-DEPLOYMENT-WORKS.md                  the map: build once, deploy per platform, and what each file is for
  INSTALL-local-docker.md                  run it with dotnet, run it with Docker
  INSTALL-local-podman.md                  the same image with Podman, and what differs; not run yet
  INSTALL-<cloud>.md                       one per cloud, added by later phases
application/
  Multi-Cloud Container Solution.slnx      the one solution file
  Directory.Build.props                    house build settings for every project (code-csharp-standards, section 1)
  .editorconfig                            house copy, see below
  MultiCloud.Application.Web/              the MVC host
  MultiCloud.Adapter.Platform/             detects and describes the hosting platform
  MultiCloud.Adapter.Notes/                the in-memory Notes database
  MultiCloud.Orchestrator.Heartbeat/       the background heartbeat
  MultiCloud.Test.Unit/                    the unit tests
```

Inside each class library, only `Configuration/`, `Contracts/` and `ServiceCollectionExtensions` are public; data
types that stay inside are under `DTOs/` or `Entities/`, behavior under `Services/` or `Data/`. The web application
keeps its public data types (the JSON resources and bodies, the session) under `Models/`, the MVC convention, and
groups its behavior by concern: `Controllers/`, `Hosting/`, `Errors/`, `Logging/`, `Json/`, `Mapping/`.
`MultiCloud.Application.Web.http` holds one request for every route.

## Skills: owned by Matt

`.claude/skills/` holds 5 Windows junctions, never copies, each gitignored. They point into the public
[Signalbox](https://github.com/mattonweb/Signalbox) repository, cloned at `C:\Source\Signalbox`; its `REPO-SETUP.md`
explains the mechanism. This repository has no skill of its own.

| Skill | What it governs |
|---|---|
| `code-software-standards` | The language-neutral half of the house code standards, read before the language skill |
| `code-csharp-standards` | House C# rules: file layout, type taxonomy, method shape, the 500-line ceiling, allowed language features. Its enforceable half is `application/.editorconfig` plus the analyzers |
| `code-csharp-mstest` | How tests are written: naming, assertion patterns, structure |
| `dotnet-solution-architecture` | Which projects exist and what each may reference: `{{solution}}.{{kind}}.{{name}}` naming, the four project kinds, the dependency rules, and the public surface of a class library. Read it before creating a project or adding a project reference |
| `devops-git-conventions` | The commit-message form you draft for Matt. Its branch, pull-request and tag sections do not apply here; this repository has no branches and no pipeline |

⛔ **Matt owns every skill. Never edit a file inside one of the five junctions**, however wrong it looks; report the
defect in your final message instead. An edit through a junction lands in Signalbox's working tree.

**Commit scopes (`devops-git-conventions` section 3): one scope per drafted commit, from this list, or none when the
change spans the repository.** `web` (the MVC application), `platform` (platform detection), `heartbeat` (the
background heartbeat), `data` (the Notes database), `tests` (the unit tests), `container` (the `Dockerfile` and
`.dockerignore`), `deps` (package and base-image updates), `docs` (`README.md`, the design and the install files),
`skills` (the junctions and their gitignore lines), `charter` (this file). A scope that is not here is added to this
list in its own commit before the commit that uses it; never invented in the message. A change to the workflows is
type `ci` with no scope; a change to the platform files in `deployment/` alone, the Kubernetes manifests or the ECS task
definition, takes the scope `deploy`.

**The 500-line ceiling (`code-csharp-standards` section 8): the named-exception list for this repository is
EMPTY**, and the repository starts with no files over it. A file that needs to exceed the ceiling gets its entry
here, with its line count and a reason, in the same session that creates it.

**Solution architecture (`dotnet-solution-architecture` section 7): adoption state `conforming`.** The planned
solution holds one Application (`MultiCloud.Application.Web`), two Adapters (`MultiCloud.Adapter.Platform` for the
hosting platform, `MultiCloud.Adapter.Notes` for the one data store), one Orchestrator
(`MultiCloud.Orchestrator.Heartbeat`, which references no other project in the solution) and one test project
(`MultiCloud.Test.Unit`). **One Adapter per data store it owns:** a new entity type joins
`MultiCloud.Adapter.Notes`, never a new project. Each class library exposes only `Configuration/`, `Contracts/` and
`ServiceCollectionExtensions`; controllers stay presentation. A change that would break a dependency rule or make an
internal type public is declined with the reason. No architecture test exists yet. The five-project shape is Matt's
decision D1 (`docs/SDD.md` section 15), provisional until the cloud phases have deployed it.

The house `.editorconfig` (`application/.editorconfig`) and `.gitattributes` are verbatim copies of Signalbox's root files,
applied 2026-11-10. A copy that differs from Signalbox is drift: it is fixed in Signalbox first, never here.

## Session start

1. `git status` and `git log -1` in this repository, so you know what Matt last committed and whether the tree
   already holds uncommitted work from an earlier session. **Uncommitted work is Matt's to commit, not yours to
   discard.** Build on it or ask; never revert it.
2. Read this file and `docs/SDD.md` in full. If a tool's behavior disagrees with either, stop that thread and report
   the surprise in your final message rather than working around it.
3. If the junctioned skills under `.claude/skills/` look stale or missing, say so; Matt pulls Signalbox. Do not pull
   it yourself.
