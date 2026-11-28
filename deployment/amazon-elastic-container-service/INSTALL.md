# Install: AWS ECS on Fargate

Deploys the published container image, unchanged, to Amazon ECS on AWS Fargate. The deployment uses one task, the task definition in `deployment/amazon-elastic-container-service/`, and an Application Load Balancer that gives the app a public address ([DECISIONS.md](../../DECISIONS.md), D12).

## Before you begin

These instructions have no placeholders to fill in. The commands look up your AWS account's ID for themselves. Do not commit your account's ID or your app's address to this repository.

## Prerequisites

- **An AWS account.** AWS verifies a new account before every service opens. Until it has, AWS CloudShell, the console's own terminal, answers that it is unable to create the environment. These steps do not use CloudShell.
- **The AWS CLI, version 2.32.0 or later**, on your own computer. Check with `aws --version`. On Windows, open a new terminal after installing it, or the `aws` command is not found.
- **Docker, running**, with the `buildx` plugin. Docker Desktop includes it. Check with `docker buildx version`.
- **A bash terminal** that has `envsubst` and `curl`. On macOS and Linux, use the terminal you have. On Windows, use **Git Bash**, which comes with Git for Windows; open it from the Start menu. The Windows command `bash` opens a different shell, which does not have the AWS CLI. To paste into Git Bash, right-click in its window and choose **Paste**; Ctrl+V does not paste there, and a paste made right after it arrives damaged. A damaged line starts with `^[[200~`: press Ctrl+C instead of Enter, because Enter still runs the part of the line inside `$( )`.
- **An image on `ghcr.io`** that the **Publish image** workflow pushed, such as `2026.1128.9`. The package is public, so AWS copies it without signing in to GitHub.

**All commands in this guide run in that bash terminal, on your own computer**, from a clone of this repository, because the Run steps read the file in `deployment/amazon-elastic-container-service/`. The first time, clone it:

```bash
git clone https://github.com/mattonweb/Multi-Cloud-DotNet-Container.git
```

```bash
cd Multi-Cloud-DotNet-Container
```

After that, open the directory with `cd Multi-Cloud-DotNet-Container` and run `git pull` to get the latest changes.

**Cost.** The load balancer, the task and their three public addresses cost money for every hour they exist, about $1.20 a day in total when this was written. Check AWS's price lists for current prices, and delete everything when you are done with it.

## Sign in

1. **Sign in to AWS.** Your browser opens. When the command asks for a region, type `us-east-2`. The sign-in lasts up to 12 hours; run this again when it ends.

   ```bash
   aws login
   ```

2. **Check who you are.** Expect a line that starts `arn:aws:`.

   ```bash
   aws sts get-caller-identity --query Arn --output text
   ```

## Every terminal session

Shell variables are lost when you close the terminal. Run these four commands at the start of every session. They only look things up.

1. **Set the session's options.** The first stops Git Bash on Windows from rewriting a value that starts with `/`, such as `/ecs/multi-cloud`, into a Windows path; it does nothing on macOS and Linux. The second stops the AWS CLI from pausing long answers. The third names the region.

   ```bash
   export MSYS_NO_PATHCONV=1 AWS_PAGER="" AWS_REGION=us-east-2
   ```

2. **Name the account's registry.** Expect `registry named`.

   ```bash
   ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text) && REGISTRY=$ACCOUNT_ID.dkr.ecr.$AWS_REGION.amazonaws.com && echo "registry named"
   ```

3. **Find the default network.** Expect an identifier that starts `vpc-`. If it prints `None`, the account has no default network, which these steps rely on: stop there.

   ```bash
   VPC_ID=$(aws ec2 describe-vpcs --filters Name=is-default,Values=true --query 'Vpcs[0].VpcId' --output text) && echo $VPC_ID
   ```

4. **Find two of its subnets.** A load balancer needs two. Expect two identifiers that start `subnet-`.

   ```bash
   SUBNETS=$(aws ec2 describe-subnets --filters Name=vpc-id,Values=$VPC_ID Name=default-for-az,Values=true --query "join(',', sort_by(Subnets, &AvailabilityZone)[:2].SubnetId)" --output text) && echo $SUBNETS
   ```

Once the one-time setup below is done, a new session also needs the names of what it created. Run this fifth command then:

```bash
ALB_SG=$(aws ec2 describe-security-groups --filters Name=vpc-id,Values=$VPC_ID Name=group-name,Values=multi-cloud-alb --query 'SecurityGroups[0].GroupId' --output text) && TASK_SG=$(aws ec2 describe-security-groups --filters Name=vpc-id,Values=$VPC_ID Name=group-name,Values=multi-cloud-task --query 'SecurityGroups[0].GroupId' --output text) && ALB_ARN=$(aws elbv2 describe-load-balancers --names multi-cloud --query 'LoadBalancers[0].LoadBalancerArn' --output text) && TG_ARN=$(aws elbv2 describe-target-groups --names multi-cloud --query 'TargetGroups[0].TargetGroupArn' --output text) && echo "security groups $ALB_SG $TASK_SG"
```

## One-time setup

1. **Create the image repository in ECR**, AWS's container registry. Expect `multi-cloud-dotnet-container`.

   ```bash
   aws ecr create-repository --repository-name multi-cloud-dotnet-container --query 'repository.repositoryName' --output text
   ```

2. **Let ECS manage its own resources.** ECS needs a role of its own in the account. If this answers that the role name has been taken, the role already exists, which is fine.

   ```bash
   aws iam create-service-linked-role --aws-service-name ecs.amazonaws.com --query 'Role.RoleName' --output text
   ```

3. **Create the log group.** This command prints nothing when it works.

   ```bash
   aws logs create-log-group --log-group-name /ecs/multi-cloud
   ```

4. **Keep its logs for a week.** This command prints nothing when it works.

   ```bash
   aws logs put-retention-policy --log-group-name /ecs/multi-cloud --retention-in-days 7
   ```

5. **Create the role ECS acts as to start the task.** It pulls the image from ECR and writes the logs, and nothing else. Expect `multi-cloud-task-execution`.

   ```bash
   aws iam create-role --role-name multi-cloud-task-execution --assume-role-policy-document '{"Version":"2012-10-17","Statement":[{"Effect":"Allow","Principal":{"Service":"ecs-tasks.amazonaws.com"},"Action":"sts:AssumeRole"}]}' --query 'Role.RoleName' --output text
   ```

6. **Give that role AWS's own policy for the job.** This command prints nothing when it works.

   ```bash
   aws iam attach-role-policy --role-name multi-cloud-task-execution --policy-arn arn:aws:iam::aws:policy/service-role/AmazonECSTaskExecutionRolePolicy
   ```

7. **Create the load balancer's security group.** A security group is a firewall rule set. Expect an identifier that starts `sg-`.

   ```bash
   ALB_SG=$(aws ec2 create-security-group --group-name multi-cloud-alb --description "multi-cloud load balancer, HTTP from anywhere" --vpc-id $VPC_ID --query GroupId --output text) && echo $ALB_SG
   ```

8. **Let HTTP in to the load balancer from anywhere.** Expect `True`.

   ```bash
   aws ec2 authorize-security-group-ingress --group-id $ALB_SG --protocol tcp --port 80 --cidr 0.0.0.0/0 --query Return --output text
   ```

9. **Create the task's security group.** Expect an identifier that starts `sg-`.

   ```bash
   TASK_SG=$(aws ec2 create-security-group --group-name multi-cloud-task --description "multi-cloud task, port 8080 from the load balancer only" --vpc-id $VPC_ID --query GroupId --output text) && echo $TASK_SG
   ```

10. **Let port 8080 in to the task from the load balancer only**, so the task's own public address answers nobody else. Expect `True`.

    ```bash
    aws ec2 authorize-security-group-ingress --group-id $TASK_SG --protocol tcp --port 8080 --source-group $ALB_SG --query Return --output text
    ```

11. **Create the load balancer**, in the two subnets. Expect `provisioning`.

    ```bash
    ALB_ARN=$(aws elbv2 create-load-balancer --name multi-cloud --type application --scheme internet-facing --subnets ${SUBNETS//,/ } --security-groups $ALB_SG --query 'LoadBalancers[0].LoadBalancerArn' --output text) && aws elbv2 describe-load-balancers --load-balancer-arns $ALB_ARN --query 'LoadBalancers[0].State.Code' --output text
    ```

12. **Create its target group**, the list of tasks it sends requests to. It checks the task's port 8080 on `/healthz/ready` every 10 seconds and calls it healthy after two passes. Expect `multi-cloud`.

    ```bash
    TG_ARN=$(aws elbv2 create-target-group --name multi-cloud --protocol HTTP --port 8080 --vpc-id $VPC_ID --target-type ip --health-check-path /healthz/ready --health-check-interval-seconds 10 --healthy-threshold-count 2 --query 'TargetGroups[0].TargetGroupArn' --output text) && aws elbv2 describe-target-groups --target-group-arns $TG_ARN --query 'TargetGroups[0].TargetGroupName' --output text
    ```

13. **Shorten the wait before a task is stopped** from AWS's 300 seconds to 30. Expect `30`.

    ```bash
    aws elbv2 modify-target-group-attributes --target-group-arn $TG_ARN --attributes Key=deregistration_delay.timeout_seconds,Value=30 --query "Attributes[?Key=='deregistration_delay.timeout_seconds'].Value" --output text
    ```

14. **Create the listener**, which forwards port 80 to the target group. Expect `80`.

    ```bash
    aws elbv2 create-listener --load-balancer-arn $ALB_ARN --protocol HTTP --port 80 --default-actions Type=forward,TargetGroupArn=$TG_ARN --query 'Listeners[0].Port' --output text
    ```

15. **Create the cluster.** On Fargate it is only a name to run tasks under; there are no servers in it. Expect `ACTIVE`.

    ```bash
    aws ecs create-cluster --cluster-name multi-cloud --query 'cluster.status' --output text
    ```

## Build

Nothing is built here. ECS runs a copy of the image **Publish image** pushed to `ghcr.io`, the same bytes. Name it by its tag. The tag below is an example, so use the newest tag you have:

1. **Name the tag.**

   ```bash
   TAG=2026.1128.9
   ```

2. **Make a settings folder for Docker's sign-in.** On Windows, Docker's usual password store answers `The stub received bad data` when given ECR's password. This folder, `docker-config.tmp` in this directory, holds the sign-in instead; git ignores it. The file put in it has one placeholder entry, which is what makes Docker keep the password in the file. Expect `folder made`.

   ```bash
   mkdir -p docker-config.tmp && echo '{"auths":{"placeholder":{}}}' > docker-config.tmp/config.json && export DOCKER_CONFIG=docker-config.tmp && echo "folder made"
   ```

3. **Sign Docker in to ECR.** The sign-in lasts 12 hours. Docker warns that the password is stored unencrypted, which is expected; a later step deletes the folder. Expect `Login Succeeded`.

   ```bash
   aws ecr get-login-password | docker login --username AWS --password-stdin $REGISTRY
   ```

4. **Copy the image**, registry to registry. The image is copied as it is, without being run, so its digest does not change.

   ```bash
   docker buildx imagetools create --prefer-index=false --tag $REGISTRY/multi-cloud-dotnet-container:$TAG ghcr.io/mattonweb/multi-cloud-dotnet-container:$TAG
   ```

5. **Name the image by its digest.** A digest is the image's fingerprint. It should be the digest the publish run reported for that tag.

   ```bash
   DIGEST=$(aws ecr describe-images --repository-name multi-cloud-dotnet-container --image-ids imageTag=$TAG --query 'imageDetails[0].imageDigest' --output text) && export IMAGE=$REGISTRY/multi-cloud-dotnet-container@$DIGEST && echo $DIGEST
   ```

6. **Remove Docker's sign-in**, which nothing after this needs. Expect `removed`.

   ```bash
   rm -rf docker-config.tmp && unset DOCKER_CONFIG && echo removed
   ```

## Run

1. **Register the task definition.** `envsubst` fills in `${IMAGE}` and `${EXECUTION_ROLE_ARN}`; both hold your account's ID, so neither is written into the file in this repository. The filled-in copy is deleted afterward. Expect `multi-cloud` and the revision, `1` the first time.

   ```bash
   export EXECUTION_ROLE_ARN=arn:aws:iam::$ACCOUNT_ID:role/multi-cloud-task-execution && envsubst '$IMAGE $EXECUTION_ROLE_ARN' < deployment/amazon-elastic-container-service/task-definition.yaml > task-definition.tmp && aws ecs register-task-definition --cli-input-yaml file://task-definition.tmp --query 'taskDefinition.[family, revision]' --output text; rm -f task-definition.tmp
   ```

2. **Create the service**: one task, in the two subnets with a public address, behind the load balancer. A new task starts before an old one stops, and a deployment whose task never becomes healthy is rolled back. Expect `multi-cloud ACTIVE`.

   ```bash
   aws ecs create-service --cluster multi-cloud --service-name multi-cloud --task-definition multi-cloud --desired-count 1 --launch-type FARGATE --network-configuration "awsvpcConfiguration={subnets=[$SUBNETS],securityGroups=[$TASK_SG],assignPublicIp=ENABLED}" --load-balancers targetGroupArn=$TG_ARN,containerName=web,containerPort=8080 --health-check-grace-period-seconds 30 --deployment-configuration "maximumPercent=200,minimumHealthyPercent=100,deploymentCircuitBreaker={enable=true,rollback=true}" --query 'service.[serviceName, status]' --output text
   ```

3. **Wait for the task.** This waits until the deployment is steady, up to 10 minutes. Expect `PRIMARY COMPLETED 1`.

   ```bash
   aws ecs wait services-stable --cluster multi-cloud --services multi-cloud && aws ecs describe-services --cluster multi-cloud --services multi-cloud --query 'services[0].deployments[0].[status, rolloutState, runningCount]' --output text
   ```

   If the wait gives up, the service's recent events say why:

   ```bash
   aws ecs describe-services --cluster multi-cloud --services multi-cloud --query 'services[0].events[:5].message' --output text
   ```

4. **Wait for the load balancer.** Its address is a name under `elb.amazonaws.com`, which can take a few minutes to work the first time. This repeats until the address answers `up`:

   ```bash
   URL=http://$(aws elbv2 describe-load-balancers --names multi-cloud --query 'LoadBalancers[0].DNSName' --output text) && until [ "$(curl -s $URL/healthz/ping)" = "up" ]; do echo "waiting for the load balancer..."; sleep 10; done; echo "ready at $URL"
   ```

The service answers on plain HTTP at that address. To deploy another image later, run the Build steps with its tag and repeat Run step 1, which adds a revision. Then point the service at the newest revision; ECS starts the new task, and the old one writes its `Stopping` heartbeat:

```bash
aws ecs update-service --cluster multi-cloud --service multi-cloud --task-definition multi-cloud --query 'service.taskDefinition' --output text && aws ecs wait services-stable --cluster multi-cloud --services multi-cloud
```

To read the app's logs, run `aws logs tail /ecs/multi-cloud --since 15m --format short`.

---

## Deploy with GitHub Actions

Two GitHub Actions workflows automate the build and deployment process. Both are started manually from the repository's **Actions** tab ([workflows README](../../.github/workflows/README.md)).

1. **Publish image** — Builds and tests the solution, builds the container image once, and publishes it to GitHub Container Registry (`ghcr.io`) with a versioned tag, such as `2026.1128.9`.
2. **Deploy to AWS ECS** — Copies the published image into ECR, keeping its digest. It then registers the file in `deployment/amazon-elastic-container-service/` with that digest as a new revision, points the service at it, waits until the new task has replaced the old one, and checks through the load balancer that the new task answers.

Everything the one-time setup creates, and the service from the Run steps, must already exist.

> **Read the workflow files for the details.** Each one is a short YAML file with comments that explain every step:
>
> - [publish-image.yml](https://github.com/mattonweb/Multi-Cloud-DotNet-Container/blob/main/.github/workflows/publish-image.yml)
> - [deploy-amazon-elastic-container-service.yml](https://github.com/mattonweb/Multi-Cloud-DotNet-Container/blob/main/.github/workflows/deploy-amazon-elastic-container-service.yml)
>
> All of the workflows are in [.github/workflows](https://github.com/mattonweb/Multi-Cloud-DotNet-Container/tree/main/.github/workflows).
>
> The deploy workflow signs in to AWS with GitHub's own short-lived token, so no AWS key is stored. It needs an OpenID Connect provider for GitHub in IAM, an IAM role named `github-deployer` that trusts it for this repository's `main` branch, and one repository secret. The top of the workflow file lists what must exist. This guide does not cover that setup.

---

## What is different here

- **The platform** is the AWS ECS row of the platform table in [the application's README](../../application/README.md#platform-detection): ECS sets `ECS_CONTAINER_METADATA_URI_V4` and `AWS_REGION`, so the application reports "AWS ECS", `aws`, `aws_ecs` and the region, with no service, revision or instance.
- **The commands run on your own computer, not in the cloud's terminal.** AWS CloudShell stays closed until AWS has verified a new account, and that can take much longer than AWS says. The AWS CLI signs in from your computer with `aws login` and stores no long-lived key.
- **The image is copied with Docker's `buildx`**, from your computer. Nothing is pulled to your computer or run on it; the copy goes registry to registry.
- **HTTPS is not set up.** The load balancer answers plain HTTP on its public name and forwards it to the task; HTTPS would need a domain and a certificate.
- **One forwarded entry.** The load balancer appends the caller's address to `X-Forwarded-For`, one entry, as Cloud Run's front end does, so nothing sets `ForwardedHeaders__ForwardLimit`; the default of 1 applies.
- **The port** is the image's own 8080; nothing sets `PORT`.
- **The load balancer's health check is the only probe.** The image has no `curl` for a container health check, so the load balancer checks `/healthz/ready`, and ECS replaces a task it finds unhealthy.
- **A stopped task is drained, then gets 30 seconds.** The load balancer stops sending it requests for 30 seconds, then ECS sends the stop signal and waits 30 seconds, longer than the application's 8-second shutdown, so it writes its `Stopping` heartbeat.
- **Logs are JSON in CloudWatch.** Each line arrives as the application wrote it; CloudWatch searches its fields, such as `severity`, but has no severity of its own.
- **The task runs as the image's non-root user**, with every Linux capability dropped.
