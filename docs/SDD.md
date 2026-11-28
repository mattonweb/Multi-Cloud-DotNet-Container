# Solution Design: Multi-Cloud DotNet Container

Status: phase 1 (runs locally and in a local container) is built. Written 2026-11-10; its open questions were decided
the same day (section 15). The solution builds, its unit tests pass, and the image passes every acceptance check in
section 13. Section 14 says what the first build confirmed.

## 1. Purpose

One small ASP.NET Core MVC application, built into one container image, that is later deployed unchanged to Google
Cloud Run, Google Kubernetes Engine, two AWS platforms, three Azure platforms and Oracle Cloud. It is a placeholder application: it does nothing useful on its own,
and exists so that a person can check that a platform is wired correctly.

It answers five questions about any environment it is deployed to:

1. Is the application up, and can the platform's health probes reach it?
2. Are the application's log lines arriving in the log system (for example Splunk), and from which run of which
   instance?
3. Do errors raised by the application reach the log system, and can a caller tell an application error from one
   returned by a firewall or proxy in front of it?
4. Does the network path allow every HTTP verb through?
5. Where does the application think it is running?

The rule that shapes the design: **the code and the image are identical everywhere. Everything that differs between
environments is an environment variable or a platform setting.** A change to `Program.cs` to suit one cloud is a
defect in the design, and is raised before it is made.

## 2. Phases

| Phase | Deliverable | State |
|---|---|---|
| 1 | The solution, the Dockerfile, and `docs/INSTALL-local-docker.md`. Runs with `dotnet run` and with `docker run`. `docs/INSTALL-local-podman.md`, added 2026-11-16, builds and runs the same image with Podman; not run yet (section 14). | This document |
| 2 | Google Cloud Run, with `docs/INSTALL-gcp-cloud-run.md` | Done: deployed by hand and by its workflow, and confirmed, on 2026-11-11 (section 14); not designed here |
| 3 | Google Kubernetes Engine, with `docs/INSTALL-gcp-gke.md` | Done: deployed by hand and by its workflow, and confirmed, on 2026-11-11 (sections 14, 17) |
| 4 | AWS ECS on Fargate, with `docs/INSTALL-aws-ecs.md` | Done: deployed by hand and by its workflow, and confirmed, on 2026-11-28 (sections 14, 18) |
| 5 | Azure Container Apps, with `docs/INSTALL-azure-container-apps.md` | Done: deployed by hand and by its workflow, and confirmed, on 2026-11-27 (sections 14, 19) |
| 6 | Azure App Service, running the image as a custom container, with `docs/INSTALL-azure-app-service.md` | Done: deployed by hand and by its workflow, and confirmed, on 2026-11-27 (sections 14, 20) |
| 7 | Azure Kubernetes Service, with `docs/INSTALL-azure-aks.md` | Done: deployed by hand and by its workflow, and confirmed, on 2026-11-27 (sections 14, 21) |
| 8 | Oracle Kubernetes Engine, on Oracle Cloud, with `docs/INSTALL-oracle-oke.md` | Done: deployed by hand and by its workflow, and confirmed, on 2026-11-28 (sections 14, 22). The workflow signs in with a stored key (decision D17) |
| 9 | Amazon EKS, with `docs/INSTALL-aws-eks.md` | Done: deployed by hand and by its workflow, and confirmed, on 2026-11-28 (sections 14, 23), with the three choices Matt decided that day (decision D18) |

**The order from here, set by Matt on 2026-11-27:** Azure is finished first, then Oracle Cloud, then AWS (phase 4, finished on 2026-11-28). Every platform's resources are left running until all of them are proven, so that one image, from one `Dockerfile`, can be shown on every platform at once. Then everything is torn down together. **Added by Matt on 2026-11-28, once the eight were done:** a ninth phase, Amazon EKS, a second way to run the image on AWS and the fourth Kubernetes. The teardown waited for it; it was finished the same day, so all nine are proven and the teardown comes next.

Each later phase adds an install file and whatever platform settings it needs. Each install file is written as
plain command-line steps a person can follow by hand, and ends with a section recording what was different on that
platform. A cloud's GitHub Actions deploy workflow comes after its manual steps work, and automates exactly those
steps (section 16); infrastructure-as-code, if it comes at all, comes after that.

**Out of scope for phase 1:** any cloud resource, Terraform, a GitHub Actions pipeline, a log sink other than the
console, the OpenTelemetry SDK, sign-in, cookies, and any storage that outlives the process.

## 3. Solution layout

```
Dockerfile                                 the one image definition
.dockerignore
docs/
  SDD.md                                   this document
  INSTALL-local-docker.md                  phase 1: run it with dotnet, run it with Docker
  INSTALL-local-podman.md                  the same image with Podman, and what differs
application/
  README.md                                what the application does: its routes, settings and stack (added 2026-11-28)
  Multi-Cloud Container Solution.slnx      the one solution file
  Directory.Build.props                    house build settings (already in the repository)
  .editorconfig                            house C# style (already in the repository)
  MultiCloud.Application.Web/              the MVC host: composition root, controllers, logging setup
  MultiCloud.Adapter.Platform/             detects the hosting platform and describes it
  MultiCloud.Adapter.Notes/                the in-memory Notes database and its create, read, update, delete
  MultiCloud.Orchestrator.Heartbeat/       the background heartbeat
  MultiCloud.Test.Unit/                    MSTest unit tests
```

The root namespace is `MultiCloud`. Project kinds, naming, dependency directions and what each class library may
make public follow the `dotnet-solution-architecture` skill; the adoption state is `conforming` from the first
commit.

| Project | Kind | Why it is its own project | May reference |
|---|---|---|---|
| `MultiCloud.Application.Web` | Application | The host. Loads configuration, builds each options object, calls each registration, holds the controllers. No application logic. | The three below |
| `MultiCloud.Adapter.Platform` | Adapter | The hosting platform is an external system. Each platform announces itself differently; this project translates all of them into one contract. | Nothing in the solution |
| `MultiCloud.Adapter.Notes` | Adapter | Owns one data store, the in-memory `Notes` database. | Nothing in the solution |
| `MultiCloud.Orchestrator.Heartbeat` | Orchestrator | A scheduled task is an entry point, and entry points live in Orchestrators. | Nothing in the solution |
| `MultiCloud.Test.Unit` | Test | | Any |

> **Decision D1 (section 15): five projects.** The shape first agreed was one Application, one Adapter for the
> database, and one test project. This design adds `MultiCloud.Adapter.Platform` and
> `MultiCloud.Orchestrator.Heartbeat`, because the architecture skill puts a scheduled task in an Orchestrator and an
> external system behind an Adapter. The alternative keeps both inside the Application as hosting concerns, under
> `Platform/` and `Heartbeat/` folders: two fewer projects, and a recorded departure from the skill. It is revisited
> if a cloud phase shows the split costs more than it gives.

### Precedent to read before writing code

The repository `Razor-Pages-With-HTMX` (same owner, public, cloned beside this one at `C:\Source\HTMX`) is the
existing solution of the same shape. Read these before creating the matching piece here, and build on their form:

- `src/HTMX.Adapter.Customers/Data/InMemoryDatabase.cs`: the SQLite in-memory database kept alive by one open
  connection. `MultiCloud.Adapter.Notes` uses the same pattern.
- `src/HTMX.Adapter.Customers/ServiceCollectionExtensions.cs` and its `Configuration/` and `Contracts/` folders: the
  public surface of an Adapter.
- The three `.csproj` files and `src/Directory.Build.props`: how little a project file needs to state.
- `src/HTMX.Test.Unit/`: test naming and structure, and the use of a fake `TimeProvider`.

## 4. The web application

MVC controllers without views: the application is a JSON API and returns no HTML page (decision D7). Every answer
is JSON, an error as Problem Details, except the two probes' plain text. No views, no Razor Pages, no minimal-API
endpoints. Every controller carries `[ApiController]`.

### 4.1 Routes

| Verb | Route | Action | Answer |
|---|---|---|---|
| GET | `/` | `HomeController.Index` | 200, JSON, section 4.2 |
| GET | `/healthz/ping` | `HealthController.Ping` | 200, `text/plain`, body `up` |
| GET | `/healthz/ready` | `HealthController.Ready` | 200 `ready`, or 503 `not ready` |
| GET | `/healthz/error/500` | `DiagnosticsController.Error500` | Throws. 500 problem details |
| GET | `/healthz/error/403` | `DiagnosticsController.Error403` | Throws. 403 problem details |
| GET | `/api/notes` | `NotesController.List` | 200, JSON array |
| GET | `/api/notes/{id}` | `NotesController.Read` | 200, or 404 |
| HEAD | `/api/notes/{id}` | `NotesController.Exists` | 200 or 404, no body |
| OPTIONS | `/api/notes` | `NotesController.Options` | 204 with an `Allow` header |
| POST | `/api/notes` | `NotesController.Create` | 201 with a `Location` header |
| PUT | `/api/notes/{id}` | `NotesController.Replace` | 200, or 404 |
| PATCH | `/api/notes/{id}` | `NotesController.Change` | 200, or 404 |
| DELETE | `/api/notes/{id}` | `NotesController.Delete` | 204, or 404 |

Every URL is lower case.

The probes and the error routes share the `/healthz` prefix but are two controllers. As one, SonarAnalyzer's S6960
found two responsibilities in it, and the build failed: the probes depend on the host's state, the error routes on
the `Diagnostics` setting. The routes are unchanged.

### 4.2 The root route

One JSON document, `application/json`, that says where the application thinks it is running. It holds:

- `service`, `version` and `environment`: the application's name, as `service.name` gives it, its version, and the
  host environment's name.
- `session`: the session identifier and when the session started (section 7).
- `platform`: the platform as section 5 describes it. A value the platform does not supply is `null`.
- `request`: the request as the application sees it, its scheme, host and remote address. Behind a platform's proxy
  these show whether forwarded headers are being honored.
- `routes`: every GET route above.

### 4.3 Health routes

- **`/healthz/ping` has no dependencies and never will.** It returns the constant text `up`. It is what an outside
  monitor such as Dynatrace calls. If it checked a dependency, one failing dependency would make every instance look
  dead at once. Say so in a comment on the action.
- **`/healthz/ready`** answers whether this instance should receive traffic. In phase 1 it returns `ready` once the
  host has finished starting and `not ready` with 503 once the host has begun stopping. The 503 is expected to be
  brief: soon after the stop signal the server stops accepting connections, and from then on a probe fails to
  connect instead. Either answer takes the instance out of rotation. A platform that needs a longer drain gets it
  from a platform setting, such as a pre-stop hook or a deregistration delay, decided in that platform's phase; never
  from a delay in code (decision D5). The action carries a comment marking where dependency checks are added later.
- **The two error routes exist to prove that an error comes back as JSON a client can read**: Problem Details, as RFC
  9457 (formerly RFC 7807) defines it, with the media type `application/problem+json`. A client that expects JSON
  gets JSON, from the application, through whatever stands in front of it. They also prove error handling and error
  logging end to end. `Error500` throws an ordinary exception. `Error403` throws the application's own exception type
  that carries a status code (ASP.NET Core has no built-in one). Both are caught by one global exception handler
  (section 4.4).
- **The error routes are on by default.** `Diagnostics:ErrorRoutesEnabled` defaults to `true`, in every environment.
  A setting can turn them off: when `false`, both routes answer 404, itself Problem Details, and throw nothing.

### 4.4 Cross-cutting behavior

- **Exception handling.** One `IExceptionHandler` with problem details. An exception carrying a status code is
  answered with that status and logged as a warning; anything else is answered with 500 and logged as an error with
  the exception. The problem details body includes the session identifier.
- **Errors the framework answers itself are Problem Details too.** A route that does not exist (404) and a verb a
  route does not take (405) would otherwise go out with no body, which a browser dresses up as its own HTML page. The
  status code pages middleware writes Problem Details into every error response that has no body, so every error is
  `application/problem+json`. Found by Matt under `dotnet run`, after decision D7.
- **Response headers on every response.** `X-Session-Id` (the session identifier) and `X-Platform` (the platform
  name). A 403 or a 500 without these headers did not come from the application.
- **Request logging.** One log line per request, written after the response, with verb, path, status and duration.
  `/healthz/ping` and `/healthz/ready` are left out, because probes call them every few seconds. The error routes
  are not left out.
- **Forwarded headers.** Every target platform ends HTTPS at a proxy in front of the container. The application
  honors `X-Forwarded-For` and `X-Forwarded-Proto`. In phase 1 this is switched on by an environment variable set in
  the image, not by code. How many entries of `X-Forwarded-For` to trust, counted from the right, is the setting
  `ForwardedHeaders:ForwardLimit`, one per proxy the platform puts in front: 1 by default, 2 on GKE (decision D11).
- **No HTTPS redirection and no HSTS in the application.** The platform owns HTTPS.
- **Port.** When the environment variable `PORT` is set, the application listens on that port on all interfaces.
  When it is not, the framework default applies: 8080 in the container image, the launch profile on a developer
  machine.
- **Shutdown.** The host's shutdown timeout is read from `Host:ShutdownTimeoutInSeconds`, default 8. Platforms send
  a stop signal and then kill the process after a grace period; the shortest of the three is about 10 seconds.
- **Nothing that needs shared state between instances:** no cookies, no anti-forgery tokens, no session state, no
  data protection keys.

> **No views, and so no data protection key (decisions D6 and D7, section 15).** The first container run found that
> MVC's views register ASP.NET Core data protection, and that the host then created a key at startup that nothing
> used: it was written to `/home/app/.aspnet/DataProtection-Keys`, with two warnings that broke acceptance check 8.
> Quieting them in configuration (D6) was decided, then withdrawn the same day when the views went (D7): MVC without
> views registers no anti-forgery and no data protection, and the container writes no key and logs no warning.

## 5. Platform detection (`MultiCloud.Adapter.Platform`)

One contract: read the platform description. The description holds the platform name, the cloud provider, the
cloud platform, the region, the name of the deployed service, its revision, and the name of this instance. A value
the platform does not supply is absent, never guessed.

The platform name is for people: the root route and the `X-Platform` header show it. The cloud provider and cloud
platform are for log systems: they hold OpenTelemetry's well-known values for the `cloud.provider` and
`cloud.platform` attributes (section 7), and are absent on a row that has no well-known value (decision D3). A
cluster found through `KUBERNETES_SERVICE_HOST` may be anyone's Kubernetes, not only Google's, so that row sets
neither; phase 3 decides whether Google Kubernetes Engine can be told apart without a network call.

Detection reads environment variables only. No network call in phase 1. Environment variables are read through an
injected abstraction so tests supply their own.

| Checked in this order | Variable that identifies it | Platform name | Cloud provider / cloud platform | Other values, where the platform supplies them |
|---|---|---|---|---|
| 1 | `K_SERVICE` | Google Cloud Run | `gcp` / `gcp_cloud_run` | Service `K_SERVICE`, revision `K_REVISION` |
| 2 | `ECS_CONTAINER_METADATA_URI_V4` | AWS ECS | `aws` / `aws_ecs` | Region `AWS_REGION` |
| 3 | `CONTAINER_APP_NAME` | Azure Container Apps | `azure` / `azure.container_apps` | Service `CONTAINER_APP_NAME`, revision `CONTAINER_APP_REVISION`, instance `CONTAINER_APP_REPLICA_NAME` |
| 4 | `WEBSITE_SITE_NAME` | Azure App Service | `azure` / `azure.app_service` | Service `WEBSITE_SITE_NAME`, region `REGION_NAME`, instance `WEBSITE_INSTANCE_ID` |
| 5 | `KUBERNETES_SERVICE_HOST` | Kubernetes | absent | Instance `HOSTNAME` (the pod name) |
| 6 | `DOTNET_RUNNING_IN_CONTAINER` | Container, platform not identified | absent | Instance `HOSTNAME` |
| 7 | none of the above | Local process | absent | Instance: the machine name |

**These variable names are from memory and are not verified.** Phase 1 can only prove the last two rows. Each cloud
phase checks its own row against what the platform actually sets and corrects this table and the code together.

The Azure Container Apps row was added on 2026-11-27 from Microsoft's documentation, not from memory, and is still to be seen in a running replica (section 14). It sits above the Kubernetes row because Container Apps runs on Kubernetes, and a replica may carry that row's variable as well. Adding it moved the three rows below it down by one, so the rest of this document names those rows instead of numbering them.

The Azure App Service row was added the same day, also from Microsoft's documentation, and is still to be seen in a running container (section 14). Microsoft's page lists its three variables for apps in general and does not say whether a custom container receives them.

Public surface: `Configuration/`, `Contracts/` and `ServiceCollectionExtensions`, nothing else.

## 6. The heartbeat (`MultiCloud.Orchestrator.Heartbeat`)

A hosted background service that writes a heartbeat log message through `ILogger`. It is how a person confirms that
log lines are reaching a log system, and tells one run of the application from the next.

| Kind | When | Sequence |
|---|---|---|
| `Started` | Once, as soon as the service starts. Nobody waits a full interval for the first line. | 0 |
| `Running` | Every `Heartbeat:WaitInSeconds` seconds after that | 1, 2, 3 and so on |
| `Stopping` | Once, when the host signals shutdown | The next number |

All three kinds have the same shape, so one search finds the whole life of a session. Each carries the kind, the
sequence number, the seconds since the session started, the configured wait, the .NET runtime version and the
operating system description. The session, version, environment and platform values are already on every log line
(section 7), so the heartbeat does not repeat them in its own message.

- **`Heartbeat:WaitInSeconds`** defaults to 600. A value below 1 stops the application at startup with a message
  that names the setting.
- **The sequence number is how a dropped message is noticed:** a gap in the numbers for one session.
- **A `Stopping` line is only written on a polite shutdown.** A container that is killed writes none. A `Started`
  line from a new session with no `Stopping` line from the one before is the sign of that.
- **The heartbeat never writes environment variables or configuration values wholesale.** They can hold secrets.
- **Testability.** The timing uses the injected `TimeProvider`, so a test advances a fake clock. The code that
  composes and writes one heartbeat is separate from the loop that decides when.
- The host constructs the options object, including the time the session started, and passes it to the
  registration. The project does not read configuration itself.
- **The project references nothing else in the solution** (decision D2). It needs the session's start time for the
  seconds-since-start value and nothing more: the session identifier and the platform reach every log line through
  the enricher (section 7). The session type belongs to `MultiCloud.Application.Web`, and only its start time
  crosses into this project.

## 7. Logging and the session

- **Serilog is the logging provider.** Application code logs through `ILogger<T>` only. Serilog's own static logger
  appears in `Program.cs` alone, for the bootstrap logger and the final flush.
- **One sink by default: the console, one JSON object per line.** Every target platform collects standard output.
  Sending logs to Splunk or anywhere else is a platform setting in a later phase, or a Serilog sink added through
  configuration; no log system's package is referenced in phase 1.

- **Every line carries a `severity` a log system can read** (decision D8). One line is one JSON object: `time`,
  `severity` (`DEBUG`, `INFO`, `WARNING`, `ERROR` or `CRITICAL`, from Serilog's Verbose and Debug, Information,
  Warning, Error and Fatal), the rendered `message`, and, when they exist, the `exception`, `traceId` and `spanId`;
  then every property of the event. The names are generic, so no log system is named in the code; Cloud Logging, among
  others, reads `severity` and shows `message` as the entry's summary.

> **Decision D8 (section 15), found by the first Cloud Run deploy.** Cloud Logging received every line, but none
> carried a severity: `RenderedCompactJsonFormatter` writes the level as `@l` and leaves it out for Information, and
> Cloud Logging reads it from `severity`, so a severity filter or an alert on errors missed the application's errors.
> The shape above is a Serilog.Expressions template, written once in `Logging/JsonLogFormat.cs` so it can be tested.
> The `Serilog` configuration section names it for the console, and the bootstrap logger uses it too, so a failure
> while starting is `CRITICAL` with its exception. A Google-specific formatter package was not an option: the design
> references no log system's package, and the code must not know which cloud it is in.
- **Serilog is configured from configuration** (`Serilog` section), so a level or a sink changes without a code
  change.
- **A bootstrap logger** exists before the host is built, so a failure during startup is logged. The log is flushed
  in a `finally` block as the process exits.
- **The session.** `Program.cs` creates one session when the process starts: a version 7 UUID and the start time.
  A session is one run of one instance of the application. It is not a user's session. The session type lives in
  `MultiCloud.Application.Web`; the heartbeat receives only its start time (section 6).
- **Every log line is enriched** with the properties below. The names are OpenTelemetry's semantic convention names,
  so a log system that knows those conventions recognizes them.

| Property | Value |
|---|---|
| `service.name` | `multi-cloud-dotnet-container` |
| `service.version` | The application's informational version, the same under `dotnet run` and in the image |
| `service.instance.id` | The session identifier |
| `deployment.environment.name` | The host environment name |
| `cloud.provider` | OpenTelemetry's well-known value from platform detection (section 5), when known |
| `cloud.platform` | OpenTelemetry's well-known value from platform detection (section 5), when known |
| `cloud.region` | From platform detection, when known |
| `host.name` | The machine name, which in a container is the container's host name |

These are set by an enricher, not through message templates, because a message template property name cannot
contain a dot. Confirm the names against the published conventions when writing the enricher, and record any that
differ.

- **`service.version` is the same in every build** (decision D4). The .NET SDK appends the source control commit to
  the informational version by default. The image is built without `.git` in its context, so it would report a
  different version from `dotnet run` on the same tree. `MultiCloud.Application.Web` turns that suffix off, so the
  version is the one its project file sets. Recording the commit in the version belongs to a pipeline, and there is
  none.

## 8. The Notes database (`MultiCloud.Adapter.Notes`)

Exists so that every HTTP verb has something real to do.

- Entity Framework Core over SQLite in memory, held open by one connection for the life of the process, as the
  precedent does it. Created and seeded with three invented notes at startup. Nothing is written to disk.
- A note has an identifier assigned by the database, a text (required, 1 to 200 characters), a done flag, and the
  times it was created and last changed, in UTC.
- PUT replaces the text and the done flag and requires both. PATCH changes whichever of the two it is given.
- POST requires the text; the done flag is false when left out. Every PUT and PATCH marks the note changed now, even
  when the values sent are the ones it holds. OPTIONS `/api/notes` answers `Allow: GET, POST, OPTIONS`, the verbs that
  route itself answers. (Written by the first build where the design was silent; to be confirmed.)
- A request that fails validation is answered 400 with problem details.
- **The data lives inside one process.** With two instances behind a load balancer, a note created on one is absent
  on the other, and a restart empties it. That is expected; the `X-Session-Id` header on each response shows which
  instance answered. Say so in the install files.
- Public surface: `Configuration/`, `Contracts/` and `ServiceCollectionExtensions`. The database context, the
  entity and the service are internal.

## 9. Configuration

Every setting has a default in `appsettings.json` and is overridden by an environment variable, with `__` standing
for `:`.

| Setting | Environment variable | Default | Meaning |
|---|---|---|---|
| `Heartbeat:WaitInSeconds` | `Heartbeat__WaitInSeconds` | `600` | Seconds between `Running` heartbeats |
| `Diagnostics:ErrorRoutesEnabled` | `Diagnostics__ErrorRoutesEnabled` | `true` | Whether the two error routes throw or answer 404 |
| `Host:ShutdownTimeoutInSeconds` | `Host__ShutdownTimeoutInSeconds` | `8` | How long the host waits for work to finish on shutdown |
| `ForwardedHeaders:ForwardLimit` | `ForwardedHeaders__ForwardLimit` | `1` | How many entries of `X-Forwarded-For`, counted from the right, to trust: one per proxy in front (decision D11) |
| `Notes:DatabaseName` | `Notes__DatabaseName` | `Notes` | Name of the in-memory database |
| `Serilog:*` | `Serilog__*` | Console, JSON, `Information` | Levels and sinks |
| (none) | `PORT` | not set | Port to listen on, when the platform supplies one |

No setting is a secret, and no secret is needed in phase 1.

## 10. The container image

- `Dockerfile` at the repository root, two stages: the .NET 10 SDK image builds and publishes
  `MultiCloud.Application.Web` in Release; the ASP.NET Core 10 runtime image runs it.
- Project files and `Directory.Build.props` are copied and restored before the source, so a source change does not
  repeat the restore.
- `application/.editorconfig` is in the build context, so the analyzers behave in the image build as they do on a developer
  machine. Warnings are errors in both.
- The process runs as the image's non-root user.
- Port 8080 is exposed.
- The image sets the environment variable that switches forwarded headers on.
- `.dockerignore` keeps `bin`, `obj`, `.git`, `.vs` and `.claude` out of the build context.
- The image is built for `linux/amd64`. Tests are not run in the image build.

## 11. Tests

MSTest, written as the `code-csharp-mstest` skill describes. Unit tests only in phase 1.

- Platform detection: one test per row of the table in section 5, including its cloud provider and cloud platform
  values, the order of the checks, and absent values.
- Heartbeat: the three kinds, the sequence, the first line without waiting, the interval under a fake clock, and
  the rejected setting.
- Notes: each operation, the validation rules, and the not-found answers.
- Health controller: ping, and ready in each host state. Diagnostics controller: the error routes with the setting
  on and off. Home controller: the application, session, platform and request the root route reports.
- Exception handler: the status-carrying exception and the ordinary one.

`MultiCloud.Application.Web` also holds a `.http` file with one request for every route in section 4.1, so every
verb can be sent from Visual Studio.

## 12. Documents the first session writes

- `docs/INSTALL-local-docker.md` (named `INSTALL-local.md` until 2026-11-16), with these headings, which every later
  install file repeats: Prerequisites, One-time setup, Build, Run, Verify, Tear down, What is different here. The
  Verify section gives a `curl` command for every route and verb.
- `README.md`: replace the placeholder sections with the routes, the settings, and the exact version of every
  package and base image chosen.

**Changed by Matt on 2026-11-16.** An install file now shows how to get the application running and stops there: the
Verify and Tear down sections were removed from the local and Google Cloud files, and the files link to the workflows
instead of repeating their steps. `README.md` is now an overview that links to other files and lists no versions. The
versions are in the project files, `application/Directory.Build.props`, the `Dockerfile` and the workflows.

**Changed by Matt on 2026-11-28.** The README is two files. `README.md` at the root is about the project: what it is, which platforms it runs on, and where each file is. `application/README.md` is about the application itself: what it does, its HTTP API, its settings and its stack. The root file links to it and does not repeat it.

## 13. Acceptance for phase 1

Run by Matt, against the container, not against `dotnet run`, because the image is the deliverable. Start it with
`Heartbeat__WaitInSeconds=15`.

If the image does not build, the container does not start, or the port cannot be reached, the checks below did not
run. That is a build or setup failure to fix first, not a failed check.

| # | Check | Passes when |
|---|---|---|
| 1 | Build and test the solution | No warnings, no errors, every test passes |
| 2 | Inspect the running container's user | It is not root |
| 3 | GET `/healthz/ping` | 200 and the body is exactly `up` |
| 4 | Compare the `X-Session-Id` header from check 3 with the first heartbeat in `docker logs` | The log line is one JSON object, its kind is `Started`, and its `service.instance.id` equals the header |
| 5 | Wait 30 seconds and read the logs | `Running` heartbeats with sequence 1 and 2, about 15 seconds apart |
| 6 | `docker stop`, then start a new container | The old logs end with a `Stopping` heartbeat; the new container has a different session identifier |
| 7 | GET both error routes | 500 with an error log line holding the exception; 403 with a warning log line; both are `application/problem+json` with `type`, `title`, `status` and `sessionId`, and carry `X-Session-Id` |
| 8 | Restart with `Diagnostics__ErrorRoutesEnabled=false` and GET both error routes | 404 for both, and no error or warning log line |
| 9 | Send POST, GET, HEAD, PUT, PATCH, OPTIONS and DELETE to the notes routes, then GET the deleted note | 201, 200, 200, 200, 200, 204, 204, then 404 |
| 10 | Read the request log after checks 3 to 9 | The notes and error requests are logged; no ping or ready request is |
| 11 | GET `/` in the container, then under `dotnet run` | JSON whose `platform.name` is "Container, platform not identified" in the first and "Local process" in the second |
| 12 | GET a route that does not exist, and DELETE `/healthz/ping` | 404 and 405, each `application/problem+json` with `sessionId`; never an empty body |

Check 4 is the one that matters most: it proves in one step that the session identifier, the enrichment, the
heartbeat and the response header all come from the same run.

## 14. Not verified when this was written

Written from memory or from design, and to be confirmed by the session that builds it. Anything in this list that
turns out different is corrected here in the same change that discovers it.

**Confirmed by the first build, 2026-11-10:**

- **Serilog accepts dotted property names from an enricher** and the JSON formatter writes them as plain
  top-level JSON keys, such as `"service.instance.id":"…"`.
- **The OpenTelemetry names and values exist** in the semantic conventions registry (`open-telemetry/semantic-conventions`,
  `model/`, main branch): `service.name`, `service.version`, `service.instance.id` and `deployment.environment.name` are
  stable; `cloud.provider`, `cloud.platform`, `cloud.region` and `host.name` are still marked development. The values
  `gcp`, `aws`, `gcp_cloud_run` and `aws_ecs` are all listed.
- **The SDK appends the commit to the informational version by default** (an assembly built from this tree without
  the setting reports `1.0.0+61cc46e…`), and `IncludeSourceRevisionInInformationalVersion` set to `false` turns it off
  (`MultiCloud.Application.Web` reports `0.1.0`).
- **The last two rows of the platform table**: under `dotnet run` the platform is "Local process", named by the machine;
  in a local container it is "Container, platform not identified", named by the container's host name.
- **A build with no `.git` in its context raises no warning**: the image builds with warnings as errors and prints
  none.
- **`ASPNETCORE_FORWARDEDHEADERS_ENABLED=true` switches forwarded headers on.** In the container, a request from
  Docker's gateway with `X-Forwarded-Proto: https` and `X-Forwarded-For: 203.0.113.7` is seen as https from
  203.0.113.7, so it is not limited to a proxy on the loopback address.
- **The SQLite native library loads in the ASP.NET Core 10.0.14 runtime image as the non-root user** (uid 1654): the
  Notes database is created and every verb answers.
- **The 503 window on shutdown is too short to see.** Probing `/healthz/ready` about every 0.2 seconds through Docker's
  port forward, the answers went from 200 straight to refused connections; `docker stop` took 1.3 seconds and the
  `Stopping` heartbeat was written. A platform's probe sees the instance go away either way (decision D5).

**Confirmed on Google Cloud Run, 2026-11-11:**

- **Row 1 of the platform table.** Cloud Run sets `K_SERVICE` and `K_REVISION`; the root route reported "Google Cloud
  Run", `gcp`, `gcp_cloud_run`, the service and the revision, and no region or instance, as the table says.
- **Forwarded headers are trusted behind Google's front end.** The root route reported the scheme as `https`, though
  the container speaks plain HTTP, and the caller's public address as the remote address.
- **`PORT` works**: Cloud Run sets it and the application listened on it.
- **Google's front end passes the application's error bodies through**: 500, 403 and 404 arrived as
  `application/problem+json` with `X-Session-Id`.
- **The heartbeat keeps time while idle, with CPU given only during requests** (Cloud Run's default). One instance
  wrote `Running` 1 to 17 a minute apart, with no gap, though no request arrived after its first three minutes.
- **An instance Cloud Run stops writes its `Stopping` line.** About 15 minutes after its last request, Cloud Run
  stopped the idle instance, and its last line was `Stopping` with the next number: Cloud Run sends a polite stop
  signal, and the 8-second shutdown timeout is long enough.
- **Cloud Logging reads decision D8's `severity` and `message`.** On the first revision deployed with them, the 500's
  lines arrived as `ERROR`, the 403's refusal as `WARNING`, and the heartbeats and startup lines as `INFO`, each with
  its message as the entry's summary.
- **Kestrel warns when Cloud Run withholds CPU.** Between startup and the first request, Kestrel's own one-second
  timer, which it calls its heartbeat and which is not the application's, ran 3.5 seconds late, and Kestrel logged
  a `WARNING` about thread pool starvation when the request arrived. It is the effect of CPU given only during
  requests, harmless, and a platform setting (startup CPU boost, or CPU always allocated) would remove it.

**Confirmed by the workflows, 2026-11-11** (section 16):

- **Publish image publishes one image manifest.** Its first run built and tested everything, then `ghcr.io` refused
  the push with `denied`: the runner's Docker (Ubuntu 26.04) adds a provenance attestation by default, which turns the
  push into a manifest list, and `ghcr.io` reads the source label that links a new package to its repository from the
  image itself. Built with no attestation, the second run published `2026.1111.2`, the digest it read back matching
  the one the registry reported.
- **Deploy to Google Cloud Run deploys the published bytes.** Its first run, with the tag left blank, chose
  `2026.1111.2` from `ghcr.io`, signed in through Workload Identity Federation, copied the image to Artifact Registry
  with its digest unchanged (`docker buildx imagetools create --prefer-index=false`), deployed that digest as a new
  revision, and checked that the revision answered. The project's ID and number showed masked throughout the log.
- **Deploy to Google Kubernetes Engine deploys the published bytes, and the caller is reported.** Its first run, with
  the tag left blank, chose `2026.1111.5`, the first image that reads `ForwardedHeaders:ForwardLimit`, and copied it
  to Artifact Registry with its digest unchanged. Applying `deployment/google-kubernetes-engine/` changed only the deployment; the rollout
  replaced the pod in about 20 seconds, and the new pod ran the copied digest. Through the load balancer, the new pod
  answered the first request, reporting "Kubernetes" and the runner's own public address as the caller's. The
  project's ID and the load balancer's address showed masked throughout the log. Checked from Cloud Shell afterward:
  Artifact Registry held the tag with the publish run's digest; the deployment named the image by that digest and
  set `ForwardedHeaders__ForwardLimit` to 2; one pod ran it; the root route reported Cloud Shell's address as the
  caller's; and the pod the rollout replaced wrote `Stopping` as the rollout finished.
- **The default of 1 leaves Cloud Run as it was.** Deploy to Google Cloud Run deployed `2026.1111.5` as a new revision.
  The service sets no `ForwardedHeaders__ForwardLimit`, and the root route reported `https` and Cloud Shell's address
  as the caller's: the same address GKE reported, with its limit of 2. Decision D11 holds on both platforms.
- **Both Google platforms run one image.** Cloud Run's revision and GKE's pod both ran the publish run's digest,
  `sha256:1632bb0b…`: the design's one rule, shown on two platforms at once.

**Confirmed on Google Kubernetes Engine, deployed by hand, 2026-11-11** (section 17):

- **The Kubernetes row of the platform table.** The root route reported "Kubernetes", the pod's name as the instance, and no cloud
  provider, platform, region, service or revision, as the table says.
- **Google's load balancer passes the application's answers through**: `/healthz/ping` answered `up` with
  `X-Session-Id`, `X-Platform: Kubernetes` and `Via: 1.1 google`; 500, 403 and 404 arrived as
  `application/problem+json` with `X-Session-Id`; every verb answered as in local Docker.
- **Cloud Logging reads the pod's console as it reads Cloud Run's**: the 500 as `ERROR`, the 403's refusal as
  `WARNING`, the rest as `INFO`. The load balancer's and Kubernetes's probes left no line in the request log.
- **A pod Kubernetes replaces stops politely.** After `kubectl rollout restart`, the old pod wrote `Running` up to 7,
  a minute apart, then `Stopping` 8; the new pod wrote `Started` with a new session.
- **Finding: behind two proxies, the default trusts only one.** The root route reported the load balancer's own public
  address as the caller's. Google's load balancer appends two entries to `X-Forwarded-For`, the caller's address and
  then its own, where Cloud Run's front end appends one, and the framework's default limit trusts only the rightmost
  entry. Decision D11 makes the limit a setting, which GKE's deployment sets to 2; the first run of Deploy to Google
  Kubernetes Engine confirmed the caller's address is reported with it.

**Confirmed on Azure Container Apps, deployed by hand, 2026-11-27** (section 19), with image `2026.1111.5`, which was published before the Container Apps row existed:

- **`az acr import` copies the image from `ghcr.io` with its digest unchanged.** Azure Container Registry held `sha256:1632bb0b…`, the digest Cloud Run and GKE ran, and `az acr repository show` reported it. Three platforms, one image.
- **A replica carries Kubernetes's variable.** The old image reported "Kubernetes", with no cloud provider, and `X-Platform: Kubernetes`. So Container Apps sets `KUBERNETES_SERVICE_HOST`, and the Container Apps row has to sit above the Kubernetes row, as it does.
- **Forwarded headers are trusted behind the ingress with the default limit of 1.** The root route reported the scheme as `https`, though the container speaks plain HTTP, and Cloud Shell's own public address as the caller's.
- **`PORT` is not set.** The application logged that it was listening on port 8080, the image's own.
- **The ingress passes the application's answers through.** `/healthz/ping` answered `up` over HTTP/2 with `X-Session-Id` and `X-Platform`; the 500 arrived as `application/problem+json` with `sessionId`. The ingress adds no `Via` header and leaves the application's `Server: Kestrel` in place. Plain HTTP is answered `301` to the HTTPS address.
- **The console lines arrive whole.** `az containerapp logs show` printed each JSON line as the application wrote it, behind a two-character marker, `F `. The 500's two lines carried `ERROR`; no probe and no ping request was in the request log; the heartbeat wrote `Started` 0 and then `Running` 1 sixty seconds later; and `host.name` was the replica's name.
- **Finding: `az containerapp create --yaml` sends a setting the file leaves out as `null`.** The first create was refused with "The JSON value could not be converted to System.Boolean". The ingress's `allowInsecure` was the cause: with `allowInsecure: false` written into the file, Azure's own default, the same command created the app. The file now writes it out.
- **The file is otherwise taken as written.** The app was created with the three probes, the one replica, the smallest size, and the registry named with the identity that pulls from it. The role assignment made by hand was enough: the replica pulled the image and started.
- **Azure Cloud Shell has `envsubst`**, and a registry is created with its admin user off. A Cloud Shell session that disconnects loses its shell variables but nothing in Azure.

**Confirmed on Azure Container Apps by a second deploy, 2026-11-27**, with image `2026.1127.6`, the first published with the Container Apps row:

- **Row 3 of the platform table.** The root route reported "Azure Container Apps", `azure`, `azure.container_apps`, the app's name as the service, the revision, and the replica's name as the instance, with no region, as the table says. Every log line carried `cloud.provider` and `cloud.platform`.
- **`az containerapp update --image` deploys a newer image as a new revision** and leaves the app's other settings alone. The new image's digest in Azure Container Registry matched the publish run's, `sha256:d2da7dfd…`.
- **A replica Container Apps replaces stops politely.** The old replica kept answering requests while the new one started, wrote `Running` 7, and then wrote `Stopping` 8 about 45 seconds after the new replica's `Started`. No heartbeat was missing from either session.
- **A Log Analytics workspace keeps each line whole and searchable.** The table `ContainerAppConsoleLogs_CL` holds the JSON line in its `Log_s` column, as the application wrote it and without the live stream's `F ` marker, about a second after it was written. A query reads a field with `parse_json(Log_s)`.

**Confirmed by Deploy to Azure Container Apps, 2026-11-27** (sections 16, 19):

- **It signs in with no stored key, and a free trial allows it.** The managed identity `github-deployer` accepted GitHub's token for this repository's `main` branch through its federated credential.
- **Finding: the credential's subject must carry GitHub's numeric IDs.** The first run reached Azure and was refused: GitHub presented `repo:<owner>@<owner-id>/<repository>@<repository-id>:ref:refs/heads/main`, where the credential held the plain `repo:<owner>/<repository>:ref:refs/heads/main` that the documentation shows. Azure matches the subject exactly. With the credential changed to the form GitHub presents, which the sign-in step prints, the second run signed in.
- **The Contributor role on the resource group is enough** to read the registry and to update the app.
- **It deploys the published bytes.** With the tag left blank it chose `2026.1127.6`, found that tag already in Azure Container Registry, and checked its digest against the one on `ghcr.io`: the same, `sha256:d2da7dfd…`. The app already ran that image, so the update named the revision it had, and the root route answered "Azure Container Apps" over `https` from that revision.
- **The registry's name and the app's address showed masked** throughout the log.
- **Not exercised by that run:** importing a tag the registry does not hold, and waiting while a new revision takes over. The next newly published tag exercises both.

**Confirmed on Azure App Service, deployed by hand, 2026-11-27** (section 20), first with image `2026.1127.6` and then with `2026.1127.7`, the first published with the App Service row:

- **Finding: a free trial may have no quota for a plan.** `az appservice plan create` was refused with "Operation cannot be completed without additional quota", the limit shown as 0, for B1 and for F1 in `centralus`, and for F1 in `northcentralus`, `eastus2`, `eastus`, `southcentralus` and `westus2`. F1 in `westus3` was created. A refused attempt creates nothing.
- **The Free tier runs a custom container**, pulled across regions from the registry as the `multi-cloud-pull` identity.
- **`az webapp create` takes the image, the pull identity and the HTTPS setting in one command**, and App Service runs an image named by its digest.
- **Row 4 of the platform table.** With `2026.1127.7` the root route reported "Azure App Service", `azure`, `azure.app_service`, the app's name as the service, the region as the short name `westus3`, and a 64-character instance, with no revision. A custom container receives all three variables. With `2026.1127.6` it reported "Container, platform not identified", so App Service does not set Kubernetes's variable.
- **Forwarded headers are trusted behind App Service's front end with the default limit of 1.** The root route reported the scheme as `https` and Cloud Shell's own public address as the caller's.
- **The port setting works, and `PORT` is not set.** With `WEBSITES_PORT` at 8080, the application logged that it was listening on port 8080.
- **App settings arrive as environment variables.** The heartbeat wrote `Started` 0 and then `Running` 1 about sixty seconds later, as `Heartbeat__WaitInSeconds` set it.
- **The health check path is set from the command line**, with `az webapp config set --generic-configurations`; the command reported `/healthz/ready` back.
- **The console lines arrive whole**, behind App Service's own timestamp. `az webapp log tail` showed them with no step to switch logging on.
- **Finding: the request log holds requests nobody here sent.** As a container started, it showed `GET /robots933456.txt`, answered 404, and `GET /`. Later, `GET /` appeared again twice, about two minutes apart, at times when no one was calling the root route. Who sends them was not found out: App Service itself, or anything on the internet that tries a public address. They are in the request log because it leaves out only the two health routes.
- **The 500's and the 403's log lines reach App Service's log with their severity.** `az webapp log tail` showed the 500's two lines as `ERROR`, one with the exception, and the 403's refusal as `WARNING`. Every line carried `cloud.provider`, `cloud.platform` and `cloud.region`, and the heartbeat ran 7, 8, 9, a minute apart.
- **A new image takes over without a restart.** `az webapp config container set` named the new digest, and within a few minutes a new session answered; until then the old container kept answering.
- **App Service's front end passes the application's answers through.** `/healthz/ping` answered `up` over HTTP/1.1 with `X-Session-Id`, `X-Platform` and the application's `Server: Kestrel`; 500, 403 and 404 arrived as `application/problem+json`; every verb answered as in local Docker, `OPTIONS` included; plain HTTP was answered `301`.
- **Finding: App Service adds two cookies of its own to every response**, `ARRAffinity` and `ARRAffinitySameSite`, whose value is the instance's ID. They tie a browser to one instance. The application sets no cookie and keeps nothing between requests, so they serve no purpose here. `az webapp update --client-affinity-enabled false` turned the setting off, and the install file now does so as a step; that the two cookies are then gone from a response was not looked at.

**Confirmed by Deploy to Azure App Service, 2026-11-27** (sections 16, 20):

- **It signs in as Deploy to Azure Container Apps does**, with the same managed identity, credential and secrets, and the Contributor role on the resource group reaches the web app, though its plan is in another region.
- **It deploys the published bytes.** With the tag left blank it chose `2026.1127.7`, found that tag already in Azure Container Registry, and checked its digest against the one on `ghcr.io`: the same, `sha256:90565c38…`.
- **It leaves an app alone that already runs the image.** The web app's image setting matched the digest, so the workflow changed nothing, and the root route answered "Azure App Service" over `https`.
- **The registry's name, the app's name and the app's address showed masked** throughout the log.
- **Not exercised by that run:** importing a tag the registry does not hold, giving the app a new image, and waiting for a container with a new session. The next newly published tag exercises all three.

**Confirmed on Azure Kubernetes Service, deployed by hand, 2026-11-27** (section 21), with image `2026.1127.7`:

- **AKS accepts a cluster whose first node pool has one node**, of size `Standard_D4s_v7`, on the free tier of the control plane. The page that says such a pool must have two nodes is not enforced.
- **Finding: a subscription is refused a machine size in two separate ways.** Read with `az vm list-skus --all` and `az vm list-usage`: in `centralus` the free trial was barred (`NotAvailableForSubscription`) from every 4-core D size of generations 2 to 6, though its quota showed 4 cores for those families. The generation 7 sizes were not barred, and their families also showed 4 cores. A size has to pass both tests, and each is read with a different command.
- **`az aks create` takes the Gateway API options**, with Azure CLI 2.91.0, and the cluster then offers a gateway class named `approuting-istio`.
- **The cluster pulls from the registry after `--attach-acr`**, and the pod rolled out.
- **`deployment/azure-kubernetes-service/gateway.yaml` gives the app a public address.** The gateway had one, and the app answered `up` through it, within about half a minute of the rollout.
- **The Kubernetes row of the platform table.** The root route reported "Kubernetes", the pod's name as the instance, and no cloud provider, platform or region, as on GKE.
- **Finding: by default the caller's address never reaches the gateway.** The root route reported `10.224.0.4` as the caller's, which `kubectl get nodes` showed to be the node's own internal address. The service Azure creates for the gateway had `externalTrafficPolicy` `Cluster`, under which a node passes a request on under its own address. With the service set to `Local`, through a ConfigMap the Gateway names in `spec.infrastructure.parametersRef`, the root route reported Cloud Shell's own public address, with no restart of the pod and no change to its address. This is not GKE's finding: there the caller's address was in `X-Forwarded-For` and the limit had to be raised to reach it; here it was not in the header at all, and no setting of the application could have recovered it. The default limit of 1 is right once the service is `Local`.
- **The per-Gateway ConfigMap works for the `approuting-istio` class.** Microsoft's page shows it only for its Istio add-on's class.
- **The gateway passes the application's answers through, and marks them as its own.** `/healthz/ping` answered `up` over HTTP/1.1 with `X-Session-Id` and `X-Platform: Kubernetes`; 500, 403 and 404 arrived as `application/problem+json`; every verb answered as in local Docker. The gateway replaced the application's `Server: Kestrel` with `Server: istio-envoy` and added `x-envoy-upstream-service-time`, where Google's load balancer added `Via` and the others left `Server` alone. So `Server` no longer says an answer came from the application; `X-Session-Id` still does.
- **`kubectl logs` shows the 500's two lines as `ERROR` and the 403's refusal as `WARNING`.**
- **A pod AKS replaces stops politely.** After `kubectl rollout restart`, the old pod wrote `Running` up to 22, a minute apart, then `Stopping` 23, and its log ended.

**Confirmed by Deploy to Azure Kubernetes Service, 2026-11-27** (sections 16, 21):

- **The managed identity's Contributor role on the resource group is enough to fetch the cluster's credentials and to apply files to the cluster.** No further role was needed.
- **The committed files agree with the cluster.** Applying `deployment/azure-kubernetes-service/` left the namespace, the deployment, the service and the gateway's ConfigMap unchanged, and reported the gateway and the route as configured: the settings added by hand earlier are the ones the file holds.
- **It deploys the published bytes.** With the tag left blank it chose `2026.1127.7`, found that tag in Azure Container Registry with the digest on `ghcr.io`, `sha256:90565c38…`, and checked that the deployment's pod ran that digest.
- **A caller from outside is reported as itself.** Through the gateway the pod answered "Kubernetes" and reported the runner's own public address as the caller's, not a private one.
- **The registry's name and the gateway's address showed masked** throughout the log.
- **Not exercised by that run:** importing a tag the registry does not hold, and a rollout to a new image. The next newly published tag exercises both.

**Confirmed on Oracle Kubernetes Engine, deployed by hand, 2026-11-28** (section 22), with image `2026.1127.7`:

- **Finding: Oracle's simpler container service is closed to a free trial in `us-chicago-1`.** Read with `oci container-instances container-instance list-shapes` and `oci limits value list`: Container Instances offers one shape there, `CI.Standard.E4.Flex`, and the trial's limit for that family's cores is 0 in all three availability domains, where Oracle's page says a trial has 6. Credit does not buy past a limit. The trial does have cores for the E5 and E3 families, which ordinary virtual machines use.
- **Quick create builds a basic cluster on an AMD shape the trial has cores for.** The cluster came up as `BASIC_CLUSTER` with nodes of `VM.Standard.E5.Flex`, 1 OCPU and 8 GB, `amd64`, on Kubernetes 1.37. The form's node count was left at its default and three nodes were made; `oci ce node-pool update --size 1` was then accepted.
- **Finding: Oracle answers "has been deleted" for a cluster that is still being created.** `oci ce cluster create-kubeconfig` returned that message while `oci ce cluster list` showed the cluster as `CREATING`. Five minutes later the cluster was `ACTIVE` and the same command worked.
- **`skopeo` copies the image from `ghcr.io` into Oracle's registry with its digest unchanged**, from Cloud Shell's ARM machine: `sha256:90565c38…`, the digest Azure's three platforms run.
- **Finding: `skopeo` cannot read its usual sign-in file in Cloud Shell.** `skopeo login` failed with `permission denied` on `/run/containers/<uid>/auth.json`. With `REGISTRY_AUTH_FILE` naming a file under `/tmp`, and the auth token handed to `skopeo copy` with `--dest-creds`, the copy worked and nothing was saved.
- **A public repository needs no secret to pull.** `skopeo inspect` read the digest with no sign-in, and the pod pulled the image and rolled out.
- **The service's annotations give the app a public address**, within about half a minute of the rollout.
- **The Kubernetes row of the platform table.** The root route reported "Kubernetes", the pod's name as the instance, and no cloud provider, platform or region, as on GKE and AKS.
- **Forwarded headers are trusted behind Oracle's load balancer with the default limit of 1.** With the service asking for the HTTP protocol, the root route reported Cloud Shell's own public address as the caller's. What it reports with that annotation left out was not tried.
- **The load balancer is the size the service asks for**: `oci lb load-balancer list` showed one flexible load balancer, 10 Mbps at both ends.
- **Oracle's load balancer passes the application's answers through, and drops one header.** `/healthz/ping` answered `up` over HTTP/1.1 with `X-Session-Id` and `X-Platform: Kubernetes`; 500, 403 and 404 arrived as `application/problem+json`; every verb answered as in local Docker. The response carried no `Server` header at all, where the application sends `Server: Kestrel`: AKS's gateway replaced that header, and Oracle's load balancer removed it. `X-Session-Id` is again what says an answer came from the application.
- **`kubectl logs` shows the 500's two lines as `ERROR` and the 403's refusal as `WARNING`.**
- **A pod OKE replaces stops politely.** After `kubectl rollout restart`, the old pod's log read `Started` 0, `Running` 1 and 2, then `Stopping` 3, and ended.
- **The node pool went from three nodes to one** a few minutes after the update; `kubectl get nodes` then listed one.

**Confirmed while making the workflow's Oracle user, 2026-11-28** (section 22, decision D17), in OCI Cloud Shell:

- **A user, a group and a policy made by command are live at once.** `oci iam user create` needed `--email` in this tenancy and returned the user; the group, the membership and the policy each came back `ACTIVE`. `kubectl create clusterrolebinding` then bound the user's identifier to `cluster-admin`.
- **Finding: a new API key is refused at first.** A request signed with the key a few seconds after `oci iam user api-key upload` was answered `NotAuthenticated`. The same command a few minutes later worked, with nothing else changed; in between, Oracle listed the key as `ACTIVE`. Why the first request was refused was not established.
- **The OCI CLI signs in from environment variables alone.** With `OCI_CLI_USER`, `OCI_CLI_TENANCY`, `OCI_CLI_FINGERPRINT`, `OCI_CLI_KEY_CONTENT` and `OCI_CLI_REGION` set, and its settings file pointed at a path that does not exist, it listed the cluster as the new user. In Cloud Shell `OCI_CLI_AUTH=api_key` was also needed, to set aside Cloud Shell's own sign-in.
- **"Use clusters" lets the user find the cluster, and "manage repos" lets it push.** `skopeo copy`, signed in as `<namespace>/github-deployer` with the user's auth token, wrote the image's manifest to the repository.

**Confirmed by Deploy to Oracle Kubernetes Engine, 2026-11-28** (sections 16, 22):

- **It passed on its first run**, in 78 seconds.
- **The OCI CLI installs on GitHub's runner with `pipx`**, version 3.96.2 under Python 3.14, in about 50 seconds: the longest step of the run.
- **The stored key signs in from the runner.** The CLI read the five values from the environment, with no settings file, found the registry's namespace and the cluster, and wrote the cluster's credentials; `kubectl` then reached the cluster through them.
- **Docker's tools copy into Oracle's registry.** `docker login` accepted `<namespace>/github-deployer` with the auth token, and `docker buildx imagetools create` pushed the image with its digest unchanged, `sha256:90565c38…`. In Cloud Shell the copy had been `skopeo`'s.
- **The committed files agree with the cluster.** Applying `deployment/oracle-kubernetes-engine/` left the namespace, the deployment and the service unchanged.
- **It deploys the published bytes.** With the tag left blank it chose `2026.1127.7` and checked that the deployment's pod ran that digest.
- **A caller from outside is not reported as a private address.** Through the load balancer the pod answered "Kubernetes" and reported a public address that was not the service's own. The runner's address is what is expected there; the run does not print the runner's address to compare.
- **The registry's namespace, the cluster's identifier and the service's address showed masked** throughout the log.
- **Not exercised by that run:** copying a tag the registry does not hold, and a rollout to a new image. The next newly published tag exercises both.

**Read from the AWS account, 2026-11-28** (section 18), from Matt's own computer; nothing was created:

- **Finding: AWS CloudShell was still closed 17 days after the account was made.** It answered "Unable to create the environment. Your account verification is in progress. This may take up to two days for new accounts", the answer it gave on 2026-11-11. A support case opened about it had no reply after 11 days.
- **The rest of the account answers while CloudShell is closed.** The console's ECS and VPC pages loaded, and from the AWS CLI `aws ecs list-clusters` returned an empty list. Whether the account may create a load balancer or start a task was not known then; the steps later the same day showed it may (below).
- **`aws login` signs in an account made with the "new AWS experience".** AWS's page names root users, IAM users and federation, and does not name the Builder ID this account signs in with. With AWS CLI 2.42.5 on Windows the browser sign-in worked, and `aws sts get-caller-identity` reported an assumed role named `AccountFullAccessRole`.
- **The account has a default VPC in `us-east-2`.** `aws ec2 describe-vpcs` with the `is-default` filter returned one.
- **Finding: Git Bash on Windows rewrites a value that starts with `/`.** The AWS CLI received `--log-group-name-prefix /ecs/multi-cloud` as `C:/Program Files/Git/ecs/multi-cloud`. With `MSYS_NO_PATHCONV=1` set it received the value unchanged, so the install file sets it.
- **The AWS CLI's answers carry no stray carriage return in Git Bash.** A value captured with `$(...)` held only its own characters.
- **Finding: the AWS CLI installed 27 sets of instructions for AI coding tools, unasked.** About a minute after the first sign-in, folders named for AWS services appeared under `.claude/skills`, `.kiro/skills` and `.agents/skills` in the user's home folder, each beside an empty `.aws-cli-skills.lock`. `aws agent-toolkit list-installed-skills` and `remove-skill` list and remove them.

**Confirmed on AWS ECS, 2026-11-28** (section 18), by Matt running `docs/INSTALL-aws-ecs.md` in Git Bash on Windows:

- **Every step passed on an account AWS had not finished verifying.** The repository, ECS's service-linked role, the task's execution role, both security groups, the load balancer, the target group, the listener, the cluster and the service were each created on the first try, and the task started. CloudShell was still closed.
- **ECS's service-linked role did not exist before the install step made it.** The step answered with the new role's name, `AWSServiceRoleForECS`. Whether the first cluster would have made it on its own was not tried.
- **Finding: `docker login` cannot store ECR's password in Docker Desktop's store on Windows.** It answered `Error saving credentials … The stub received bad data`, with `credsStore` set to `desktop`. Pointing `DOCKER_CONFIG` at an empty folder gave the same answer. With a `config.json` in that folder that already held one entry under `auths`, the sign-in succeeded and the password was kept in the file, so the install file makes that folder and deletes it after the copy.
- **Finding: Ctrl+V damages a paste in Git Bash, and the damaged line still runs in part.** A line pasted after Ctrl+V arrived with `^[[200~` in front. Bash refused the line as a command, but had already run the part inside `$( )`: a security group was created and its identifier was not saved. `bind 'set enable-bracketed-paste off'` stopped the markers for that window.
- **`docker buildx imagetools create` copies into ECR from Windows with the digest unchanged.** The copy took 19 seconds, and ECR reported `sha256:90565c38…`, the digest the publish run reported.
- **`--cli-input-yaml file://task-definition.tmp` reads a file named without a folder**, and `envsubst` in Git Bash filled in both values. The task definition registered as `multi-cloud`, revision 1.
- **Row 2 of the platform table holds.** The task answered "AWS ECS", `aws`, `aws_ecs` and `us-east-2`, with no service, revision or instance, so Fargate sets `ECS_CONTAINER_METADATA_URI_V4` and `AWS_REGION`.
- **The load balancer answered as soon as the service was steady.** The install file's wait for the address printed no waiting line.
- **Forwarded headers are trusted behind the load balancer with the default limit of 1.** The application reported the scheme `http`, the load balancer's name as the host, and a public address as the caller's, where the load balancer's own addresses in the default VPC start `172.31`.
- **The load balancer passes every verb and the application's own errors through.** HEAD answered 200, OPTIONS 204, POST 201, PUT and PATCH 200, DELETE 204 and then 404, and an invalid POST 400; the two routes that fail on purpose answered 500 and 403.
- **CloudWatch Logs holds each line whole.** `aws logs tail` printed every line as the one JSON object the application wrote, with `severity` `ERROR` for the 500's two lines, `WARNING` for the 403's refusal, and `cloud.provider`, `cloud.platform` and `cloud.region` on each. `host.name` was the task's private name, such as `ip-172-31-9-129`. Searching by a field in CloudWatch itself was not tried.
- **A task ECS replaces stops politely.** After `aws ecs update-service --force-new-deployment`, the new task wrote `Started` 0, and 101 seconds later the old one wrote `Stopping` 9 and ended.
- **Finding: the account may create the OpenID Connect provider that keyless sign-in needs.** `aws iam create-open-id-connect-provider` for `token.actions.githubusercontent.com`, with the audience `sts.amazonaws.com` and no thumbprint given, returned the provider's identifier. AWS's pages had read on 2026-11-11 as if this kind of account could not.
- **Finding: AWS, like Azure, needs the subject with GitHub's numeric IDs.** The workflow's first run was refused at sign-in, `Not authorized to perform sts:AssumeRoleWithWebIdentity`, twelve times in 50 seconds. The role's trust policy held the plain `repo:<owner>/<repository>:ref:refs/heads/main`; AWS's event history showed the refused caller's user name as `repo:<owner>@<owner-id>/<repository>@<repository-id>:ref:refs/heads/main`. It is the finding Azure's first run gave on 2026-11-27 (above), and the role was made without applying it. The sign-in action does not print the subject, where Azure's does; `aws cloudtrail lookup-events` for the event name `AssumeRoleWithWebIdentity` does.
- **Not done:** a deploy of a second image tag by hand.

**Confirmed by Deploy to AWS ECS, 2026-11-28** (sections 16, 18):

- **Its second run passed**, in 2 minutes 50 seconds, once the role's trust policy held the subject GitHub presents. The first run stopped at sign-in and changed nothing in AWS.
- **GitHub's token signs in as the role.** The sign-in step answered `Authenticated as assumedRoleId` with the role's own identifier, which is not the account's ID and showed unmasked. The account's ID showed as `***` in every line, and the load balancer's name was never printed.
- **The role's five permissions were enough.** No step was refused. Whether any of them is wider than the run needs was not tested.
- **The runner's Docker signs in to ECR and copies with the digest unchanged.** The image was already there from the manual steps, so the copy took half a second and reported `sha256:90565c38…`.
- **Every run replaces the task.** The run registered revision 2 of the task definition for the same image, and the service took 2 minutes 36 seconds to become steady on it. The service then reported revision 2, and its one running task reported that revision and the copied digest.
- **A session's start time tells the new task from the old.** The first answer through the load balancer came from a session that began after the service was updated, so the check did not wait.
- **The application reported the runner's address, not a private one**: an address beginning `172.210`, which is outside the private range `172.16` to `172.31`, with the platform "AWS ECS" and the region `us-east-2`.
- **Not exercised by that run:** copying a tag ECR does not hold, a rollout to a new image, and a rollback when a new task never becomes healthy. The next newly published tag exercises the first two.

**Read from the AWS account for phase 9, 2026-11-28** (section 23), with the AWS CLI on Matt's own computer; every command only read, and nothing was created:

- **The account is on AWS's Free plan.** `aws freetier get-account-plan-state` answered plan `FREE`, status `ACTIVE`, about $120 of credit left, and an end date of 2027-05-11, six months after the account was made.
- **EKS answers, and has no cluster.** `aws eks list-clusters` returned an empty list. The account's limit is 100 clusters. The default Kubernetes version is 1.37; versions 1.34 to 1.37 are in standard support, which costs $0.10 an hour for a cluster, and older ones cost six times that.
- **AWS's page lists EKS among the services a Free plan account may use**, beside EC2, Elastic Load Balancing, ECR and IAM.
- **Finding: the account's limits are not the ones AWS's page prints.** The page shows the policy that holds a Free plan account to its services. As printed, it denies `ec2:CreateFleet`, one of the calls EKS Auto Mode's policy lets a cluster use to start a node, and it denies every IAM action with `Provider` in its name. This account created an OpenID Connect provider on 2026-11-28 (above), which the printed policy forbids. So the page is not this account's policy, and it cannot say whether a cluster here may start a node.
- **IAM's policy simulator, once given the region, tells allowed from denied on this account.** `aws iam simulate-principal-policy` for the sign-in role, with `aws:RequestedRegion` set to `us-east-2`, answered `allowed` for `eks:CreateCluster`, `eks:CreateAccessEntry`, `ec2:CreateFleet`, `ec2:RunInstances`, `ec2:CreateLaunchTemplate` and `iam:CreateOpenIDConnectProvider`, and `explicitDeny` for four things the page also denies: Spot requests, Reserved Instance purchases, a transit gateway and DocumentDB. It agrees with the one case already tried for real, the provider. Without the region it answered `explicitDeny` for everything, even `eks:ListClusters`, which had just worked: the account is held to one region, and the simulator cannot tell which region is meant unless it is told. A simulation is still a hint. Whether a cluster may start a node is settled only by starting one.
- **A Free plan account may start ten machine sizes, EC2 says.** `aws ec2 describe-instance-types` with the filter `free-tier-eligible` listed `t3`, `t8i`, `t4g` and `t9g` in micro and small, and two larger ones, `c7i-flex.large` and `m7i-flex.large`, both with 2 cores and both offered in all three of the region's zones. Other people's accounts report that EC2 refuses any other size with "The specified instance type is not eligible for Free Tier"; this account has never started a machine, so that is not seen here.
- **The two larger sizes are ones EKS Auto Mode can use, and its own node pool may not pick them.** AWS's page of sizes for Auto Mode lists `c7i-flex` and `m7i-flex`, and says Auto Mode starts nothing with one core and nothing sized nano, micro or small, which rules out the other eight. The node pools AWS provides choose among the C, M and R families of the fifth generation and later, most of which are not on the Free plan's list.
- **The limits leave room.** The account may run 8 cores of ordinary EC2 machines at once and 4 of Fargate.
- **The three default subnets are public and carry no tags.** Auto Mode's page says a subnet needs the tag `kubernetes.io/role/elb` before a public load balancer is placed in it.
- **The image is already in ECR.** The repository holds tag `2026.1127.7` with digest `sha256:90565c38…`, the publish run's digest, from phase 4.
- **AWS's seven policies for Auto Mode's two roles exist** under the names its page gives, and the account has no role for EKS yet.
- **The commands in the install file build the requests they should.** `aws eks create-cluster`, `aws ec2 create-tags` and `aws eks associate-access-policy`, as written, were run against an address on Matt's computer where nothing listens, so each request was built and checked and could reach nothing. The cluster request held Auto Mode's three parts, the two subnets as a list, and the one node pool `system`.
- **`kubectl` on Matt's computer is version 1.32**, from Docker Desktop, five versions behind the cluster's 1.37. Kubernetes supports one version apart. The commands these steps use are old and plain; the first `kubectl get nodepools` shows whether it matters.

**Confirmed by hand on Amazon EKS, 2026-11-28** (section 23), by Matt in Git Bash on his own computer, following `docs/INSTALL-aws-eks.md` as written. No step was changed and none failed:

- **The Free plan account made the cluster, and the cluster started a node.** `aws eks create-cluster` answered `CREATING`, and the wait ended with `ACTIVE` on Kubernetes 1.37. When the pod was created, the cluster started one `c7i-flex.large` node, on demand, from our own node pool, and the rollout finished inside the 10-minute wait. So this account allows the call AWS's printed policy denies, the second thing that page had wrong about it; IAM's simulator, given the region, had it right both times.
- **A cluster created with only the `system` node pool has the node class `default`.** It was ready, and it names the role `multi-cloud-eks-node`. The `system` pool started no node of its own: the application's pod was the only pod in the cluster, in any namespace, because Auto Mode runs DNS and its controllers outside the cluster's nodes.
- **`kubectl` 1.32 works against the 1.37 cluster** for every command the steps use: `get`, `apply`, `rollout status` and `logs`.
- **Auto Mode's controller read both annotations on the Ingress.** The target group it made checks `/healthz/ready` and lets a target go after 30 seconds. It sends requests straight to the pod's own address on port 8080, checks every 15 seconds, and calls a target healthy after two good answers.
- **The load balancer is public, of the application kind, and in both subnets.** It answered about two minutes after the Ingress was created, on a name that begins `k8s-`.
- **The application reports "Kubernetes"**, with the pod's name as the instance and no cloud provider, platform or region, as on the other three clusters. It sees plain HTTP, the load balancer's name as the host, and the caller's public address, so the default forward limit of 1 is right.
- **The GET routes answer as on every platform**: 200 for the home page, the two health routes and the two notes routes, 500 and 403 for the error routes. The 403 arrives as problem details from the application itself, with `Server: Kestrel` and `X-Platform: Kubernetes`. `kubectl logs` shows whole JSON lines: two `ERROR` lines for the 500 and one `WARNING` line for each 403.
- **The startup probe failed once**, with connection refused, before the application was listening, and then passed. That is the probe working.
- **The image was pulled from ECR in under 2 seconds**, by digest, as the node's own role.
- **The write verbs answer as on every platform**: 200 for HEAD, 204 for OPTIONS, 201 for POST, 200 for PUT and PATCH, 204 for DELETE, 404 for the deleted note and 400 for a note with no text.
- **A replaced pod writes its `Stopping` heartbeat.** `kubectl rollout restart` replaced the pod. The old pod's log, followed into a file while it ran, ends with `Heartbeat Running 8` and then `Heartbeat Stopping 9`, so 30 seconds is enough.
- **Finding: a rollout loses about one request.** While the pod was replaced, `/healthz/ping` was called once a second, 150 times, through the load balancer. 149 calls answered 200 and one got no answer within 5 seconds. Nothing in `deployment/amazon-elastic-kubernetes-service/` makes the rollout wait until the load balancer calls the new pod healthy, so the old pod can stop a moment before the new one takes requests. One pod with a brief gap is accepted for this lab; a service that must not drop a request would run two pods and make the rollout wait for the load balancer.
- **EKS made things of its own that the teardown must count**: the node, three security groups (one for the cluster, two whose names begin `k8s-`), the load balancer and its target group.
- **The node does not show in a plain list of EC2 machines.** `aws ec2 describe-instances` with no filter returned nothing, twice, while the node ran; asked for by its own ID, the node answered, marked as managed by EKS. The node's ID comes from `kubectl get nodeclaims`. So an empty list of machines does not mean the account runs none.

**Confirmed by Deploy to AWS EKS, 2026-11-28** (sections 16, 23):

- **Its first run passed**, in about 30 seconds, on the commit that added it. Left blank, the tag became the newest published one, `2026.1127.7`.
- **The role signs in and reaches the cluster.** GitHub's token signed in as `github-deployer`, as in Deploy to AWS ECS. With leave to look the cluster up and an access entry as its administrator, the role pointed `kubectl` at the cluster and applied all seven objects, the node pool and the Ingress class among them.
- **Nothing private showed.** The account's ID showed as `***` in every line, and the load balancer's name was never printed.
- **The copy kept the digest.** ECR already held the tag; the copy ran again and both sides gave `sha256:90565c38…`.
- **Applying the files again changed nothing.** Every object answered `unchanged`, the rollout was already complete, and the pod from the hand run stayed: revision 2 of the deployment, running that digest.
- **The check passed through the load balancer.** The pod answered "Kubernetes" with its own name as the instance, and reported the runner's public address, one beginning `4.155`, not a private one.
- **Not exercised by that run:** copying a tag ECR does not hold, a rollout to a new image, and creating the objects in a cluster that has none. The next newly published tag exercises the first two.

**Still to confirm:**

- That Podman builds and runs the image with no change to the `Dockerfile`, the `.dockerignore` or the code
  (`docs/INSTALL-local-podman.md`, written 2026-11-16 from Podman's documentation; Podman has not been run). In
  particular: that `USER $APP_UID`, a variable the base image sets, resolves in Podman's builder as it does in
  Docker's; that the container's user is still uid 1654; that the short image name runs although Podman stores it as
  `localhost/…`; and which remote address the application sees, where Docker's is its network gateway.
- That CloudWatch Logs can search the application's lines by their JSON fields, such as `severity` (decision D8). The lines arrive whole (confirmed above); a search by field has not been run.
- That `docs/INSTALL-aws-ecs.md` deploys a second image tag as written: the Build steps with the new tag, Run step 1 again, then the `update-service` line. The first deploy and a forced replacement of the same image are confirmed above. The fifth command under "Every terminal session", which a new terminal needs after the setup, has not run either.
- That `docs/INSTALL-aws-ecs.md` works on macOS and Linux. It has run only in Git Bash on Windows.
- That Deploy to AWS ECS copies a tag ECR does not yet hold, rolls out a new image, and fails the run when ECS rolls a deployment back. Its one passing run found the tag already copied and deployed the same image again.
- OpenTelemetry's Azure values, `azure` and `azure.container_apps`, read from the semantic conventions page on 2026-11-27. They are written with a dot, where Google's and AWS's use an underscore, and are marked development like the other cloud values.
- How long Container Apps waits after the stop signal. The application's 8-second shutdown fit inside it, since the `Stopping` line was written; Microsoft's page of the file's properties does not list a setting for it, so the file sets none.
- That Deploy to Azure Container Apps imports a tag the registry does not yet hold, and waits while a new revision takes over. Its only passing run found the tag already copied and the app already running it.
- That `deployment/azure-kubernetes-service/gateway.yaml`, applied to a new cluster as it now stands, creates the gateway's service as `Local` from the start. On 2026-11-27 the ConfigMap and the Gateway's reference to it were added by hand to a gateway that already existed, and the workflow then applied the file over them.
- That Deploy to Azure Kubernetes Service imports a tag the registry does not yet hold and rolls out a new image. Its only run found both already done.
- That Deploy to Oracle Kubernetes Engine copies a tag the registry does not yet hold and rolls out a new image. Its only run found both already done.
- That Deploy to AWS EKS copies a tag ECR does not yet hold and rolls out a new image. Its only run found both already done.
- That Deploy to Azure App Service gives the app a new image and waits for a container with a new session. Its only run found the app already running the image.
- That a container App Service replaces writes its `Stopping` heartbeat. Microsoft documents a stop limit of 5 seconds by default, shorter than the application's 8-second shutdown; the app's settings raise it to 30. Two containers were replaced on 2026-11-27 and neither one's last log lines were read.
- Whether App Service unloads the app on the Free tier when no requests arrive, and what the heartbeat shows when it does. The Free tier has no Always On.
- That the health check's requests stay out of the application's request log. Microsoft says they are sent once a minute; the log read on 2026-11-27 covered about a minute and showed none, which is too short to say.
- That `docs/INSTALL-aws-eks.md` deploys a second image tag as written, and that it works on macOS and Linux. The first deploy and a replaced pod of the same image are confirmed above. It has run only in Git Bash on Windows.
- How many requests a rollout on EKS loses when the image is new. One measurement, of a restart with the same image, lost one of 150 (above).
- That EKS removes the node when no pod needs it, and what the cluster's own load balancer, target group and security groups look like after the Ingress is deleted. Nothing on EKS has been deleted yet.

## 15. Decisions

Decided by Matt: on 2026-11-10, D1 to D5 taking the recommendations from the first review of this design, and D6 and
D7 after the first container run; on 2026-11-11, D8 after the first Cloud Run deploy, D9 when the first workflows
were written, D10 for phase 3, D11 after the first GKE deploy, and D12 for phase 4; on 2026-11-27, D13 for Azure, D14 for phase 6 and D15 for phase 7; on 2026-11-28, D16 for phase 8, D17 for its workflow, and D18 for phase 9, taking the recommendations. Each one is provisional: the
cloud phases deploy the image for real, and a decision that does not survive that is changed here in the same change
that finds it.

| # | Decision | Applied in |
|---|---|---|
| D1 | Five projects, not three: the platform Adapter and the heartbeat Orchestrator are their own projects | Section 3 |
| D2 | The session type lives in the Application. The heartbeat receives only the session's start time and references no other project in the solution | Sections 3, 6, 7 |
| D3 | `cloud.provider` and `cloud.platform` hold OpenTelemetry's well-known values, or are absent. The platform name for people appears in the root route's JSON and in `X-Platform` | Sections 5, 7 |
| D4 | `service.version` carries no commit suffix, so `dotnet run` and the image report the same version | Section 7 |
| D5 | `/healthz/ready` answers 503 once stopping begins, and no delay is added in code; a longer drain is a platform setting, decided per platform | Section 4.3 |
| D6 | Withdrawn by D7. The data protection log category was to be set to `Error` in `appsettings.json`, to quiet the two startup warnings of a key nothing used; without views no key is created | Section 4.4 |
| D7 | No views: the application is a JSON API and returns no HTML page. `GET /` answers JSON; MVC is registered without views, which also removes data protection | Sections 4, 4.2, 4.4 |
| D8 | Every log line carries `severity` and `message`: one Serilog.Expressions template, in code so it is tested, named by configuration and used by the bootstrap logger. Decided after the first Cloud Run deploy | Section 7 |
| D9 | GitHub Actions, started only by hand: one workflow publishes the image once to GitHub Container Registry; one workflow per cloud copies it, digest unchanged, into that cloud's registry and deploys it. Each cloud's workflow follows its manual steps | Sections 2, 16 |
| D10 | Phase 3 runs on a GKE Autopilot cluster, behind Google's HTTP load balancer from an Ingress, from plain manifests in `deployment/google-kubernetes-engine/`. GKE comes before AWS: Google Cloud is finished first | Sections 2, 17 |
| D11 | How many entries of `X-Forwarded-For` to trust is the setting `ForwardedHeaders:ForwardLimit`, default 1, read by `Program.cs` like every other setting; GKE's deployment sets 2. A setting, not detection: the entries left of the platform's own are whatever the caller sent, so counting them cannot tell a proxy from a forgery. Decided after the first GKE deploy | Sections 4.4, 9, 17 |
| D12 | Phase 4 runs on ECS on Fargate in `us-east-2`, one task behind an Application Load Balancer, in the default VPC's public subnets, from a task definition in `deployment/amazon-elastic-container-service/`. The image is copied by digest into ECR; the manual steps run in AWS CloudShell. The deploy workflow was to sign in with GitHub's own token, trusted by an IAM role; the account's "new AWS experience" denies the identity provider that needs, so its sign-in is decided when it is written. Changed on 2026-11-28: the manual steps run in a bash terminal on one's own computer, signed in with `aws login`, because CloudShell was still closed to the account 17 days after it was made | Sections 2, 18 |
| D13 | Azure comes next, on three platforms in this order: Container Apps (phase 5), App Service (phase 6) and Azure Kubernetes Service (phase 7). All three run the image copied from `ghcr.io` into one Azure Container Registry, as the other clouds copy it into theirs. Still the recommendation, not yet confirmed by Matt: the `centralus` region, and one Container Apps replica held so the heartbeat never stops | Sections 2, 19 |
| D14 | Phase 6 runs on App Service on Linux, in the resource group and registry phase 5 made, pulling as the same identity. Its settings are options on commands, as on Cloud Run, with no file in `deployment/`, and the stop limit is raised from 5 seconds to 30. Decided by Matt on 2026-11-27, taking the recommendations. Changed by Matt the same day, when the free trial refused the Basic (B1) plan in `centralus` for lack of quota: the plan is on the Free tier, F1, in `westus3`, the first region that allowed one. The Free tier has no Always On, so that setting is dropped | Sections 2, 20 |
| D15 | Phase 7 runs on an AKS cluster with one 4-core node, on the free tier of the control plane, in `centralus`, pulling from phase 5's registry. The way in is a Gateway and a route from the Gateway API, in `deployment/azure-kubernetes-service/`, not an Ingress as on GKE: Microsoft supports its Ingress controller only through November 2026. AKS Automatic, the match for GKE's Autopilot, is not used. Decided by Matt on 2026-11-27, taking the recommendations, with one change: the cluster is not deleted when the phase is confirmed. It stays, like every other platform's resources, until all the clouds are proven, and then everything is torn down together | Sections 2, 21 |
| D16 | Phase 8 runs on Oracle Kubernetes Engine in `us-chicago-1`: a basic cluster with one AMD node, created with the console's Quick create, the one step in any install file that is not a command. Oracle Container Instances, the simpler service, was the first choice and is not available: it offers one shape in that region, and the free trial has no cores for it. The way in is a service of type LoadBalancer that asks Oracle's load balancer to read HTTP, with no Ingress or Gateway. The image is copied from `ghcr.io` into Oracle's registry, in a public repository, as the other clouds copy it into theirs. Recommended on 2026-11-28, and built that way by Matt the same day | Sections 2, 22 |
| D17 | Oracle gets a deploy workflow, and it signs in with a stored key: the one exception to the rule that no cloud key is stored anywhere. Matt wants a passing run as evidence that Oracle deploys automatically, as Google and Azure do. Oracle's keyless route needs an identity domain, two applications and a trust, on a page that does not name GitHub, and still leaves a client secret in GitHub. The key belongs to a user made for the workflow, `github-deployer`, which may use clusters and manage registry repositories and nothing else; the key, the user and the account are all deleted within the week. Decided by Matt on 2026-11-28, taking the recommendation | Sections 16, 22 |
| D18 | Phase 9 runs on Amazon EKS in `us-east-2`, in the default VPC's two public subnets that phase 4 uses, pulling from phase 4's ECR repository. Three choices, each recommended and then decided by Matt on 2026-11-28, before anything ran. The nodes: EKS Auto Mode, where AWS starts and patches them, with one node pool of our own in `deployment/amazon-elastic-kubernetes-service/` that names two small sizes; a managed node group and Fargate profiles were the alternatives. The way in: an Ingress, which Auto Mode turns into an Application Load Balancer, the kind phase 4 makes by hand; a service of type LoadBalancer was the alternative. The workflow: the role `github-deployer` from phase 4, given leave to look the cluster up and an access entry that makes it the cluster's administrator. Matt added the phase itself on 2026-11-28 | Sections 2, 23 |

## 16. Workflows

GitHub Actions publishes the image and deploys it, and **every workflow runs only when Matt starts it by hand**
(`workflow_dispatch`), never on a push (decision D9). Each one is a cloud's install file, automated: a cloud gets its
deploy workflow once its manual steps have been run and pass.

| Workflow | File | What it does |
|---|---|---|
| Publish image | `.github/workflows/publish-image.yml` | Builds and unit-tests the solution through Signalbox's reusable pull request checks, pinned to a version tag; builds the image once for `linux/amd64`; pushes it to GitHub Container Registry as `ghcr.io/<owner>/multi-cloud-dotnet-container:<tag>`. Needs no cloud credential |
| Deploy to Google Cloud Run | `.github/workflows/deploy-google-cloud-run.yml` | Takes a published tag, or, left blank, the newest tag on `ghcr.io`; signs in to Google through Workload Identity Federation; copies the image into Artifact Registry and checks the digest is unchanged; deploys that digest to the existing service; checks the new revision answers |
| Deploy to Google Kubernetes Engine | `.github/workflows/deploy-google-kubernetes-engine.yml` | The same first three steps, with the same service account; then applies `deployment/google-kubernetes-engine/` with the image's digest, waits for the rollout, checks every new pod runs that digest, and checks through the load balancer that a new pod answers `up`, reports "Kubernetes", and reports the caller's address rather than the load balancer's. The cluster must already exist |
| Deploy to AWS ECS | `.github/workflows/deploy-amazon-elastic-container-service.yml` | The same shape: sign in to AWS with GitHub's own token, as the role `github-deployer` (section 18); copy the image into ECR and check the digest; register `deployment/amazon-elastic-container-service/task-definition.yaml` with that digest as a new revision; point the service at it and wait until it is steady; check that the service kept the new revision and that its task runs the digest; check through the load balancer that a task started after the update answers "AWS ECS" and reports a caller's address that is not a private one. Everything the install file creates, the OpenID Connect provider and the role must already exist |
| Deploy to Azure Container Apps | `.github/workflows/deploy-azure-container-apps.yml` | Takes a published tag, or the newest; signs in to Azure as a managed identity that trusts GitHub's token (section 19); has Azure Container Registry import the image and checks the digest is unchanged; gives that digest to the existing app as a new revision; waits until that revision answers, names Azure, and reports `https`. The app must already exist |
| Deploy to Azure App Service | `.github/workflows/deploy-azure-app-service.yml` | The same shape, signing in as the same managed identity: import the image into Azure Container Registry and check the digest; give that digest to the existing web app, unless it already runs it; wait for a container with a new session to answer, name App Service, and report `https`. App Service has no revision to name, so the session tells a new container from the old. The web app must already exist |
| Deploy to Azure Kubernetes Service | `.github/workflows/deploy-azure-kubernetes-service.yml` | The shape of Deploy to Google Kubernetes Engine, signing in as Azure's managed identity: import the image into Azure Container Registry and check the digest; fetch the cluster's credentials; apply `deployment/azure-kubernetes-service/` with that digest; wait for the rollout and check every new pod runs that digest; check through the gateway that a new pod answers `up`, reports "Kubernetes", and reports a caller's address that is not a private one. The cluster must already exist |
| Deploy to Oracle Kubernetes Engine | `.github/workflows/deploy-oracle-kubernetes-engine.yml` | The shape of the other two Kubernetes workflows, signing in with a stored key (decision D17): install the OCI CLI; look up the registry's namespace and the cluster; copy the image into Oracle's registry and check the digest; apply `deployment/oracle-kubernetes-engine/` with that digest; wait for the rollout; check through the load balancer that a new pod answers and reports a caller's address that is not a private one. The cluster, the repository and the user `github-deployer` must already exist |
| Deploy to AWS EKS | `.github/workflows/deploy-amazon-elastic-kubernetes-service.yml` | The shape of the other Kubernetes workflows, signing in as Deploy to AWS ECS does, as the role `github-deployer` (section 23): copy the image into ECR and check the digest; look the cluster up and point `kubectl` at it; apply `deployment/amazon-elastic-kubernetes-service/` with that digest, the node pool first; wait for the rollout and check every new pod runs that digest; check through the load balancer that a new pod answers `up`, reports "Kubernetes", and reports a caller's address that is not a private one. The cluster, the role's leave to look it up and the role's access entry in it must already exist |

- **The image is built once.** Every cloud runs the same digest: the publish run's digest is the digest each deploy
  copies, checks and deploys. That is the design's one rule, shown rather than assumed.
- **The tag is `<YYYY.MMdd>.<run number>`**, in the America/Chicago time zone, the scheme of Signalbox's reusable build
  release. The application's own version stays `0.1.0` (decision D4); writing the tag into it is a later decision.
- **Nothing private is in the repository or the logs.** Oracle's workflow is the one exception to the next sentence, by decision D17: it signs in with a stored key, held as repository secrets. No cloud key exists: each cloud trusts GitHub's short-lived
  token for this repository's `main` branch. A cloud's identifiers, such as the Google project's ID and number, are
  repository secrets, which GitHub masks in the run logs that a public repository shows to everyone.
- **Every action is pinned to a commit**, and Signalbox's reusable workflow to a version tag, as in Matt's other
  repositories.
- **The workflow files carry full names, not acronyms**, by Matt's decision on 2026-11-28, so a reader months later knows what each one is without looking anything up. Six files were renamed that day, after every run recorded in section 14: `deploy-gcp-cloud-run.yml` to `deploy-google-cloud-run.yml`, `deploy-gcp-gke.yml` to `deploy-google-kubernetes-engine.yml`, `deploy-aws-ecs.yml` to `deploy-amazon-elastic-container-service.yml`, `deploy-aws-eks.yml` to `deploy-amazon-elastic-kubernetes-service.yml`, `deploy-azure-aks.yml` to `deploy-azure-kubernetes-service.yml`, and `deploy-oracle-oke.yml` to `deploy-oracle-kubernetes-engine.yml`. Only the file names changed. The name each workflow shows in the Actions tab and the steps inside it are as they were. GitHub keeps a workflow's runs under the file they ran from, so the passing runs in section 14 are under the old file names, and no workflow has run under its new one.
- **The folders under `deployment/` carry full names too, and every platform has one**, renamed the same day for the same reason: `gke` to `google-kubernetes-engine`, `aws-ecs` to `amazon-elastic-container-service`, `eks` to `amazon-elastic-kubernetes-service`, `aks` to `azure-kubernetes-service`, and `oke` to `oracle-kubernetes-engine`; `azure-container-apps` already had one. Two folders are empty on purpose, `google-cloud-run` and `azure-app-service`, each holding only a `.gitkeep` file so that git keeps the folder: those two platforms take their settings as options on commands, and an empty folder says so where a missing one would look forgotten. A folder's name is now its workflow's file name without `deploy-`. No setting in any file changed; the workflows and install files name the new paths, and none has run since.
- **The two top folders say what they hold**, renamed by Matt's decision on 2026-11-28: `src` became `application/` and `deploy` became `deployment/`. With the `Dockerfile` between them, the repository reads in the order the work happens: the application, the image's definition, and each platform's deployment settings. The `Dockerfile` copies from `application/`, and Publish image builds the solution there. Two things keep the old word on purpose: `WORKDIR /src` in the `Dockerfile`, which is a folder inside the build container, and the comment inside `application/.editorconfig`, a verbatim house copy that names the house path. The solution's layout otherwise follows the `dotnet-solution-architecture` skill as before.

## 17. Phase 3: Google Kubernetes Engine

The same image on GKE, deployed by hand first from `docs/INSTALL-gcp-gke.md`, then by a deploy workflow once those
steps pass (section 16). Decided by Matt on 2026-11-11 (decision D10).

- **An Autopilot cluster**, `multi-cloud`, in `us-central1`, the region of the image repository. Google runs, sizes and
  patches the nodes; the pod's requests, 0.1 vCPU and 256 MiB, are what is billed. Standard mode, with nodes to choose
  and patch, was the alternative.
- **Google's external HTTP load balancer in front, from an Ingress**, so a proxy sits in front of the container as on
  Cloud Run, and forwarded headers and Problem Details are tested through it again. A LoadBalancer Service, with
  nothing in front to rewrite the request, was the alternative. Plain HTTP on a public address; HTTPS needs a domain
  and a certificate.
- **The manifests are plain Kubernetes YAML in `deployment/google-kubernetes-engine/`**: a namespace, a deployment, a service and an ingress.
  The deployment's image is `${IMAGE}`, filled in by `envsubst` when it is applied, because the image's address holds
  the project's ID, which stays out of this repository.
- **Probes**: startup and liveness on `/healthz/ping`, which has no dependencies, so a failing dependency never
  restarts the pod; readiness on `/healthz/ready`, which the load balancer's health check follows. The grace period
  on a stop is 30 seconds, longer than the host's 8-second shutdown.
- **Settings are environment variables in the deployment**, as on Cloud Run: `Heartbeat__WaitInSeconds` is 60, and
  `ForwardedHeaders__ForwardLimit` is 2, because Google's load balancer appends two entries to `X-Forwarded-For`
  where Cloud Run's front end appends one (decision D11, found on the first deploy).
- **The deploy workflow applies the same manifests** as the manual steps, with the image named by digest, and acts as
  the service account Deploy to Google Cloud Run uses, given one more role: `roles/container.developer` on the
  project, which reaches the Kubernetes objects in the project's clusters. That is one cluster here; a project with
  others would narrow it with Kubernetes RBAC.
- **The Kubernetes row of the platform table** applies: "Kubernetes", the pod's name as the instance, no cloud provider. Nothing in
  a pod's environment says the cluster is Google's, and the design makes no network call, so GKE reports itself as
  any Kubernetes. Whether to change that, for example with a variable the deployment sets, is open until the first
  deploy shows what the environment holds.

## 18. Phase 4: AWS ECS on Fargate

The same image on Amazon ECS, deployed by hand first from `docs/INSTALL-aws-ecs.md`, then by a deploy workflow once
those steps pass (section 16). Each choice keeps AWS comparable with the two Google platforms. Decided by Matt on
2026-11-11, taking the recommendations (decision D12).

- **ECS on Fargate**, in `us-east-2` (Ohio), the AWS region nearest Chicago. AWS runs the servers, as Autopilot does
  on GKE. One task at Fargate's smallest size, 0.25 vCPU and 512 MiB, which is what is
  billed. ECS on EC2, with servers to size and patch, was the alternative.
- **An Application Load Balancer in front**, plain HTTP on port 80, forwarding to the task's port 8080, so a proxy
  sits in front of the container as on Cloud Run and GKE, and forwarded headers and Problem Details are tested a third
  time. The load balancer appends one entry to `X-Forwarded-For`, so the default `ForwardedHeaders:ForwardLimit` of 1
  applies with no setting: decision D11 seen from the other side. A public address on the task, with nothing in
  front, was the alternative. HTTPS needs a domain and a certificate, as on GKE.
- **The default VPC's public subnets**, two of them, because a load balancer needs two Availability Zones. The task
  gets a public address so it can pull its image and send its logs without a NAT gateway; its security group admits
  only the load balancer, on port 8080. Private subnets with a NAT gateway, about $1 more a day, were the alternative.
- **ECR holds the image**, copied from `ghcr.io` with `docker buildx imagetools create`, digest unchanged, as Artifact
  Registry does. The package on `ghcr.io` is public, so the copy needs no GitHub sign-in.
- **The task definition is YAML in `deployment/amazon-elastic-container-service/`**, registered with `--cli-input-yaml` so it can carry comments
  like the GKE manifests. Its image and its execution role are `${IMAGE}` and `${EXECUTION_ROLE_ARN}`, filled in by
  `envsubst`, because both hold the account's ID, which stays out of this repository. The execution role lets ECS
  pull the image and write the logs; the application calls no AWS API, so the task has no role of its own.
- **Health and stopping are platform settings.** The load balancer checks `/healthz/ready` every 10 seconds and needs
  two passes, where AWS's defaults are 30 seconds and five. It drains a task for 30 seconds, where AWS's default is
  300, before ECS sends the stop signal; ECS then waits 30 seconds, longer than the host's 8-second shutdown. There is
  no container health check, because the image has no `curl` to run one with: the load balancer's check decides, and
  ECS replaces a task it finds unhealthy. A new task starts before the old one stops, and ECS's deployment circuit
  breaker rolls back a deployment whose task never becomes healthy.
- **Settings are environment variables in the task definition**, as on the other platforms: `Heartbeat__WaitInSeconds`
  is 60, and nothing else is set.
- **Logs go to CloudWatch Logs**, one group, `/ecs/multi-cloud`, kept for 7 days.
- **The task runs as the image's non-root user with every Linux capability dropped**, as on GKE.
- **The manual steps run in a bash terminal on one's own computer**, with plain AWS CLI commands, signed in with `aws login`, which stores no long-lived key. The first design ran them in AWS CloudShell, the console's own terminal, as Google Cloud Shell ran Google's; CloudShell stays closed until AWS has verified a new account, and on 2026-11-28 it was still closed 17 days after this one was made (section 14). On Windows the terminal is Git Bash, and Docker Desktop does the image copy. Infrastructure as code, if it comes, comes later (section 2).
- **The account is a "new AWS experience" account**, the kind AWS now offers first. A Builder ID signs in instead of
  a root user, the region is fixed at `us-east-2` (chosen by AWS from the account's address, and the design's choice
  anyway), and AWS-managed policies limit what the account may do. Every service these steps use is on its Free Tier
  list: ECS, ECR, Elastic Load Balancing, VPC, IAM, CloudWatch Logs and CloudShell.
- **The deploy workflow signs in without a stored key**, decided by Matt on 2026-11-28. It is the Google plan: an IAM role, `github-deployer`, trusts GitHub's own token for this repository's `main` branch, and the account's ID is a repository secret. That needs an OpenID Connect identity provider in IAM. On 2026-11-11 AWS's pages read as if the new experience's policies deny `iam:*Provider*` on both its Free and Paid plans; on 2026-11-28 the account created the provider on the first try (section 14). The role may push to the one ECR repository, register task definitions, update and read the one service, read its tasks, pass the task's execution role to ECS, and read the load balancers' names. A stored access key, as Oracle's workflow uses (decision D17), was the alternative and was not needed.
- **Row 2 of the platform table** applies: "AWS ECS", `aws`, `aws_ecs`, and the region from `AWS_REGION`, with no
  service, revision or instance. The first deploy, on 2026-11-28, confirmed it (section 14).

## 19. Phase 5: Azure Container Apps

The same image on Azure Container Apps, deployed by hand first from `docs/INSTALL-azure-container-apps.md`, then by a deploy workflow once those steps pass (section 16). It is the first of three Azure phases; App Service (phase 6) and Azure Kubernetes Service (phase 7) follow and are designed when they start (decision D13). Each choice keeps Azure comparable with the platforms before it. Section 14 lists what the first deploy, on 2026-11-27, confirmed, and what this section still takes from Microsoft's documentation alone.

- **Container Apps is Azure's match for Cloud Run.** Azure runs the servers, gives the app a public HTTPS address, and replaces the app one revision at a time. Its smallest size, 0.25 vCPU and 0.5 GiB, is what the app asks for.
- **One resource group, `multi-cloud`, holds everything Azure creates for this repository**, in the `centralus` region (Iowa), the match for Google's `us-central1`. Deleting the group deletes all of it, which neither Google nor AWS offers so simply. Phases 6 and 7 use the same group and region.
- **Azure Container Registry holds the image**, copied from `ghcr.io` as Artifact Registry and ECR hold their copies. One registry, on the Basic tier, serves all three Azure phases. The copy is `az acr import`, which moves the image registry to registry with no Docker and leaves the digest unchanged (section 14). The package on `ghcr.io` is public, so the copy needs no GitHub sign-in. A registry's name is unique across all of Azure, so the install file shows a placeholder for it.
- **The app pulls its image as its own identity**, a managed identity that holds the pull role on the registry and nothing else. The registry's admin password stays off, so no password is stored anywhere.
- **Azure's ingress in front, public, forwarding to port 8080.** HTTPS ends at the ingress, on a name Azure provides with its own certificate, as on Cloud Run; plain HTTP is redirected to HTTPS, which is Azure's default. The ingress supplies one entry of `X-Forwarded-For`, so the default `ForwardedHeaders:ForwardLimit` of 1 applies and nothing sets it (decision D11).
- **One replica, always.** The least and the most are both 1, so the app never scales to zero and the heartbeat never stops. Scale to zero, Container Apps' default and what Cloud Run does, was the alternative.
- **Probes are platform settings**: startup and liveness on `/healthz/ping`, readiness on `/healthz/ready`, as on GKE. Without them Container Apps only checks that the port is open.
- **Settings are environment variables on the app**, as on every platform: `Heartbeat__WaitInSeconds` is 60, and nothing else is set. `PORT` is not set; Container Apps sets `CONTAINER_APP_PORT`, which the application does not read.
- **Logs go to a Log Analytics workspace**, which the Container Apps environment sends each replica's console to.
- **The app's definition is a YAML file, `deployment/azure-container-apps/container-app.yaml`**, as GKE's manifests and ECS's task definition are, created with `az containerapp create --yaml`. Its image, registry, identity and environment are filled in by `envsubst` when it is applied: the registry's name is the owner's own, and the other three hold the subscription's ID, which stays out of this repository. The file writes `allowInsecure: false` out, though it is Azure's default, because the command sends a setting the file leaves out as `null` and Azure refuses that one (section 14).
- **The manual steps run in Azure Cloud Shell**, the portal's own terminal, with plain Azure CLI commands, as Google Cloud Shell ran Google's. Infrastructure as code, if it comes, comes later (section 2).
- **The subscription is a free trial**: a $200 credit for 30 days from 2026-11-27. The three Azure phases are meant to fit inside both.
- **The deploy workflow signs in without a stored key**, as Google's does. A second managed identity, `github-deployer`, holds a federated credential that trusts GitHub's own token for this repository's `main` branch and no other. It has the Contributor role on the `multi-cloud` resource group only, which is enough to import an image, update the app and hand the app its pull identity; three narrower roles would do the same and were the alternative. The identity's client ID, the tenant's and subscription's IDs and the registry's name are repository secrets. A managed identity was chosen over an app registration because it lives in the resource group and is deleted with it. A free trial allows the federated credential, and its subject must be the exact one GitHub presents, numeric IDs included (section 14).
- **Row 3 of the platform table** applies: "Azure Container Apps", `azure`, `azure.container_apps`, the app's name as the service, its revision, and the replica's name as the instance, with no region. The images published before this row was added, `2026.1111.5` the newest, do not hold it: on Container Apps they report "Kubernetes", because a replica carries Kubernetes's variable too (section 14). Image `2026.1127.6` is the first that names Azure.

## 20. Phase 6: Azure App Service

The same image on Azure App Service, run as a custom container, deployed by hand first from `docs/INSTALL-azure-app-service.md`, then by a deploy workflow once those steps pass (section 16). It reuses what phase 5 made: the `multi-cloud` resource group, the registry and the image in it, and the identity that pulls. Decided by Matt on 2026-11-27, taking the recommendations, and changed the same day where the free trial's quota forced it (decision D14). Section 14 lists what the first deploy confirmed and what is still open.

- **App Service is Azure's long-standing web hosting**, here running an image instead of code. Unlike the other platforms, an app does not get servers of its own: it runs on an App Service plan, a fixed set of servers that is billed whether or not the app is busy.
- **A Linux plan on the Free tier, F1, in `westus3`.** The design first chose the Basic tier, B1, in `centralus`: the smallest tier Microsoft's own tutorial uses, and one that offers Always On. The free trial allowed no B1 and no F1 server there, and no F1 server in five more regions; `westus3` was the first region tried that allowed one. The Free tier runs a custom container, which Microsoft's pages do not say. The plan is in a different region from the registry, so the image is pulled across regions.
- **The app's name is the owner's own.** It becomes the public address, `<name>.azurewebsites.net`, so it is unique across all of Azure and the install file shows a placeholder for it.
- **The app pulls its image as phase 5's identity**, `multi-cloud-pull`, which already holds the pull role on the registry. No password is stored, and the registry's admin user stays off.
- **Settings are options on commands, with no file in `deployment/`**, as on Cloud Run. App Service's own form for a whole app's settings is a deployment template, which is infrastructure as code and comes later if at all (section 2).
- **The port is a setting.** App Service assumes a container listens on port 80, so `WEBSITES_PORT` is 8080. It is App Service's own setting, read by the platform and not by the application; `PORT` is expected to stay unset.
- **HTTPS ends at App Service's front end**, on a name and a certificate Azure provides. HTTPS Only is on, so plain HTTP is redirected, as on Container Apps. How many entries the front end adds to `X-Forwarded-For` is not documented: the default `ForwardedHeaders:ForwardLimit` of 1 applies until the first deploy shows otherwise (decision D11).
- **Always On is not set.** The Free tier does not offer it. App Service may unload an app that gets no requests, as Cloud Run stops an idle instance, and the heartbeat then stops until the next request; whether and when it does here has not been watched.
- **The health check is `/healthz/ready`**, called once a minute. App Service has one check, not three probes, and with one instance it does not take the instance out of service: after an hour of failures it replaces it.
- **App Service's own cookies are off.** By default its front end adds two cookies to every response to keep a browser on one instance. The application keeps nothing between requests and sets no cookie (section 4.4), so client affinity is switched off.
- **The stop limit is 30 seconds.** App Service waits 5 seconds by default after the stop signal, shorter than the host's 8-second shutdown; the setting `WEBSITES_CONTAINER_STOP_TIME_LIMIT` raises it, as GKE's grace period and ECS's stop timeout are raised.
- **`Heartbeat__WaitInSeconds` is 60**, an app setting, which App Service hands to the container as an environment variable.
- **Logs go to the app's own log files**, read with `az webapp log tail`. Sending them to the Log Analytics workspace is a later step.
- **Row 4 of the platform table** applies: "Azure App Service", `azure`, `azure.app_service`, the app's name as the service, the region, and the instance, with no revision. An image published before the row was added reports "Container, platform not identified"; image `2026.1127.7` is the first that names App Service.

## 21. Phase 7: Azure Kubernetes Service

The same image on Azure Kubernetes Service, deployed by hand from `docs/INSTALL-azure-aks.md`. It reuses phase 5's resource group, region and registry. It is the Azure match for phase 3, and where it can it repeats phase 3's choices, so that what differs between the two clouds' Kubernetes shows. Decided by Matt on 2026-11-27, taking the recommendations (decision D15). Section 14 lists what the first deploy confirmed and what is still open.

- **An ordinary AKS cluster, not AKS Automatic.** Automatic is the match for GKE's Autopilot: Azure runs and sizes the nodes. It comes with a paid control plane and extras of its own, and Microsoft's page states no smallest size for it. A free trial allows 4 cores in a region, so the cluster is an ordinary one, on the free tier of the control plane.
- **One node with 4 cores.** AKS requires the machines of a cluster's first node pool to have at least 4 cores and does not allow the burstable B sizes there. That one node is the whole of a free trial's allowance in the region. The size is `Standard_D4s_v7`: the free trial is barred from the older 4-core sizes in `centralus` (section 14). GKE's Autopilot billed for a pod's 0.1 core; here the whole machine is billed by the hour.
- **The cluster stays until every cloud is proven.** It is the only Azure phase whose resources cost credit while idle, and deleting it once the phase was confirmed was the recommendation. Matt keeps it running, as the GKE cluster has been kept since phase 3, so that one image can be shown on every platform at once; then everything is torn down together (section 2).
- **The cluster pulls from phase 5's registry as its own identity.** `--attach-acr` gives the cluster's identity the pull role, as the role assignment did for GKE's nodes. No password is stored.
- **A Gateway and a route, not an Ingress.** GKE's files put Google's load balancer in front with an Ingress. Microsoft supports the Ingress controller in AKS's application routing only through November 2026, and names the Gateway API as what replaces it. The cluster is created with that option, and `deployment/azure-kubernetes-service/gateway.yaml` holds a Gateway of the class it provides and a route that sends every request to the service. A proxy still sits in front of the container, so forwarded headers and Problem Details are tested through it again. Plain HTTP on a public address, as on GKE; HTTPS needs a domain and a certificate.
- **The other files are GKE's.** `deployment/azure-kubernetes-service/` has the same namespace, the same deployment and a service without Google's annotation. The probes, the 30-second grace period, the non-root user and the dropped capabilities are unchanged.
- **The gateway's service keeps the caller's address, and `ForwardedHeaders:ForwardLimit` is not set.** By default the load balancer in front of the gateway hands a request to a node, which passes it on under its own address, so the gateway reports the node as the caller. `deployment/azure-kubernetes-service/gateway.yaml` sets the service's `externalTrafficPolicy` to `Local`, through a ConfigMap the Gateway names, and unsets three health probe annotations as Microsoft's page requires with it. With that, the gateway's one entry in `X-Forwarded-For` is the caller's, and the default limit of 1 is right. It is a platform setting, in the spirit of decision D11, though the cause differs from GKE's (section 14).
- **Logs are read with `kubectl logs`.** Sending the pod's console to the Log Analytics workspace is an add-on, left for later.
- **The deploy workflow comes after the manual steps pass**, as on every platform. It follows Deploy to Google Kubernetes Engine and signs in as Azure's `github-deployer` (section 16).
- **The Kubernetes row of the platform table** applies: "Kubernetes", the pod's name as the instance, no cloud provider, as on GKE. Nothing in a pod's environment is expected to say the cluster is Azure's, so no new row and no new image are needed.

## 22. Phase 8: Oracle Kubernetes Engine

The same image on Oracle Cloud, deployed by hand from `docs/INSTALL-oracle-oke.md`, in the account's home and only region, `us-chicago-1`. Recommended on 2026-11-28, and built that way by Matt the same day (decision D16). Section 14 lists what the first deploy confirmed and what is still open.

- **Oracle has two managed ways to run a container, and only one is open.** Container Instances hands Oracle an image and no servers, and was the first choice. Read from the account on 2026-11-28: in `us-chicago-1` the service offers one shape, `CI.Standard.E4.Flex`, and the free trial's limit for that family's cores, `standard-e4-core-count`, is 0 in all three availability domains, where Oracle's page says a trial has 6. Oracle Kubernetes Engine runs on ordinary virtual machines, and the trial has cores for those: 13 of the E5 family and 16 of the E3 in each domain. So the phase is Kubernetes, a third time. A limit increase was not asked for; the lab ends within the week.
- **Oracle's free ARM machines cannot run the image.** It is built for `linux/amd64` only. Building it for two processor types from the one `Dockerfile` was considered and set aside: every platform would then run the same tag but not the same bytes, which is the claim the digest check exists to prove.
- **A basic cluster with one AMD node**, 1 OCPU and 8 GB, with a public address for the Kubernetes API and a private node. Basic is the kind without the paid extras; the trial allows one. The node is billed by the hour against the trial's credit.
- **The cluster is created in the console, with Quick create.** It is the one step in any install file that is not a command. Oracle's command line creates a cluster only inside a network that already exists: a virtual network, a subnet each for the API, the nodes and the load balancers, an internet gateway, a NAT gateway, and their security rules. Quick create builds those and the cluster and the node together. Every step after it is a command.
- **A service of type LoadBalancer is the way in, with no Ingress or Gateway.** Oracle's load balancer reads HTTP itself when the service asks for it, so `deployment/oracle-kubernetes-engine/service.yaml` is a service with annotations: Oracle's load balancer and not its network one, the flexible shape at 10 Mbps, the size the free tier covers, and the HTTP protocol. A proxy sits in front of the container, as on every platform. Plain HTTP on a public address; HTTPS needs a domain and a certificate.
- **`ForwardedHeaders:ForwardLimit` is not set.** Oracle documents that its load balancer appends the caller's address to `X-Forwarded-For`, one entry when the caller sends none, so the default of 1 is expected to be right. AKS showed that what a platform documents and what the application sees can differ, so the first deploy decides (decision D11).
- **Oracle's registry holds the image**, copied from `ghcr.io`, digest unchanged, as on the other clouds. The repository is public, as the package on `ghcr.io` is, so the cluster pulls with no secret. Pushing needs an auth token, a password Oracle generates for the user: it is the first stored secret any phase has needed, it stays with Matt, and no file in this repository holds it.
- **The copy is `skopeo`**, which moves an image registry to registry without running it. Oracle's Cloud Shell has Podman and no Docker, on an ARM processor, where the image is for AMD.
- **The other files are AKS's.** `deployment/oracle-kubernetes-engine/` has the same namespace and the same deployment. The probes, the 30-second grace period, the non-root user and the dropped capabilities are unchanged.
- **Logs are read with `kubectl logs`.**
- **The deploy workflow signs in with a stored key** (decision D17). Oracle documents exchanging another issuer's token for a short-lived Oracle one, and does not name GitHub among the issuers it lists; its setup needs an identity domain, two applications and a trust, and the exchange still needs an application's secret. So the workflow acts as an Oracle user made for it, `github-deployer`, whose group may use clusters and manage registry repositories in the tenancy, and who is bound to the cluster-admin role inside the one cluster. Five repository secrets hold what it needs: the user's and the tenancy's identifiers, the API key's fingerprint and private key, and the user's auth token for the registry. The workflow looks up the registry's namespace and the cluster's identifier for itself. Matt made the user, its key and the secrets on 2026-11-28, and the workflow passed on its first run the same day (section 14).
- **The Kubernetes row of the platform table** applies: "Kubernetes", the pod's name as the instance, no cloud provider, as on GKE and AKS. No new row and no new image are needed.

## 23. Phase 9: Amazon EKS

The same image on Amazon Elastic Kubernetes Service, deployed by hand from `docs/INSTALL-aws-eks.md`, in `us-east-2`. It is a second way to run the image on AWS and the fourth Kubernetes, after GKE, AKS and OKE. Matt added the phase on 2026-11-28, once the first eight were done. It reuses what phase 4 made: the sign-in, the default VPC and its two subnets, and the ECR repository with the image already in it. Matt decided its three choices on 2026-11-28, taking the recommendations (decision D18). Section 14 lists what was read from the account before this was written, and what the first deploy by hand confirmed the same day: every step ran as written.

- **EKS Auto Mode runs the nodes.** It is AWS's match for GKE's Autopilot: the cluster starts a node when a pod needs one, patches it, and removes it when nothing needs it. It also carries the parts an ordinary EKS cluster has installed by hand: pod networking, DNS, and the controller that makes load balancers. So the install is two roles, one tag and one cluster, and then the same four `kubectl` steps as the other clusters. AKS and OKE were ordinary clusters with a node chosen by hand, so the four clusters now show both kinds twice.
- **Two alternatives were set aside.** A managed node group is the ordinary kind of cluster: one node of a named size, and the cheaper of the two, by up to about $2 a day with the smallest node. Its load balancer controller is not built in. Installing AWS's controller needs Helm, a long policy, a role and an add-on, about ten more steps and a tool the other guides do not use; the older controller that needs no install makes a kind of load balancer AWS no longer recommends. Fargate profiles run each pod with no node at all, as phase 4 runs its task. They accept only private subnets, which the default VPC does not have, so they need new subnets and a NAT gateway, and they need the same controller installed.
- **The node's size is named in a file, `deployment/amazon-elastic-kubernetes-service/nodepool.yaml`.** The cluster is created with AWS's `system` node pool only, and without its `general-purpose` pool, which may start any machine of the C, M and R families. Our own pool allows two sizes, `c7i-flex.large` and `m7i-flex.large`, each with 2 cores. There are two reasons. The cost is then known. And a new AWS account on the Free plan may start only ten sizes, of which these two are the only ones Auto Mode will use (section 14); AWS's own pool may ask for a size the account is refused. The file works the same on a paid account.
- **The account lets a cluster start a node, and only a real cluster could say so.** AWS's printed policy for Free plan accounts denies a call Auto Mode may use to start one. The account had already been allowed one thing that policy denies, and IAM's simulator said this call was allowed too. The first deploy settled it: the cluster started a `c7i-flex.large` node (section 14). A managed node group in the same cluster was the fallback, and was not needed.
- **An Ingress is the way in, and Auto Mode turns it into an Application Load Balancer**: the same kind of load balancer phase 4 creates with three commands, here created by the cluster from `deployment/amazon-elastic-kubernetes-service/ingress.yaml`. It is public, plain HTTP on port 80, and sends each request straight to the pod's own address. A proxy sits in front of the container, as on every platform; HTTPS needs a domain and a certificate. The file holds three objects, because Auto Mode wants the load balancer's settings in an object of its own kind beside the Ingress class. A service of type LoadBalancer, as on OKE, was the alternative: on AWS it makes a load balancer that passes bytes along and adds no `X-Forwarded-For`.
- **The two subnets get a tag.** Auto Mode places a public load balancer only in subnets tagged `kubernetes.io/role/elb`. It is the one change these steps make to something phase 4 also uses, and it does not affect phase 4.
- **`ForwardedHeaders:ForwardLimit` is not set.** The load balancer is the kind phase 4 confirmed appends one entry to `X-Forwarded-For`, so the default of 1 was expected to be right (decision D11). The first deploy confirmed it: the application saw the caller's public address (section 14).
- **The load balancer's health check is `/healthz/ready`, and it lets a stopping pod go after 30 seconds**, as phase 4's target group does. Both are annotations on the Ingress. Auto Mode's page does not list them among the ones it reads or the ones it refuses; the target group the cluster made carries both (section 14). A rollout still loses about one request, because nothing makes it wait for the load balancer (section 14).
- **The other files are AKS's.** `deployment/amazon-elastic-kubernetes-service/` has the same namespace, the same deployment and the same service. The probes, the 30-second grace period, the non-root user and the dropped capabilities are unchanged.
- **Two roles, made by hand.** The cluster acts as `multi-cloud-eks-cluster`, which holds AWS's five policies for Auto Mode, to start nodes and make load balancers. A node acts as `multi-cloud-eks-node`, which holds two: one to join the cluster and one to pull from ECR. So the image is pulled with no password, as on every platform.
- **The cluster's API has a public address, and so does the node.** The default VPC has only public subnets. The node's security group, which EKS makes, admits only the cluster's own traffic, as phase 4's task admits only its load balancer. Private subnets with a NAT gateway were the alternative, at about $1 more a day.
- **Access is by access entries, not the older ConfigMap.** The identity that creates the cluster is its administrator. Nobody else has any access until an entry gives it.
- **Logs are read with `kubectl logs`.** Sending them to CloudWatch Logs, where phase 4's go, is an add-on, left for later.
- **It costs about $5.50 a day, an estimate from AWS's price lists on 2026-11-28**: $2.40 for the cluster, about $2.05 for a `c7i-flex.large` node, about a tenth more on the node as Auto Mode's own fee, and about $0.90 for the load balancer and three public addresses. Phase 4 costs about $1.20 a day beside it. The account's $120 credit covers both for about two weeks.
- **The deploy workflow comes after the manual steps pass**, as on every platform. Deploy to AWS EKS was written on 2026-11-28, once they had, and its first run passed the same day (sections 14, 16). It follows Deploy to Azure Kubernetes Service and signs in as Deploy to AWS ECS does, as the role `github-deployer`, with no stored key. The role needs two things more: leave to look up the one cluster, `eks:DescribeCluster`, in a second inline policy named `deploy-eks`, and an access entry in the cluster. The entry makes it the cluster's administrator, because the workflow applies objects that belong to the whole cluster: the namespace, the node pool and the Ingress class. That is what Oracle's `github-deployer` holds in its cluster (section 22). It already may push to the ECR repository.
- **The Kubernetes row of the platform table** applies: "Kubernetes", the pod's name as the instance, no cloud provider, as on GKE, AKS and OKE. Nothing in a pod's environment is expected to say the cluster is Amazon's, so no new row and no new image are needed. The row above it for AWS ECS looks for a variable only ECS sets.
