# Amazon Macie

**Amazon Macie** is a **fully managed data security and data privacy service** that uses **machine learning and pattern matching** to **discover, classify and protect sensitive data in Amazon S3**.

> Exam shortcut: "**sensitive data in S3**" / "**PII discovery**" / "**credit card numbers in buckets**" / "**S3 data classification**" -> **Macie**. "Detect threats / malicious activity" -> **GuardDuty**. "Vulnerability scanning" -> **Inspector**.

## What it does

- **Inventories S3 buckets** and evaluates their **security posture**: **public access**, **no encryption**, **shared with other accounts / outside the Organization**.
- **Scans objects** in S3 to find **sensitive data**.
- Generates **findings** and sends them to other services for **alerting and remediation**.

> Macie works on **S3 only**. It does not scan EBS, RDS, DynamoDB or on-premises data.

## Sensitive data detection

| Type | Examples |
|---|---|
| **Managed data identifiers** | Built-in detectors: **PII** (names, addresses, SSN, passport), **financial** (credit card numbers, bank accounts), **credentials** (AWS secret keys, private keys), **health data** |
| **Custom data identifiers** | Your own **regex** + optional **keywords** and **proximity** rules (e.g. internal employee ID) |
| **Allow lists** | **Text or regex** to **ignore** known, accepted matches |

## How it works

1. **Enable** Macie in the Region (or via **Organizations**).
2. Macie creates a **bucket inventory** and **continually evaluates** bucket policies, ACLs and encryption (**automated discovery**, sampling).
3. Run **sensitive data discovery jobs**:
   - **One-time** or **scheduled** (daily, weekly, monthly).
   - Choose **buckets** (or criteria-based selection) and the identifiers to use.
4. Macie produces **findings**, stored for **90 days**. Optionally export results to S3 (**KMS encrypted**).

### Supported objects

- Text, CSV/TSV, JSON, **Parquet / Avro**, Word/Excel/PDF, **compressed archives** (zip, gzip, tar).
- Objects encrypted with **SSE-S3, SSE-KMS (customer managed key Macie can use)**. **SSE-C** objects **cannot** be analyzed.

## Findings

| Type | Meaning |
|---|---|
| **Policy findings** | **Bucket-level** issues: block public access **disabled**, encryption **disabled**, bucket **made public** or **shared externally**, bucket policy changed |
| **Sensitive data findings** | **Sensitive data found** in an S3 object (type, count, location) |

- **Severity**: Low, Medium, High (sensitive data findings based on type and amount).
- Findings include the **bucket, object key**, and **occurrences** of the sensitive data.
- **Suppression rules** hide findings you accept.

## Integrations

| Service | Use |
|---|---|
| **Amazon EventBridge** | Event for **each finding** -> **Lambda, SNS, SQS, Step Functions** for **automated remediation** (e.g. make bucket private, quarantine object) |
| **AWS Security Hub** | Findings sent automatically for a **central** view |
| **Amazon S3** | Source of scanned data and **destination** for exported results |
| **AWS KMS** | Encrypt exported results, read **SSE-KMS** objects |
| **AWS Organizations** | **Delegated administrator** manages all member accounts |
| **AWS CloudTrail** | Logs Macie API calls |

## Multi-account and Regions

- **Delegated administrator** account enables Macie for **all Organization members** and sees **aggregated findings**.
- Macie is **Regional**: **enable per Region** (it only scans buckets in that Region).

## Pricing

- **Bucket inventory and posture monitoring**: per **S3 bucket** monitored per month.
- **Sensitive data discovery**: per **GB of data inspected**.
- **Automated discovery**: per **GB** (sampled) per month.
- **30-day free trial**.

## Security

- **IAM** access control and **service-linked role** (`AWSServiceRoleForAmazonMacie`).
- Macie **does not modify** your data: it **only reads** and reports. It **stores no copy** of the sensitive data, only **locations and metadata**.
- Remediation is **your job** (EventBridge + Lambda).

## CLI commands

```bash
# Enable Macie
aws macie2 enable-macie

# Check status
aws macie2 get-macie-session

# Bucket inventory and posture
aws macie2 describe-buckets

# Create a one-time sensitive data discovery job
aws macie2 create-classification-job \
  --job-type ONE_TIME \
  --name pii-scan \
  --s3-job-definition '{"bucketDefinitions":[{"accountId":"<account-id>","buckets":["my-bucket"]}]}'

# Create a custom data identifier
aws macie2 create-custom-data-identifier \
  --name employee-id --regex 'EMP-[0-9]{6}'

# List and read findings
aws macie2 list-findings
aws macie2 get-findings --finding-ids <finding-id>

# Delegate administration (from Organizations management account)
aws macie2 enable-organization-admin-account --admin-account-id <account-id>

# Disable Macie
aws macie2 disable-macie
```

## Macie vs related services

| Service | Purpose |
|---|---|
| **Macie** | **Sensitive data (PII)** discovery and **S3 posture** |
| **GuardDuty** | **Threat detection** (malicious activity, anomalies) from logs |
| **Inspector** | **Vulnerability scanning** of EC2, ECR, Lambda |
| **Detective** | **Investigates** and finds the **root cause** of findings |
| **Security Hub** | **Aggregates** findings from Macie, GuardDuty, Inspector, etc. |
| **Config** | Resource **configuration** compliance |
| **Audit Manager** | Collects **audit evidence** for compliance |

## Quick reference (exam)

- Macie = **sensitive data discovery** (**PII, financial, credentials**) in **S3** using **ML + pattern matching**.
- Two finding types: **policy findings** (bucket posture) and **sensitive data findings** (object content).
- **Custom data identifiers** = **regex + keywords**.
- Findings go to **EventBridge** and **Security Hub** (automate **remediation**).
- **Regional**, multi-account via **Organizations** delegated admin.
- Macie **detects**, it does **not fix**. **S3 only**.
- "PII in S3" -> **Macie**. "Threats" -> **GuardDuty**. "CVEs" -> **Inspector**.
