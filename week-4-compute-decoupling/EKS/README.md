# Amazon EKS (Elastic Kubernetes Service)

**Amazon EKS** is a managed **Kubernetes** service. AWS runs and scales the Kubernetes **control plane** (API server, etcd) across multiple AZs, and you run your workloads on **worker nodes** or **Fargate**. It is **upstream, certified Kubernetes conformant**, so existing K8s tools, manifests and plugins work.

> Exam shortcut: "**Kubernetes**" / "**K8s**" / "**portable, open-source container orchestration**" / "**multi-cloud or on-prem + AWS**" -> **EKS**. AWS-native and simpler -> [ECS](../ECS/README.md). Images live in [ECR](../ECR/README.md).

## Kubernetes basics

| Concept | Meaning |
|---|---|
| **Cluster** | Control plane + worker nodes |
| **Node** | A worker machine (EC2 instance or Fargate) that runs pods |
| **Pod** | Smallest unit, one or more containers sharing network and storage |
| **Deployment** | Declares desired **replicas** of a pod and handles rolling updates |
| **Service** | Stable network endpoint (ClusterIP, NodePort, **LoadBalancer**) for a set of pods |
| **Ingress** | HTTP/HTTPS routing into the cluster |
| **Namespace** | Logical isolation inside a cluster |
| **ConfigMap / Secret** | Configuration and sensitive data |
| **PV / PVC** | Persistent volumes and claims for storage |
| **kubectl** | CLI to talk to the cluster, **eksctl** is the CLI to create EKS clusters |

## Amazon EKS

### What AWS manages vs you

- **AWS**: Control plane, **multi-AZ** HA (at least 2 API server instances and 3 etcd across AZs), patching, **automatic scaling** of the control plane, control plane upgrades (you trigger them).
- **You**: Worker nodes (except Fargate), add-ons, workloads, upgrades of nodes, networking and security config.
- **Pricing**: Per **cluster per hour** for the control plane (extra for versions in **extended support**), plus the compute you use.

### Compute options

| | **Managed node groups** | **Self-managed nodes** | **Fargate** | **EKS Auto Mode** |
|---|---|---|---|---|
| Nodes | **EC2** in an ASG, AWS handles provisioning and updates | **EC2** you create and manage fully | **Serverless**, one micro-VM per pod | AWS manages nodes, scaling, storage, load balancing |
| Control | Medium | Full (custom AMI, GPUs) | Low | Low |
| Best for | Most workloads | Special needs | No server management | Least operations |
| Notes | On-Demand or **Spot** | Any AMI | No DaemonSets, no GPUs, **private subnets only** | Uses managed Karpenter |

- **EKS Anywhere / EKS Hybrid Nodes**: Run Kubernetes **on-premises** with EKS tooling (hybrid).
- **Karpenter** or **Cluster Autoscaler** add/remove nodes. **HPA** scales pods, **VPA** adjusts pod resources.

### Networking

- **Amazon VPC CNI** plugin: Each **pod gets a VPC IP address** (from the node's ENIs), so pods are directly reachable inside the VPC and can use **security groups for pods**.
- Plan **subnet IP space** carefully, many pods use many IPs (can use **prefix delegation** or **custom networking**).
- **Cluster endpoint access**: **Public**, **public + private** or **private only** for the API server.
- **Load balancing** with the **AWS Load Balancer Controller**: **Ingress -> ALB**, **Service type LoadBalancer -> NLB**.
- **CoreDNS** for in-cluster DNS, **kube-proxy** for service routing (both managed as **add-ons**).

### Security and IAM

- **Authentication**: IAM identity -> cluster via **EKS access entries** (newer) or the **aws-auth ConfigMap** (older). **Authorization** inside the cluster with **Kubernetes RBAC**.
- **IAM Roles for Service Accounts (IRSA)**: Pod gets **fine-grained AWS permissions** through its K8s service account and the cluster **OIDC provider**. **EKS Pod Identity** is the simpler newer alternative.
- **Node IAM role**: Nodes need permissions to pull from **ECR**, join the cluster, run the CNI.
- **Secrets encryption** with **KMS** (envelope encryption), **security groups** for control plane and nodes, **network policies**.
- **Control plane logging** to **CloudWatch Logs** (API, audit, authenticator, controller manager, scheduler), off by default.

### Storage

| Option | Use |
|---|---|
| **EBS CSI driver** | **Block** storage, single-AZ, one node at a time |
| **EFS CSI driver** | **Shared** file system, multi-AZ, works with **Fargate** |
| **FSx CSI drivers** | Lustre / Windows / NetApp ONTAP, high performance |
| **S3 CSI** | Mount S3 buckets as a file system |

- CSI drivers are installed as **EKS add-ons** and use **IRSA / Pod Identity** for permissions.

### Add-ons and tools

- **Managed add-ons**: VPC CNI, CoreDNS, kube-proxy, EBS CSI driver, Pod Identity Agent, etc.
- **Helm** for packaging, **ArgoCD / Flux** for GitOps.
- **EKS Console** shows workloads and resources. **Container Insights**, **Prometheus (Amazon Managed Service for Prometheus)** and **Grafana** for monitoring.
- **GuardDuty EKS protection** for threat detection.

### Upgrades

- Kubernetes releases roughly every few months, each version has **standard support** for about **14 months**, then paid **extended support**.
- Upgrade order: **control plane first**, then **add-ons**, then **node groups** (rolling). You can only upgrade **one minor version at a time**.

## EKS Connector

- Lets you **register and view any conformant Kubernetes cluster** (on-premises, **EKS Anywhere**, or other clouds like GKE/AKS) in the **EKS console**, for a **single pane of glass**.
- Works by deploying the **EKS Connector agent** (a StatefulSet in the cluster) that opens an outbound connection to AWS through **SSM** (uses **Systems Manager agent**). No inbound access needed.
- **Read-only view**: See nodes, workloads and cluster info. You **cannot manage or change** the cluster from AWS through the connector.
- Setup: **Register** the cluster (`aws eks register-cluster` or console) -> apply the generated **manifest** with `kubectl` -> the cluster becomes **ACTIVE**.
- Needs an **IAM role for the connector agent** (SSM permissions, so it can reach AWS) and **Kubernetes RBAC** (a ClusterRole) so the console IAM principal can see the cluster's resources.
- Exam keyword: "**view / manage non-EKS Kubernetes clusters from the EKS console**" -> **EKS Connector**.

## EKS Distro (EKS-D)

- **Open-source Kubernetes distribution**, the **same builds, dependencies and security patches** AWS uses for EKS, free to download and run **anywhere** (on-premises, other clouds, bare metal).
- Gives you **consistent, up-to-date, reliable Kubernetes** with the same versions as EKS, backed by AWS's **extended security patching** of older versions.
- **You manage everything**: installation, control plane, nodes, upgrades. There is **no AWS-managed control plane** and no AWS console integration.
- **Not a service**, just the **distribution** (container images, binaries, etcd, CoreDNS, etc.), available from **ECR Public** and **GitHub**.
- **EKS Anywhere** is built on EKS Distro, adding **cluster lifecycle tooling** (create, upgrade, scale on VMware, bare metal, etc.), with optional **paid support subscription**.

| | **EKS (cloud)** | **EKS Anywhere** | **EKS Distro** |
|---|---|---|---|
| Where it runs | **AWS** | **Your data center** | **Anywhere** |
| Control plane | **AWS-managed** | You manage (tooling provided) | You manage entirely |
| What you get | Managed service | Tooling + EKS Distro | **Just the Kubernetes distribution** |
| Support | AWS | Optional paid subscription | Community / self |

- Exam keyword: "**same Kubernetes as EKS, run on your own infrastructure, open source, self-managed**" -> **EKS Distro**. With **cluster management tooling on-prem** -> **EKS Anywhere**.

## eksctl and kubectl (the CLIs)

| Tool | Purpose |
|---|---|
| **eksctl** | Official **CLI to create and manage EKS clusters** (node groups, Fargate profiles, add-ons, IAM service accounts). Uses **CloudFormation** under the hood |
| **kubectl** | Standard **Kubernetes CLI** to manage resources **inside** a cluster (pods, deployments, services) |
| **aws eks** | AWS CLI commands for the EKS API (`update-kubeconfig`, `describe-cluster`, `register-cluster`) |

```bash
# Create a cluster with a managed node group
eksctl create cluster --name demo --region us-east-1 \
  --nodegroup-name workers --node-type t3.medium --nodes 3 --nodes-min 2 --nodes-max 5

# Create a Fargate-only cluster
eksctl create cluster --name demo-fg --fargate

# Point kubectl at the cluster (writes ~/.kube/config)
aws eks update-kubeconfig --name demo --region us-east-1

# Use kubectl
kubectl get nodes
kubectl apply -f deployment.yaml
kubectl get pods -n default
kubectl logs <pod>
kubectl scale deployment web --replicas=5

# Delete everything eksctl created
eksctl delete cluster --name demo
```

- `eksctl` can also take a **YAML config file** (`eksctl create cluster -f cluster.yaml`) for repeatable setups, and run **upgrades** (`eksctl upgrade cluster`).
- **kubectl** authenticates with **IAM** via `aws eks get-token` (set up by `update-kubeconfig`), then **RBAC** / access entries decide permissions.
- Exam keywords: "**create an EKS cluster from the CLI**" -> **eksctl**. "**manage pods / deployments**" -> **kubectl**.

## Tracing on EKS (traces and spans)

**Distributed tracing** follows a single request as it travels through many microservices (pods), to find **latency** and **errors**.

| Term | Meaning |
|---|---|
| **Trace** | The **end-to-end journey of one request** across all services, identified by a **trace ID** |
| **Span** | **One unit of work** inside a trace (an HTTP call, a DB query, a function). Has a name, **start time and duration**, status, and **attributes** |
| **Parent / child spans** | Spans are nested, a child span is a call made by its parent, forming a **tree / timeline** of the request |
| **Trace context** | The trace ID and span ID **propagated in headers** between services so spans join into one trace |
| **Segment** (X-Ray term) | A service's portion of a trace, made of **subsegments** (X-Ray's name for spans) |
| **Service map** | Graph of services and their latency/error rates built from traces |

```text
Trace  abc123
 +- Span: GET /checkout (frontend pod)        320 ms
     +- Span: POST /pay (payment pod)         210 ms
         +- Span: SELECT orders (DynamoDB)     35 ms
```

### How to trace workloads on EKS

- **Instrument** the app with **OpenTelemetry** SDKs (or X-Ray SDK) so it creates spans and propagates context.
- Run a **collector** in the cluster to receive and export telemetry:
  - **AWS Distro for OpenTelemetry (ADOT)**: AWS-supported OpenTelemetry distribution, available as an **EKS managed add-on**. Sends traces to **AWS X-Ray**, metrics to **CloudWatch / Prometheus**.
  - **X-Ray daemon** (older) running as a **DaemonSet** or sidecar, listens on **UDP 2000**.
- **Permissions**: Give the collector/daemon pod access to X-Ray through **IRSA / Pod Identity** (`AWSXRayDaemonWriteAccess`), not the node role.
- **CloudWatch Application Signals** / **Container Insights** auto-instrument some apps and show **service maps and SLOs**.
- View traces in the **X-Ray console** or **CloudWatch** (service map, trace timeline, filter by **annotations**).

- **Annotations** (indexed, searchable) vs **metadata** (not indexed) add context to X-Ray traces. **Sampling rules** control how many requests are traced to limit cost.
- Exam keyword: "**trace requests across microservices on EKS / find which service is slow**" -> **X-Ray** with **ADOT / OpenTelemetry**.

## Prometheus and Grafana on EKS

| Tool | Role |
|---|---|
| **Prometheus** | Open-source **metrics** system. **Scrapes** (pulls) metrics from pods/nodes over HTTP, stores them as **time series**, queried with **PromQL**. The de facto standard for Kubernetes metrics |
| **Grafana** | Open-source **dashboards and alerting**, reads data from Prometheus (and CloudWatch, X-Ray, etc.) |

- Typical K8s metric sources: **kube-state-metrics** (object state), **node exporter** (host metrics), **cAdvisor / kubelet** (container usage), and your app's `/metrics` endpoint.
- Self-hosting Prometheus means managing **storage, scaling and HA** yourself, so AWS offers managed versions.

### AWS managed services

| Service | What it is |
|---|---|
| **Amazon Managed Service for Prometheus (AMP)** | **Serverless, Prometheus-compatible** metrics store. Scales automatically, **multi-AZ**, **PromQL** compatible, long retention (default **150 days**). Data is ingested by **remote write** |
| **Amazon Managed Grafana (AMG)** | **Managed Grafana** workspaces, integrated with **IAM Identity Center** / SAML for login, with built-in **data sources** (AMP, CloudWatch, X-Ray, OpenSearch...) |

- **Collecting from EKS**: Run a scraper that **remote-writes** to AMP:
  - **AWS-managed collector** (agentless scraper, no Prometheus server to run in the cluster).
  - **Prometheus server** or **ADOT collector** in the cluster (**remote write** with **SigV4** auth).
- **Permissions**: Collector pod needs `aps:RemoteWrite` through **IRSA / Pod Identity**.
- **Alerting**: **AMP alert manager** (rules and notifications to **SNS**) or Grafana alerts.
- **Pricing**: AMP per **metric samples ingested, stored and queried**. AMG per **active user** (Editor/Viewer).
- **vs CloudWatch Container Insights**: Container Insights is **AWS-native and simpler**, Prometheus/Grafana is **open-source standard**, better for **custom app metrics**, **PromQL** and **multi-cluster / hybrid** (EKS Anywhere, other clouds).
- Exam keyword: "**Prometheus-compatible metrics, managed, for Kubernetes**" -> **AMP**. "**Managed Grafana dashboards**" -> **AMG**.

## EKS vs ECS

| | **EKS** | **ECS** |
|---|---|---|
| Orchestrator | **Kubernetes** (open-source, portable) | **AWS-proprietary** |
| Complexity | Higher, larger ecosystem | Simpler, AWS-native integration |
| Portability | **Multi-cloud / on-prem** | AWS only (plus ECS Anywhere) |
| Unit | **Pod** | **Task** |
| Control plane cost | Per-hour fee | Free |
| Pod/task IAM | **IRSA / Pod Identity** | **Task role** |
| Serverless | **Fargate** / Auto Mode | **Fargate** |
| Load balancer | **AWS LB Controller** (Ingress/Service) | Service integration with ALB/NLB |

## Exam tips

- Keywords **Kubernetes**, **K8s**, **kubectl**, **Helm**, **portable / avoid vendor lock-in**, **existing Kubernetes workloads** -> **EKS**.
- **Serverless pods, no nodes to manage** -> **EKS on Fargate**. **Spot / cost savings** -> managed node groups with **Spot**.
- **Pod needs AWS permissions** -> **IRSA / EKS Pod Identity**, not the node role.
- **Pods get VPC IPs** through the **VPC CNI** -> watch for **IP exhaustion**.
- **ALB for Ingress / NLB for Service** -> **AWS Load Balancer Controller**.
- **Shared persistent storage** -> **EFS CSI**. **Block storage** -> **EBS CSI**.
- **Control plane is managed and multi-AZ**, **worker nodes are your responsibility** (except Fargate / Auto Mode).
- **On-prem Kubernetes** -> **EKS Anywhere / Hybrid Nodes**. **Container images** -> **ECR**.
- **Control plane logs** must be **enabled** and go to **CloudWatch Logs**.
