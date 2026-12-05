# AWS Secrets Manager

**AWS Secrets Manager** is a managed service to **store, retrieve, rotate and control access to secrets** such as **database credentials, API keys and tokens**, so they are **never hardcoded** in code or config files.

> Exam shortcut: "**store database credentials securely**" / "**automatic rotation of secrets**" / "**RDS password rotation**" / "**secrets replicated across Regions**" -> **Secrets Manager**. "Cheap config or secrets, no rotation" -> **SSM Parameter Store**. "Manage encryption keys" -> **KMS**.

## What it stores

- **Database credentials** (RDS, Aurora, Redshift, DocumentDB), **API keys**, **OAuth tokens**, **SSH keys**, any text or binary up to **64 KB**.
- A secret is usually **JSON key/value** pairs (username, password, host, port).
- Secrets have **versions**, tracked with **staging labels**:
  - **AWSCURRENT**: the active version.
  - **AWSPREVIOUS**: the version before the last rotation.
  - **AWSPENDING**: the new version during rotation.

## Key features

| Feature | Detail |
|---|---|
| **Automatic rotation** | Rotate on a **schedule** (e.g. every 30 days) with a **Lambda function** |
| **Encryption** | Always encrypted at rest with **KMS** (**AWS managed key** `aws/secretsmanager` or a **customer managed key**) |
| **Fine-grained access** | **IAM policies** and **resource-based policies** (incl. **cross-account**) |
| **Multi-Region replication** | Replicate a secret to **other Regions** (read replicas kept in sync, can be **promoted** to standalone) |
| **Auditing** | **CloudTrail** logs every access and change |
| **Native integrations** | **RDS, Aurora, Redshift, DocumentDB**, **ECS, EKS, Lambda, CloudFormation** |

## Rotation

1. Secrets Manager invokes a **rotation Lambda** on the schedule.
2. Lambda goes through **4 steps**: **createSecret, setSecret, testSecret, finishSecret**.
3. The new credential is set in the **database**, the staging label **AWSCURRENT** moves to the new version.

- **Managed rotation** (no Lambda to maintain) for **RDS, Aurora, Redshift, DocumentDB** master user credentials.
- **Custom Lambda** for other secret types (third-party APIs, etc.).
- The Lambda needs **network access** to the **database** (same VPC) **and** to **Secrets Manager** (VPC endpoint or NAT).
- Apps must **fetch the secret at runtime** (or cache it) to pick up rotated values.

## Accessing secrets

- Apps call **GetSecretValue** through the **SDK / CLI**, authorized by their **IAM role**.
- **Caching clients** reduce calls and cost.
- **ECS**: inject secrets into **containers** as **environment variables** from the **task definition**.
- **CloudFormation**: **dynamic references** `{{resolve:secretsmanager:secret-id:SecretString:password}}`.
- **RDS** can **generate and manage the master password** in Secrets Manager (`--manage-master-user-password`).
- **VPC interface endpoint** to reach Secrets Manager **privately**.

## Pricing

- Per **secret** per month.
- Per **10,000 API calls**.
- Replica secrets are billed as separate secrets.
- **30-day free trial** per secret.
- Costs **more** than **Parameter Store**.

## Security

- **KMS** encryption, **IAM** and **resource policies**, **CloudTrail** auditing.
- Can **deny** access unless the request comes from a **VPC endpoint** (`aws:SourceVpce`).
- **Deletion** has a **recovery window of 7 to 30 days** (default **30**), during which the secret can be **restored**. Force delete skips it.

## CLI commands

```bash
# Create a secret
aws secretsmanager create-secret \
  --name prod/db/credentials \
  --secret-string '{"username":"admin","password":"S3cr3t!"}'

# Retrieve the secret value
aws secretsmanager get-secret-value --secret-id prod/db/credentials

# Update the value
aws secretsmanager put-secret-value \
  --secret-id prod/db/credentials \
  --secret-string '{"username":"admin","password":"N3wS3cr3t!"}'

# Enable automatic rotation every 30 days
aws secretsmanager rotate-secret \
  --secret-id prod/db/credentials \
  --rotation-lambda-arn <lambda-arn> \
  --rotation-rules AutomaticallyAfterDays=30

# Replicate to another Region
aws secretsmanager replicate-secret-to-regions \
  --secret-id prod/db/credentials \
  --add-replica-regions Region=eu-west-1

# Attach a resource policy (e.g. cross-account access)
aws secretsmanager put-resource-policy \
  --secret-id prod/db/credentials \
  --resource-policy file://policy.json

# Delete with a recovery window (or restore it)
aws secretsmanager delete-secret --secret-id prod/db/credentials --recovery-window-in-days 7
aws secretsmanager restore-secret --secret-id prod/db/credentials
```

## Secrets Manager vs SSM Parameter Store

| | **Secrets Manager** | **SSM Parameter Store** |
|---|---|---|
| **Purpose** | **Secrets** (credentials, keys) | **Config values** and secrets |
| **Automatic rotation** | **Yes** (Lambda / managed) | **No** (build it yourself) |
| **Multi-Region replication** | **Yes**, built in | No |
| **Encryption** | **Always** (KMS) | **Optional** (`SecureString`, KMS) |
| **Max size** | **64 KB** | **4 KB** standard / **8 KB** advanced |
| **Cross-account sharing** | **Yes**, resource policy | Only **advanced** tier with RAM |
| **Cost** | **Per secret** + API calls | **Free** standard tier |
| **RDS integration** | **Native** | Manual |

## Related services

| Service | Purpose |
|---|---|
| **KMS** | Manages the **encryption keys** that protect secrets |
| **SSM Parameter Store** | Cheaper **config / secret** storage, **no rotation** |
| **ACM** | Manages **TLS certificates**, not credentials |
| **IAM roles** | Preferred over stored credentials when the **service supports it** |
| **CloudHSM** | **Dedicated hardware** for keys, not secret storage |

## Quick reference (exam)

- Secrets Manager = store and **automatically rotate** **DB credentials, API keys** and other secrets.
- **Rotation** uses a **Lambda** function. **Managed rotation** for **RDS, Aurora, Redshift, DocumentDB**.
- Always **encrypted with KMS**. Access via **IAM** and **resource policies** (**cross-account** supported).
- **Multi-Region replication** for DR and multi-Region apps.
- **Staging labels**: **AWSCURRENT, AWSPREVIOUS, AWSPENDING**.
- Secret up to **64 KB**. Deletion has a **7 to 30 day** recovery window.
- **Rotation + RDS** -> **Secrets Manager**. **Cheapest config storage** -> **Parameter Store**.
