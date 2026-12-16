# AWS Artifact

> **Week 2 · step 15 of 18.** Needs the [shared responsibility model](../../week-1-foundations-identity/concepts/README.md): Artifact documents **AWS's** half. Next: [Audit Manager](../AuditManager/README.md), which documents **yours**.

**AWS Artifact** is a **free self-service portal** in the console for **AWS compliance reports and agreements**.

> Exam shortcut: "**download AWS compliance reports / audit documents**", "**SOC, PCI, ISO reports**", "**sign a BAA (HIPAA)**", "**accept agreements**" → **AWS Artifact**.

| | **Artifact Reports** | **Artifact Agreements** |
|---|---|---|
| What | Security and compliance documents from **third-party auditors** of AWS | **Review, accept and track** agreements with AWS |
| Examples | **SOC 1/2/3**, **PCI DSS**, **ISO 27001**, **FedRAMP** | **BAA** (Business Associate Addendum, **HIPAA**), GDPR data processing addendum |
| Scope | AWS infrastructure and services | One account or **all accounts in an Organization** |

- **Free**, no setup; some reports require accepting an **NDA** before download.
- Access controlled by **IAM** (`artifact:*` permissions).
- It proves **AWS's** compliance. Assessing **your** workloads is the job of **Config**, **Security Hub** and **Audit Manager**.

## Exam tips

| Requirement | Answer |
|---|---|
| Auditor wants AWS's SOC 2 / PCI report | **Artifact Reports** |
| Process health data under HIPAA | Accept the **BAA** in **Artifact Agreements** |
| Evidence that **our** resources meet PCI DSS | **Audit Manager** (not Artifact) |

**Practice:** [week 2 exercises, Lab 10](../exercises.md#lab-10--artifact-and-audit-manager-whose-compliance-artifact-audit-manager).
