# Azure App Service

This folder has no settings file. App Service takes its settings as options on Azure CLI commands, so there is nothing to keep in a file.

The [install guide](../../docs/INSTALL-azure-app-service.md) runs those commands. They set:

- **The plan.** App Service runs an app on a plan, which is the set of servers the app uses. The guide creates one on the Free tier.
- **The image** the web app runs, and the identity it pulls the image as. An identity is an account for a program.
- **HTTPS only.** Plain HTTP is redirected to HTTPS.
- **The port** the container listens on, 8080. App Service expects port 80 unless told otherwise.
- **30 seconds to stop.** A container that is being replaced gets that long to finish its work.
- **One setting for the application**, passed as an environment variable. It writes a heartbeat line to the log every 60 seconds.
- **The health check.** App Service calls `/healthz/ready` to decide whether the app is healthy.
- **No cookies.** App Service adds two cookies to every response unless told not to. The application sets none, so the guide switches them off.
