# AWS Secrets Manager

> **Week 2 · step 8 of 18.** Needs [KMS](../KMS/README.md) (encrypts every secret) and [IAM roles](../../week-1-foundations-identity/IAM/01-identities.md) (how apps fetch secrets). Next: [CloudTrail](../CloudTrail/README.md).

**AWS Secrets Manager** **stores, retrieves, rotates and controls access to secrets** (database credentials, API keys, tokens) so they are **never hardcoded** in code or config.

> Exam shortcut: "**store database credentials securely**", "**automatic rotation**", "**RDS password rotation**", "**secrets replicated across Regions**" → **Secrets Manager**. "Cheap config values or secrets, no rotation" → **SSM Parameter Store**. "Manage encryption keys" → **KMS**.

First choice, before storing anything: if the service supports an **IAM role**, use the role and store no credential at all.

## What it stores

- DB credentials (RDS, Aurora, Redshift, DocumentDB), API keys, OAuth tokens, SSH keys: any text or binary up to **64 KB**, usually JSON (`username`, `password`, `host`, `port`).
- **Versions** tracked by **staging labels**: **AWSCURRENT** (active), **AWSPREVIOUS** (before the last rotation), **AWSPENDING** (during rotation).

## Features

| Feature | Detail |
|---|---|
| **Automatic rotation** | On a schedule, with a **Lambda** function (or **managed rotation**) |
| **Encryption** | **Always** at rest with KMS (`aws/secretsmanager` or a customer managed key) |
| **Access** | **IAM policies** + **resource-based policies** (cross-account) |
| **Multi-Region replication** | Read replicas in other Regions, kept in sync, **promotable** |
| **Auditing** | **CloudTrail** logs every access and change |
| **Integrations** | RDS, Aurora, Redshift, DocumentDB, ECS, EKS, Lambda, CloudFormation |

## Rotation

1. Secrets Manager invokes the **rotation Lambda** on the schedule.
2. Four steps: **createSecret → setSecret → testSecret → finishSecret**.
3. The new credential is set in the database; **AWSCURRENT** moves to the new version.

- **Managed rotation** (no Lambda to maintain) for RDS, Aurora, Redshift, DocumentDB master credentials; **RDS can manage the master password** in Secrets Manager (`--manage-master-user-password`).
- **Custom Lambda** for anything else (third-party APIs…).
- The Lambda needs network access to the **database** (same VPC) **and** to **Secrets Manager** (interface endpoint or NAT: [VPC step 10](../VPC/10-vpc-endpoints.md)).
- Apps must **fetch at runtime** (or cache with a refresh) to pick up rotated values.

## Accessing secrets

- `GetSecretValue` through the SDK/CLI, authorized by the caller's **IAM role**; **caching clients** cut calls and cost.
- **ECS/EKS**: inject into containers from the task definition.
- **CloudFormation**: dynamic reference `{{resolve:secretsmanager:secret-id:SecretString:password}}`.
- Restrict to a VPC endpoint with `aws:SourceVpce` in the resource policy.
- **Deletion** has a **7–30 day recovery window** (default 30), restorable; force-delete skips it.

## Secrets Manager vs Parameter Store

| | **Secrets Manager** | **SSM Parameter Store** |
|---|---|---|
| Purpose | **Secrets** | **Config values** and secrets |
| Automatic rotation | **Yes** | **No** (build it yourself) |
| Multi-Region replication | **Yes** | No |
| Encryption | **Always** (KMS) | Optional (`SecureString`) |
| Max size | **64 KB** | **4 KB** standard / **8 KB** advanced |
| Cross-account | Resource policy | Advanced tier via RAM |
| Cost | **Per secret per month** + per 10,000 calls (30-day trial) | **Free** standard tier |
| RDS integration | **Native** | Manual |

## Commands

```bash
aws secretsmanager create-secret --name lab/db/credentials \
  --secret-string '{"username":"admin","password":"S3cr3t!"}'
aws secretsmanager get-secret-value --secret-id lab/db/credentials
aws secretsmanager put-secret-value --secret-id lab/db/credentials \
  --secret-string '{"username":"admin","password":"N3wS3cr3t!"}'
aws secretsmanager list-secret-version-ids --secret-id lab/db/credentials   # staging labels
aws secretsmanager rotate-secret --secret-id lab/db/credentials \
  --rotation-lambda-arn $LAMBDA_ARN --rotation-rules AutomaticallyAfterDays=30
aws secretsmanager replicate-secret-to-regions --secret-id lab/db/credentials --add-replica-regions Region=eu-west-1
aws secretsmanager delete-secret --secret-id lab/db/credentials --recovery-window-in-days 7
aws secretsmanager restore-secret --secret-id lab/db/credentials
```

## Exam tips

| Requirement | Answer |
|---|---|
| Rotate RDS credentials automatically | **Secrets Manager** (managed rotation) |
| Cheapest storage for config strings | **Parameter Store** (standard) |
| Same secret available in a DR Region | **Multi-Region replication** |
| Another account must read the secret | **Resource policy** + a **customer managed KMS key** it can use |
| Rotation Lambda times out | Network path to the DB **and** to Secrets Manager (endpoint/NAT) |
| Secret deleted by mistake | **Restore** within the recovery window |

**Practice:** [week 2 exercises, Lab 5](../exercises.md#lab-5--secrets-manager-and-a-lambda-that-reads-the-secret-secrets-manager).
