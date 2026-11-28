# Google Cloud Run

This folder has no settings file. Cloud Run takes its settings as options on one command, `gcloud run deploy`, so there is nothing to keep in a file.

The [install guide](../../docs/INSTALL-gcp-cloud-run.md) runs that command with four options:

- **`--image`** names the container image to run.
- **`--region us-central1`** picks where it runs.
- **`--allow-unauthenticated`** makes the service public, so anyone with its address can call it.
- **`--set-env-vars Heartbeat__WaitInSeconds=60`** passes one setting to the application. It writes a heartbeat line to the log every 60 seconds.

Cloud Run supplies the rest: a public HTTPS address, the port the container listens on, and a running copy of the container whenever a request arrives.
