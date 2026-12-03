# Amazon ECR (Elastic Container Registry)

**Amazon ECR** is a **fully managed container image registry**. You store, manage, share and deploy **Docker / OCI container images** and artifacts (for example **Helm charts**), with no registry infrastructure to run.

> Exam shortcut: "**store Docker images**" / "**container registry**" / "**image scanning**" / "**pull images from ECS, EKS, Fargate**" -> **ECR**. Images are stored durably in **S3** behind the scenes (managed by AWS, not visible in your account).

## Container basics

- A **container image** is a packaged, immutable template (app + dependencies) built from a **Dockerfile**. A **container** is a running instance of an image.
- A **registry** holds many **repositories**, a repository holds many **image versions** identified by **tags** (`app:1.0`, `app:latest`) and a **digest** (`sha256:...`, immutable).
- Orchestrators (**ECS**, **EKS**, **Fargate**) pull images from a registry to start containers.

## Amazon ECR

### Public vs Private

| | **Private registry** | **Public registry (ECR Public)** |
|---|---|---|
| Access | Only authorized **IAM** principals / accounts | **Anyone** can pull, no AWS account needed |
| Use | Your company's application images | Open-source images, public distribution |
| Gallery | - | **Amazon ECR Public Gallery** (`public.ecr.aws`) |
| Pull cost | Standard pricing | Free pulls (anonymous has lower limits) |

- Registry URL (private): `<account-id>.dkr.ecr.<region>.amazonaws.com/<repo>:<tag>`
- A private registry is **per account and per Region**.

### Push and pull workflow

```bash
# 1. Authenticate Docker to the registry (token valid 12 hours)
aws ecr get-login-password --region us-east-1 \
  | docker login --username AWS --password-stdin 123456789012.dkr.ecr.us-east-1.amazonaws.com

# 2. Create a repository
aws ecr create-repository --repository-name my-app

# 3. Tag and push
docker tag my-app:1.0 123456789012.dkr.ecr.us-east-1.amazonaws.com/my-app:1.0
docker push 123456789012.dkr.ecr.us-east-1.amazonaws.com/my-app:1.0

# 4. Pull
docker pull 123456789012.dkr.ecr.us-east-1.amazonaws.com/my-app:1.0
```

- Auth token comes from **`ecr:GetAuthorizationToken`** and is valid **12 hours**.

### Features

| Feature | Detail |
|---|---|
| **Access control** | **IAM identity policies** plus **repository policies** (resource-based), enables **cross-account** access |
| **Image scanning** | **Basic** (Clair-based, on push or manual) and **Enhanced** (**Amazon Inspector**, continuous, OS and programming-language packages) |
| **Lifecycle policies** | Rules to **expire old/untagged images** automatically and cut storage cost |
| **Encryption** | **At rest** with **KMS** (AWS owned/managed by default, or customer managed key), **TLS** in transit |
| **Tag immutability** | Optionally **prevent overwriting** an existing tag |
| **Replication** | **Cross-Region** and **cross-account** replication of repositories, automatic on push |
| **Pull through cache** | Cache images from **upstream registries** (ECR Public, Docker Hub, Quay, etc.) into your private registry |
| **Image signing** | Sign and verify images with **AWS Signer** / Notation |
| **Network** | Public endpoint or **VPC interface endpoints** (PrivateLink) for `ecr.api`, `ecr.dkr`, plus an **S3 gateway endpoint** for image layers |
| **Monitoring** | **CloudWatch** metrics, **CloudTrail** API logging, **EventBridge** events (push, scan complete) |
| **Registry formats** | Docker Image Manifest V2, **OCI**, Helm charts and other OCI artifacts |

### Integrations

- **Amazon ECS**: Task definitions reference the ECR image URI. The **task execution role** needs ECR pull permissions (`AmazonECSTaskExecutionRolePolicy`).
- **Amazon EKS**: Nodes pull images using the **node IAM role** (or **IRSA / Pod Identity** for pods).
- **AWS Fargate**: Same as ECS/EKS, pulls with the task execution role.
- **Lambda**: Supports **container image** functions (up to **10 GB**) stored in ECR.
- **App Runner, CodeBuild, CodePipeline**: Build, push and deploy from ECR, typical **CI/CD** flow: `CodeBuild -> push to ECR -> deploy to ECS/EKS`.
- **Private subnets without internet**: Use the **VPC endpoints** above (and S3 gateway endpoint) so tasks can pull images.

### Lifecycle policy example

```json
{
  "rules": [{
    "rulePriority": 1,
    "description": "Expire untagged images after 14 days",
    "selection": {
      "tagStatus": "untagged",
      "countType": "sinceImagePushed",
      "countUnit": "days",
      "countNumber": 14
    },
    "action": { "type": "expire" }
  }]
}
```

## Pricing

- **Storage**: Per GB-month of image data stored.
- **Data transfer**: Pulls **within the same Region** (for example to ECS/EC2) are **free**, **out to the internet** and cross-Region transfer are charged.
- **Enhanced scanning** (Inspector) and **replication** have extra costs.
- Use **lifecycle policies** to control storage cost.

## ECR vs alternatives

| | **ECR** | **Docker Hub / third-party** | **S3 as storage** |
|---|---|---|---|
| Managed on AWS | Yes | No | Not a registry |
| IAM integration | Native | No | - |
| Private network pull | **VPC endpoints** | Needs internet/NAT | - |
| Scanning, replication | Built in | Varies | - |

## Exam tips

- Keywords **Docker images**, **container registry**, **store container images** -> **ECR**.
- **ECS / EKS / Fargate** pull from ECR using the **task execution role** or **node role**, permissions needed: `ecr:GetAuthorizationToken`, `ecr:BatchGetImage`, `ecr:GetDownloadUrlForLayer`.
- **Cross-account access** -> **repository policy**. **Cross-Region / DR** -> **replication**.
- **Clean up old images** -> **lifecycle policies**. **Vulnerability scanning** -> **image scanning** (Enhanced uses **Inspector**).
- **Private pulls with no internet** -> **VPC endpoints** (`ecr.api`, `ecr.dkr`) **plus S3 gateway endpoint**.
- **Docker login token** lasts **12 hours**. Encryption at rest with **KMS**, in transit with **TLS**.
- **Public images for anyone** -> **ECR Public**. **Cache Docker Hub images** -> **pull through cache**.
- **Lambda container images** are stored in **ECR**.
