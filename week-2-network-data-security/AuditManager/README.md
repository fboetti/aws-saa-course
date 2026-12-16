# AWS Audit Manager

> **Week 2 · step 16 of 18.** Needs [CloudTrail](../CloudTrail/README.md) and [Security Hub](../SecurityHub/README.md): they are its evidence sources. Next: [Cognito](../Cognito/README.md).

**AWS Audit Manager** **continuously audits your AWS usage** against regulations and standards: it **collects evidence automatically** and produces **audit-ready reports**, replacing screenshots and spreadsheets.

> Exam shortcut: "**automate evidence collection**", "**audit-ready report**", "**continuously audit against PCI DSS, HIPAA, GDPR, SOC 2**" → **Audit Manager**. "Is my resource compliant right now?" → **AWS Config**. "AWS's own compliance reports" → **Artifact**.

## How it works

1. Choose a **framework** (prebuilt or custom).
2. Create an **assessment** scoped to accounts and services.
3. Evidence is **collected automatically**.
4. **Delegates** (reviewers) review evidence, add **manual evidence** and comments.
5. Generate an **assessment report** into **S3** (with a hash and signature for integrity).

| Concept | Description |
|---|---|
| **Framework** | **Controls** grouped in control sets, mapped to a standard |
| **Control** | A requirement with **data sources** saying where evidence comes from |
| **Assessment** | A running framework scoped to accounts; collects evidence |
| **Evidence** | Config snapshot, log, API call, compliance check or manual upload |
| **Assessment report** | Packaged evidence in S3 |

- **Prebuilt frameworks**: PCI DSS, HIPAA, GDPR, SOC 2, NIST 800-53, FedRAMP, ISO 27001, CIS, Well-Architected… They help the audit but **don't guarantee** compliance.

## Evidence sources

| Source | Evidence |
|---|---|
| **CloudTrail** | User activity |
| **AWS Config** | Resource configuration and Config rule results |
| **Security Hub** | Compliance check results |
| **AWS API calls** | Configuration snapshots taken directly |
| **Manual** | Files in S3, text answers for non-automated controls |

- **Collects and organizes, never enforces or fixes.**
- Multi-account via a **delegated administrator**; evidence encrypted with KMS and kept in the Region of the assessment.

## Commands

```bash
aws auditmanager list-assessment-frameworks --framework-type Standard \
  --query 'frameworkMetadataList[].name' --output table
aws auditmanager create-assessment-report --name lab-report --assessment-id <id>
```

## Exam tips

| Requirement | Answer |
|---|---|
| Collect PCI DSS evidence continuously for the auditors | **Audit Manager** |
| Download AWS's PCI attestation | **Artifact** |
| Flag non-compliant resources and remediate | **Config** rules + remediation |
| Aggregate security findings | **Security Hub** |

**Practice:** [week 2 exercises, Lab 10](../exercises.md#lab-10--artifact-and-audit-manager-whose-compliance-artifact-audit-manager).
