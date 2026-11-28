# The application

This folder holds the .NET solution behind [Multi-Cloud DotNet Container](../README.md): one small ASP.NET Core application that is built into one container image and deployed unchanged to every platform.

It is a lightweight deployment verification application, designed to validate cloud infrastructure and container configuration before deploying a production workload. It provides a set of endpoints and logging behaviors that let you verify connectivity, health checks, HTTP traffic, and error handling without introducing the complexity of a real application.

The application includes:

- **Health check endpoints** to support platform health probes and external uptime monitoring.
- **Periodic heartbeat logging** with a unique session identifier, making it easy to verify log delivery and distinguish between application instances or successive runs.
- **Intentional failure endpoints** to test error handling, logging, and platform monitoring of application failures.
- **An in-memory Notes API** that accepts all supported HTTP methods, allowing you to verify that firewalls, ingress rules, and network policies permit the expected HTTP traffic.
- **A JSON root endpoint** that reports the application's view of its current runtime environment. No HTML pages are served; the application is entirely API-driven.

To build it, test it and run it on your own computer, follow [Local development with Docker](../deployment/local-docker/INSTALL.md). [DECISIONS.md](../DECISIONS.md) lists the choices behind it, and the reason for each.

## In this folder

- `Multi-Cloud Container Solution.slnx` — The solution file.
- [`MultiCloud.Application.Web/`](MultiCloud.Application.Web/) — The web application: the controllers, the logging setup, and the settings.
- [`MultiCloud.Adapter.Platform/`](MultiCloud.Adapter.Platform/) — Detects the hosting platform and describes it.
- [`MultiCloud.Adapter.Notes/`](MultiCloud.Adapter.Notes/) — The in-memory Notes database.
- [`MultiCloud.Orchestrator.Heartbeat/`](MultiCloud.Orchestrator.Heartbeat/) — The background heartbeat.
- [`MultiCloud.Test.Unit/`](MultiCloud.Test.Unit/) — The unit tests.
- `Directory.Build.props` and `.editorconfig` — Build settings and code style shared by every project.

## Application stack

- **.NET 10 and C# 14** — Built using .NET SDK `10.0.402` on the development machine.
- **ASP.NET Core MVC** — Controllers without views. Responses are JSON or Problem Details, except for the plain-text health probes.
- **Serilog** — Writes structured JSON log events to the console, one JSON object per line. Each event includes a timestamp, severity, rendered message, and OpenTelemetry-compatible session and platform property names.
- **Entity Framework Core with SQLite in-memory mode** — Provides a relational data store without writing to disk. All data is lost when the application restarts.
- **MSTest** — Unit testing framework.

The container base images, Entity Framework Core, and the Microsoft.Extensions abstractions use the .NET `10.0.14` servicing release.

## HTTP API

All routes use lowercase URLs. The request collection in [`MultiCloud.Application.Web/MultiCloud.Application.Web.http`](MultiCloud.Application.Web/MultiCloud.Application.Web.http) contains an example request for every supported route and HTTP method.

| Method  | Route                | Response                                                                                                                                   |
| ------- | -------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| GET     | `/`                  | JSON containing the detected platform, session identifier, application version, environment, request information, and available GET routes |
| GET     | `/healthz/ping`      | `200 OK` with `up`; always succeeds and has no dependencies                                                                                |
| GET     | `/healthz/ready`     | `200 OK` with `ready` once started; `503 Service Unavailable` while starting or stopping                                                   |
| GET     | `/healthz/error/500` | `500 Internal Server Error` with Problem Details and an error log containing the exception                                                 |
| GET     | `/healthz/error/403` | `403 Forbidden` with Problem Details and a warning log                                                                                     |
| GET     | `/api/notes`         | `200 OK` with all notes as a JSON array                                                                                                    |
| GET     | `/api/notes/{id}`    | `200 OK` with the note, or `404 Not Found`                                                                                                 |
| HEAD    | `/api/notes/{id}`    | `200 OK` or `404 Not Found`, without a response body                                                                                       |
| OPTIONS | `/api/notes`         | `204 No Content` with `Allow: GET, POST, OPTIONS`                                                                                          |
| POST    | `/api/notes`         | `201 Created` with a `Location` header; `text` is required and `done` defaults to `false`                                                  |
| PUT     | `/api/notes/{id}`    | `200 OK` or `404 Not Found`; both `text` and `done` are required                                                                           |
| PATCH   | `/api/notes/{id}`    | `200 OK` or `404 Not Found`; updates whichever of `text` and `done` is supplied                                                            |
| DELETE  | `/api/notes/{id}`    | `204 No Content` or `404 Not Found`                                                                                                        |

### API behavior

- Note text must be 1 to 200 characters long and cannot be only whitespace.
- Invalid note data returns `400 Bad Request` with Problem Details.
- Every response includes `X-Session-Id` and `X-Platform` headers.
- Every Problem Details response includes a `sessionId` property.
- Errors generated by the application use Problem Details (RFC 9457, `application/problem+json`), including unknown routes (`404`) and unsupported HTTP methods (`405`).

The session and platform headers help distinguish application-generated responses from errors generated by upstream proxies, load balancers, or other infrastructure components.

The two health probes return plain text rather than JSON. All other application responses are JSON or Problem Details; the application does not serve HTML pages.

## Configuration

Application settings are defined in [`appsettings.json`](MultiCloud.Application.Web/appsettings.json) and can be overridden using environment variables. The double underscore (`__`) represents the configuration hierarchy separator (`:`).

|Environment variable|Default|Description|
|---|---|---|
|`Heartbeat__WaitInSeconds`|`600`|Interval, in seconds, between `Running` heartbeat messages. Minimum: 1|
|`Diagnostics__ErrorRoutesEnabled`|`true`|Enables or disables the two intentional error endpoints. When disabled, they return `404`|
|`Host__ShutdownTimeoutInSeconds`|`8`|Maximum time the host waits for outstanding work during shutdown|
|`ForwardedHeaders__ForwardLimit`|`1`|Number of rightmost `X-Forwarded-For` entries to trust. Normally one per trusted proxy; GKE uses `2`|
|`Notes__DatabaseName`|`Notes`|Name of the in-memory database|
|`Serilog__*`|Console, JSON, `Information`|Logging configuration, including minimum levels and sinks|
|`PORT`|Not set|Listening port supplied by the hosting platform, when applicable|

## Platform detection

When it starts, the application works out where it is running. It reads environment variables only, in the order below, and stops at the first one that is set. It makes no network call.

| Order | Variable that is set | Platform name | `cloud.provider` / `cloud.platform` | Other values it reads |
|---|---|---|---|---|
| 1 | `K_SERVICE` | Google Cloud Run | `gcp` / `gcp_cloud_run` | Service `K_SERVICE`, revision `K_REVISION` |
| 2 | `ECS_CONTAINER_METADATA_URI_V4` | AWS ECS | `aws` / `aws_ecs` | Region `AWS_REGION` |
| 3 | `CONTAINER_APP_NAME` | Azure Container Apps | `azure` / `azure.container_apps` | Service `CONTAINER_APP_NAME`, revision `CONTAINER_APP_REVISION`, instance `CONTAINER_APP_REPLICA_NAME` |
| 4 | `WEBSITE_SITE_NAME` | Azure App Service | `azure` / `azure.app_service` | Service `WEBSITE_SITE_NAME`, region `REGION_NAME`, instance `WEBSITE_INSTANCE_ID` |
| 5 | `KUBERNETES_SERVICE_HOST` | Kubernetes | none | Instance `HOSTNAME`, which is the pod's name |
| 6 | `DOTNET_RUNNING_IN_CONTAINER` | Container, platform not identified | none | Instance `HOSTNAME` |
| 7 | none of the above | Local process | none | Instance: the machine's name |

The platform name appears in the answer from `GET /` and in the `X-Platform` response header. The two cloud values are the names OpenTelemetry defines, and they go on every log line. A row with no standard value leaves them out ([DECISIONS.md](../DECISIONS.md), D3).

- **Azure Container Apps is checked before Kubernetes.** Container Apps runs on Kubernetes, so its containers have `KUBERNETES_SERVICE_HOST` set as well.
- **All four Kubernetes services report "Kubernetes".** Nothing in a pod's environment says which cloud the cluster belongs to.

## Heartbeat

A background task writes a heartbeat line to the log. It shows that log lines are reaching the log system, and it tells one run of the application from the next.

| Kind | When | Sequence number |
|---|---|---|
| `Started` | Once, as soon as the application starts | 0 |
| `Running` | Every `Heartbeat__WaitInSeconds` seconds after that | 1, 2, 3, and so on |
| `Stopping` | Once, when the application is told to stop | The next number |

- **A gap in the sequence numbers means a log line was lost.**
- **A `Stopping` line is written only on a polite shutdown.** A container that is killed writes none. A `Started` line from a new run, with no `Stopping` line from the run before, is the sign of that.

## Log lines

The application writes each log line to the console as one JSON object. Every platform collects the console.

Each line has `time`, `severity`, and `message`. `severity` is one of `DEBUG`, `INFO`, `WARNING`, `ERROR`, or `CRITICAL`. A line about a failure also has `exception`.

Every line also carries these properties. The names are the ones OpenTelemetry defines, so a log system that knows them recognizes them.

| Property | Value |
|---|---|
| `service.name` | `multi-cloud-dotnet-container` |
| `service.version` | The application's version |
| `service.instance.id` | The session identifier |
| `deployment.environment.name` | The environment's name, such as `Production` |
| `cloud.provider`, `cloud.platform`, `cloud.region` | From platform detection, when known |
| `host.name` | The machine's name. In a container, this is the container's host name |

A session is one run of one copy of the application. Its identifier is on every log line and in the `X-Session-Id` response header, so a response can be matched to the log lines of the copy that sent it.
