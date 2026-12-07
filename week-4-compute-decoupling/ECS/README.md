# Amazon ECS (Elastic Container Service)

**Amazon ECS** is a fully managed **container orchestration** service. It runs, scales and manages **Docker containers** on AWS, with no control plane to operate. It is **AWS-native** (not Kubernetes), for Kubernetes use **EKS**.

> Exam shortcut: "**run Docker containers on AWS**" / "**container orchestration**" / "**AWS-native, simple**" -> **ECS**. "**Serverless containers**, no servers to manage" -> **ECS on Fargate**. "**Kubernetes**" -> EKS. Images are stored in [ECR](../ECR/README.md).

## Core concepts

| Concept | Meaning |
|---|---|
| **Cluster** | Logical grouping of tasks/services and their capacity (EC2 instances or Fargate) |
| **Task definition** | **JSON blueprint**: image, CPU/memory, ports, env vars, volumes, IAM roles, logging. Versioned (revisions) |
| **Task** | A **running instance** of a task definition (one or more containers) |
| **Service** | Keeps a **desired number of tasks** running, replaces failed ones, integrates with a **load balancer** and auto scaling |
| **Container agent** | On EC2 instances, talks to ECS to start/stop tasks (preinstalled on the ECS-optimized AMI) |

- **Task** = one-off or batch job (`RunTask`). **Service** = long-running app (web/API) that must stay up.

## Task lifecycle

A task moves through these **states** (visible as `lastStatus`, ECS tries to reach the `desiredStatus`):

```text
PROVISIONING -> PENDING -> ACTIVATING -> RUNNING -> DEACTIVATING -> STOPPING -> DEPROVISIONING -> STOPPED
```

| State | What happens |
|---|---|
| **PROVISIONING** | ECS creates resources the task needs, such as the **ENI** (`awsvpc` mode) |
| **PENDING** | Waiting for the **container agent / Fargate** to act, ECS **places** the task on capacity |
| **ACTIVATING** | Task is up, ECS sets up extras: **service discovery**, **load balancer target registration** and health checks |
| **RUNNING** | Containers are running and the task is serving |
| **DEACTIVATING** | Task is being removed from the **load balancer** / service discovery (**connection draining**) |
| **STOPPING** | ECS sends **SIGTERM** to containers, after the **stopTimeout** (default **30 s**) it sends **SIGKILL** |
| **DEPROVISIONING** | Cleans up resources such as the **ENI** |
| **STOPPED** | Task finished, kept visible for a short time (about 1 hour) for inspection |

- **Task placement** (EC2 launch type): ECS picks an instance using **placement strategies** (`spread`, `binpack`, `random`) and **constraints**. Fargate places tasks for you.
- **Essential containers**: If an **essential** container stops or fails, the **whole task stops**. Non-essential containers can exit without stopping it.
- **Service vs standalone task**: A **service** launches a **replacement** for a stopped/unhealthy task. A standalone task (`RunTask`) is **not restarted**.
- **Why a task stopped**: Check the **stopped reason** and **exit code** (for example `OutOfMemoryError`, failed health check, image pull error, task failed ELB health check).
- Handle **SIGTERM** in your app for graceful shutdown (finish requests, flush logs).

## Launch types (compute)

| | **Fargate** | **EC2** | **External (ECS Anywhere)** |
|---|---|---|---|
| Servers | **Serverless**, no instances to manage | **You manage** the EC2 instances (patching, scaling) | Your **on-premises** servers/VMs |
| Pricing | Per **vCPU and memory** per second of task run | Pay for the EC2 instances | Per instance-hour for ECS Anywhere |
| Control | Less | Full (GPU, custom AMI, instance types, Spot, Reserved) | Hybrid |
| Best for | Simplicity, spiky workloads | Steady/large workloads, cost optimization, special hardware | Hybrid and edge |

- **Capacity providers** link a cluster to compute: **Fargate**, **Fargate Spot**, or an **Auto Scaling Group** of EC2 instances (cluster auto scaling).
- **Fargate Spot**: Up to ~70% cheaper, tasks can be interrupted (2 min warning), for fault-tolerant jobs.

## IAM roles

| Role | Used by | Purpose |
|---|---|---|
| **EC2 instance profile** | The **ECS agent** on EC2 | Register to the cluster, **pull from ECR**, send logs to CloudWatch, (EC2 launch type only) |
| **Task execution role** | ECS agent / Fargate | **Pull images from ECR**, write logs to **CloudWatch Logs**, read secrets from **Secrets Manager / SSM Parameter Store** to inject at startup |
| **Task role** | The **application containers** | Permissions your code needs (S3, DynamoDB, SQS, ...). **Least privilege per task** |

- **Exam favorite**: App needs access to S3 or DynamoDB -> **task role**. Cannot pull image or write logs -> **task execution role**.

## Networking

- **Task networking modes**:
  - **awsvpc** (default on Fargate, recommended on EC2): Each task gets its own **ENI**, **private IP** and **security group**.
  - **bridge**: Docker virtual network on the host, uses dynamic port mapping (EC2 only).
  - **host**: Uses the host's network directly (EC2 only).
- Tasks live in **VPC subnets**. Public IP needed (or **NAT / VPC endpoints**) to pull images from ECR, see [ECR VPC endpoints](../ECR/README.md#features).
- **Service Connect** and **Cloud Map** (service discovery) let services find each other by name. **App Mesh** is the older service-mesh option.

## Load balancing

| Load balancer | Use with ECS |
|---|---|
| **ALB** | **HTTP/HTTPS**, path/host routing, **dynamic port mapping** (bridge mode) so many tasks share an instance. **Most common** |
| **NLB** | **TCP/UDP**, very high throughput, static IP |
| **CLB** | Legacy, not recommended |

- The service registers/deregisters tasks in the **target group** automatically.

## Data and storage

- **Ephemeral storage**: Fargate tasks get 20 GiB by default (up to **200 GiB**).
- **EFS**: **Persistent, shared** file system across tasks, works with **both Fargate and EC2**, multi-AZ.
- **EBS volumes**: Can attach to a task (managed by ECS) for block storage.
- **Bind mounts**: Share data between containers in a task.
- **FSx for Windows** supported for Windows tasks on EC2.

## Auto scaling

- **Service Auto Scaling** (uses **Application Auto Scaling**) changes the **number of tasks**:
  - **Target tracking** (for example keep average **CPU 60%**, or **ALB RequestCountPerTarget**).
  - **Step scaling**, **scheduled scaling**.
- **EC2 launch type** needs scaling at **two levels**: tasks (service) **and** instances (ASG / **cluster auto scaling** with capacity providers). Fargate only scales tasks.
- See [Application Auto Scaling](../EC2/application-auto-scaling.md).

## Event-driven and scheduled tasks

- **EventBridge** rule can **run a task** on a schedule (cron) or in response to an event, for example **new object in S3 -> run ECS task** to process it.
- **EventBridge** also receives **ECS task state change** events (for example task stopped) to trigger alerts via **SNS/Lambda**.
- **SQS** queue + service scaled on queue depth is a classic worker pattern.

## Deployment

| Type | Behavior |
|---|---|
| **Rolling update** (default) | Replaces tasks gradually, controlled by **minimum healthy percent** and **maximum percent** |
| **Blue/Green** (via **CodeDeploy**) | Shifts traffic between two target groups, **canary** or **linear**, easy **rollback** |
| **Deployment circuit breaker** | Auto-rolls back a failed deployment |

## Logging and monitoring

- **awslogs** driver sends container stdout/stderr to **CloudWatch Logs**. **FireLens** (Fluent Bit/Fluentd) routes logs to other targets (S3, Firehose, OpenSearch).
- **CloudWatch Container Insights** for cluster/service/task CPU, memory, network metrics.
- **ECS Exec** gives a shell into a running container (uses **SSM**).

### Log configuration

Logging is set **per container** in the **task definition** (`logConfiguration`). Only what the app writes to **stdout/stderr** is captured.

| Log driver | Launch type | Destination |
|---|---|---|
| **awslogs** | Fargate and EC2 | **CloudWatch Logs** (most common) |
| **awsfirelens** | Fargate and EC2 | Any target via **Fluent Bit / Fluentd** (S3, Firehose, OpenSearch, Datadog, Splunk...) |
| **splunk**, **fluentd**, **gelf**, **json-file**, **syslog**, **journald** | **EC2 only** | Other Docker log drivers |

```json
"logConfiguration": {
  "logDriver": "awslogs",
  "options": {
    "awslogs-group": "/ecs/my-app",
    "awslogs-region": "us-east-1",
    "awslogs-stream-prefix": "web",
    "awslogs-create-group": "true"
  }
}
```

- **Log group** must exist (or set `awslogs-create-group`, needs `logs:CreateLogGroup`). Streams are named `prefix/container-name/task-id`.
- The **task execution role** needs `logs:CreateLogStream` and `logs:PutLogEvents`, otherwise the task fails to start or logs are missing. On the EC2 launch type the **instance role** needs the same for the agent's own logs.
- Set a **retention period** on the log group (default is **never expire**) to control cost.
- **Private subnets** without internet need a **CloudWatch Logs VPC endpoint** (`logs`).
- `non-blocking` mode avoids the app blocking when the log service is slow (may drop logs), the default `blocking` mode can slow the app.
- To export logs: **subscription filters** (Lambda, Firehose, Kinesis), **export to S3**, or query with **Logs Insights**.
- Logs of the **ECS agent / Docker daemon** on EC2 are on the instance (`/var/log/ecs/`), send them with the **CloudWatch agent**.

## Secrets and config

- Inject **environment variables** from **SSM Parameter Store** or **Secrets Manager** (needs **task execution role** permissions), never bake secrets into the image.
- Bulk env vars from files in **S3**.

## ECS vs EKS vs Fargate vs Lambda

| | **ECS** | **EKS** | **Lambda** |
|---|---|---|---|
| Orchestrator | **AWS proprietary** | **Kubernetes** (portable, open-source) | Not containers orchestration, functions |
| Complexity | Simpler | More complex, more flexible | Simplest |
| Runtime limit | None | None | **15 min** max |
| Best for | AWS-only container apps | Existing K8s, multi-cloud/hybrid | Short event-driven code |

- **Fargate** is a **compute engine** (serverless) that works with **both ECS and EKS**, it is not an orchestrator itself.
- Also related: **App Runner** (simplest, from source/image to web service) and **Copilot** (CLI to deploy ECS apps).

## Pricing

- **ECS itself is free**, you pay for the underlying compute and resources:
  - **EC2 launch type**: EC2 instances, EBS, etc.
  - **Fargate**: vCPU + memory (+ extra ephemeral storage) per second, **1 minute minimum**.
- Plus load balancers, data transfer, CloudWatch logs, EFS.
- Save with **Savings Plans** (covers Fargate and EC2), **Spot** (EC2 and Fargate Spot).

## Exam tips

- Keywords **Docker**, **containers**, **orchestration**, **AWS-native** -> **ECS**. **Kubernetes** -> **EKS**.
- **No servers to manage** -> **Fargate**. **Need GPU / custom AMI / full control / cheapest at scale** -> **EC2 launch type**.
- **Task role** for app permissions, **task execution role** for pulling images / logs / secrets, **instance profile** for the EC2 agent.
- **awsvpc** mode gives each task its own **ENI and security group**.
- **ALB with dynamic port mapping** lets multiple tasks of the same service run on one EC2 instance.
- **Persistent shared storage** -> **EFS** (works on Fargate).
- **Scale on queue depth / CPU** -> **Service Auto Scaling**. EC2 launch type also needs **capacity provider / ASG** scaling.
- **S3 upload triggers container job** -> **EventBridge -> ECS task**. **Scheduled container job** -> **EventBridge schedule**.
- **Blue/Green** deployments -> **CodeDeploy**. Images -> **ECR**.
- **Hybrid / on-prem containers** -> **ECS Anywhere**.
