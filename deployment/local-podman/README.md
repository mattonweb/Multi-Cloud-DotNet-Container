# Local, with Podman

This folder has no settings file. On your own computer, Podman takes its settings as options on one command, `podman run`.

Podman is another tool that builds and runs containers. It reads the same `Dockerfile` as Docker and produces the same kind of image. The [install guide](INSTALL.md) builds the image with `podman build`, then starts a container from it with four options:

- **`--detach`** runs the container in the background.
- **`--name multi-cloud`** gives the container a name, so later commands can refer to it.
- **`--publish 8080:8080`** connects port 8080 on your computer to port 8080 in the container. The application then answers at `http://localhost:8080`.
- **`--env Heartbeat__WaitInSeconds=15`** passes one setting to the application. It writes a heartbeat line to the log every 15 seconds.

These steps were written from Podman's documentation and have not been run yet. The guide says so at its top, and lists what differs from Docker.
