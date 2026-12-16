# Amazon Macie

> **Week 2 · step 12 of 18.** Needs [KMS](../KMS/README.md) (Macie must be able to decrypt what it scans) and the [S3 bucket policy basics](../../week-1-foundations-identity/IAM/02-policies.md). Shared detection-service pattern: [week overview](../README.md#how-the-detection-services-work-together). Next: [Detective](../Detective/README.md).

**Amazon Macie** **discovers, classifies and protects sensitive data in Amazon S3** using **machine learning and pattern matching**, and evaluates the **security posture of your buckets**.

> Exam shortcut: "**sensitive data / PII in S3**", "**credit card numbers in buckets**", "**S3 data classification**" → **Macie**. **S3 only.**

## What it does

1. **Bucket inventory and posture**: public access, encryption, sharing with other accounts or outside the Organization, evaluated continually.
2. **Sensitive data discovery**: scans objects for PII, financial data, credentials.
3. **Findings** for alerting and remediation. Macie **only reads**: it changes nothing and stores no copy of the data, just locations and metadata.

## Detecting sensitive data

| Type | Examples |
|---|---|
| **Managed data identifiers** | PII (names, addresses, passport, national IDs), financial (credit cards, bank accounts), **credentials** (AWS secret keys, private keys), health data |
| **Custom data identifiers** | Your **regex** + optional **keywords** and proximity (e.g. `EMP-[0-9]{6}`) |
| **Allow lists** | Text or regex to ignore accepted matches |

- **Discovery jobs**: one-time or scheduled (daily, weekly, monthly) on chosen buckets; **automated discovery** samples all buckets continuously.
- Formats: text, CSV/TSV, JSON, Parquet/Avro, Office/PDF, zip/gzip/tar.
- Encrypted objects: **SSE-S3** fine; **SSE-KMS** only if Macie's role may use the key; **SSE-C can't be analyzed**.

## Findings

| Type | Meaning |
|---|---|
| **Policy findings** | Bucket-level: block public access disabled, encryption disabled, bucket public or shared externally |
| **Sensitive data findings** | Sensitive data found in an object (type, count, location) |

Kept for **90 days**; results can be exported to S3 (KMS-encrypted). Pricing: per bucket monitored + per GB inspected; 30-day trial.

## Commands

```bash
aws macie2 enable-macie
aws macie2 describe-buckets --query 'buckets[].[bucketName,publicAccess.effectivePermission,serverSideEncryption.type]'
aws macie2 create-classification-job --job-type ONE_TIME --name lab-pii-scan \
  --s3-job-definition '{"bucketDefinitions":[{"accountId":"'$ACCOUNT_ID'","buckets":["'$BUCKET'"]}]}'
aws macie2 create-custom-data-identifier --name employee-id --regex 'EMP-[0-9]{6}'
aws macie2 list-findings
```

## Exam tips

| Requirement | Answer |
|---|---|
| Find PII / credit card numbers in S3 | **Macie** |
| Alert when a bucket becomes public | Macie **policy finding** (or Config / Access Analyzer) |
| Detect an internal ID format | **Custom data identifier** |
| Quarantine objects with PII automatically | Finding → **EventBridge → Lambda** |
| PII in RDS / EBS | **Not Macie** (S3 only) |

**Practice:** [week 2 exercises, Lab 8](../exercises.md#lab-8--inspector-and-macie-find-what-is-wrong-before-an-attacker-does-inspector-macie).
