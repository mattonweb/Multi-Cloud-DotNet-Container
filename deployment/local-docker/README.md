# Local, with Docker

This folder has no settings file. On your own computer, Docker takes its settings as options on one command, `docker run`.

The [install guide](INSTALL.md) builds the container image from the `Dockerfile` at the top of the repository, then starts a container from it with four options:

- **`--detach`** runs the container in the background.
- **`--name multi-cloud`** gives the container a name, so later commands can refer to it.
- **`--publish 8080:8080`** connects port 8080 on your computer to port 8080 in the container. The application then answers at `http://localhost:8080`.
- **`--env Heartbeat__WaitInSeconds=15`** passes one setting to the application. It writes a heartbeat line to the log every 15 seconds.

A container is a running process started from an image and kept apart from the rest of your computer. Nothing here needs a cloud account.
