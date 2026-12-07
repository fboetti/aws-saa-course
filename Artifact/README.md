# AWS Artifact

**AWS Artifact** is a **self-service portal** for **on-demand access** to **AWS compliance reports and agreements**. It is **free** and accessed from the **AWS Console**.

> Exam shortcut: "**download AWS compliance reports / audit documents**", "**SOC, PCI, ISO reports**", "**sign a BAA (HIPAA)**", "**accept agreements**" -> **AWS Artifact**.

## Two main sections

| | **Artifact Reports** | **Artifact Agreements** |
|---|---|---|
| **What** | **Security and compliance documents** from **third-party auditors** | **Review, accept and track** agreements with AWS |
| **Examples** | **SOC 1/2/3**, **PCI DSS**, **ISO 27001**, **FedRAMP**, **GDPR**-related reports | **BAA** (Business Associate Addendum for **HIPAA**), **GDPR** data processing addendum |
| **Scope** | Reports on **AWS infrastructure and services** | Agreements for **a single account** or **all accounts in an AWS Organization** |

## Key points

- **Free**, no setup: **no charge** for the service itself.
- Some reports require accepting a **non-disclosure agreement (NDA)** before downloading.
- Used for **audits and compliance** evidence: show auditors that the **AWS side of the shared responsibility model** is compliant.
- Does **not** assess **your** workloads: use **AWS Config**, **Audit Manager** or **Security Hub** for that.
- Access is controlled with **IAM** permissions (for example, a user needs **Artifact** permissions to download reports).
