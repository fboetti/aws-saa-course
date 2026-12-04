# AWS Audit Manager

**AWS Audit Manager** helps you **continuously audit your AWS usage** to simplify risk and **compliance assessment** against regulations and industry standards. It **automatically collects evidence** and generates **audit-ready reports**, replacing manual screenshots and spreadsheets.

> Exam shortcut: "**automate evidence collection**" / "**audit-ready report**" / "**continuously audit against PCI DSS, HIPAA, GDPR, SOC 2**" -> **Audit Manager**. "Is my resource compliant right now?" -> **AWS Config**. "Download AWS's own compliance reports" -> **AWS Artifact**.

## How it works

1. Choose a **framework** (prebuilt or custom).
2. Create an **assessment** scoped to your AWS **accounts** (and services).
3. Audit Manager **collects evidence** automatically from AWS sources.
4. **Delegates** (auditors, reviewers) review evidence, add **manual evidence** and comments.
5. Generate an **assessment report** and store it in **S3**.

## Core concepts

| Concept | Description |
|---|---|
| **Framework** | Collection of **controls** grouped in **control sets**, maps to a standard |
| **Control** | Requirement with **control sources** that define where evidence comes from |
| **Assessment** | Running instance of a framework, scoped to accounts, collects evidence |
| **Evidence** | Record proving a control is met: config snapshot, log, API call, compliance check, manual upload |
| **Evidence folder** | Evidence grouped by **date and control** inside an assessment |
| **Assessment report** | Packaged summary and evidence, stored in **S3**, with an integrity-checked hash |
| **Delegation** | Assign **control sets** to people for review (role: owner or tester) |

## Frameworks

- **Prebuilt frameworks** (AWS-managed): **PCI DSS**, **HIPAA**, **GDPR**, **SOC 2**, **NIST 800-53**, **FedRAMP**, **ISO 27001**, **CIS**, **AWS Well-Architected** and more.
- **Custom frameworks**: build your own from prebuilt or custom controls, or **share** frameworks across accounts and Regions.
- Prebuilt frameworks help with the audit but **do not guarantee** compliance by themselves.

## Evidence sources

| Source | Evidence type |
|---|---|
| **AWS CloudTrail** | **User activity** (API calls, console events) |
| **AWS Config** | **Resource configuration** and **compliance** (Config rules) |
| **AWS Security Hub** | **Compliance checks** (security findings) |
| **AWS API calls** | **Configuration snapshots** taken directly by Audit Manager |
| **Manual evidence** | Files uploaded to **S3**, text responses, for non-automated controls |

> Audit Manager **does not enforce or fix** anything, it only **collects and organizes** evidence. Enable **Config** and **Security Hub** for the best coverage.

## Multi-account

- Integrates with **AWS Organizations**: run assessments across **many accounts** from a **delegated administrator** account.
- Evidence from member accounts is collected centrally.

## Security and integrity

- Evidence is stored in Audit Manager and **encrypted at rest** (**KMS**: AWS owned or customer managed key).
- **Assessment reports** go to an **S3 bucket** you choose, with a **hash** and a **digital signature** to prove integrity.
- Access controlled with **IAM** (audit owner, delegate roles) and all actions logged in **CloudTrail**.
- Evidence is **regional**: data stays in the Region where the assessment runs.

## Typical workflow (CLI)

```bash
# List prebuilt/custom frameworks
aws auditmanager list-assessment-frameworks --framework-type Standard

# Create an assessment from a framework
aws auditmanager create-assessment --cli-input-json file://assessment.json

# Get evidence for a control
aws auditmanager get-evidence-by-evidence-folder --assessment-id <id> \
  --control-set-id <set-id> --evidence-folder-id <folder-id>

# Generate an assessment report to S3
aws auditmanager create-assessment-report --name my-report --assessment-id <id>
```

## Audit Manager vs similar services

| Service | Purpose |
|---|---|
| **Audit Manager** | **Collect evidence** and produce **audit reports** against a framework, continuously |
| **AWS Config** | **Record resource configuration** and evaluate **compliance rules** (a data source for Audit Manager) |
| **AWS Security Hub** | **Aggregate security findings** and run security standard checks (a data source) |
| **AWS CloudTrail** | **Log API activity** (a data source) |
| **AWS Artifact** | **Download AWS's** compliance reports and agreements (**AWS's** compliance, not yours) |
| **Amazon Inspector** | **Vulnerability** scanning of EC2, ECR, Lambda |
| **AWS Control Tower** | **Governance** and guardrails for a multi-account landing zone |

## Quick reference (exam)

- Audit Manager = **automated evidence collection** + **audit-ready reports** for **compliance audits**.
- Evidence from **CloudTrail**, **Config**, **Security Hub**, **API calls**, plus **manual** uploads.
- Prebuilt frameworks: **PCI DSS, HIPAA, GDPR, SOC 2, NIST, ISO 27001...**, or build **custom** ones.
- Reports are delivered to **S3**. Multi-account via **Organizations**.
- It **assesses and documents**, it does **not remediate** or enforce (use **Config** remediation / **Security Hub**).
- **Artifact** = AWS's compliance docs. **Audit Manager** = **your** compliance evidence.
