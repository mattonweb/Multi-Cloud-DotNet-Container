# Amazon Elastic Container Service

One file tells Amazon Elastic Container Service (ECS) how to run the container image. The [install guide](../../docs/INSTALL-aws-ecs.md) registers it with AWS, then creates the load balancer and the service with commands.

## task-definition.yaml

Describes the container ECS runs. ECS calls one running copy of it a task.

The file sets:

- **Fargate.** AWS provides the machine the task runs on. You create no server.
- **The size**: a quarter of a CPU core and 512 MiB of memory. Fargate bills for the size the task asks for.
- **The port** the container listens on, 8080.
- **One setting for the application**, passed as an environment variable. It writes a heartbeat line to the log every 60 seconds.
- **30 seconds to stop.** A task that is being replaced gets that long to finish its work.
- **No extra Linux permissions.** Every one is removed. The image already runs as an ordinary user, not as root.
- **Where the logs go.** Each line the application writes is sent to CloudWatch Logs, in the group `/ecs/multi-cloud`.
- **The execution role.** ECS acts as this role to pull the image and write the logs.

The file has two blanks, `${IMAGE}` and `${EXECUTION_ROLE_ARN}`. The install steps fill them in. Both contain the AWS account's ID, so they are never written into this repository.

## What is not in this file

The task definition says what to run. Two more pieces are needed, and the install guide creates both with commands:

- **A service**, which keeps one task running and starts a new one when a task stops.
- **A load balancer**, which gives the application a public name and checks `/healthz/ready` to decide whether the task is healthy.
