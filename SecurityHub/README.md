# AWS Security Hub

**AWS Security Hub** is a **cloud security posture management (CSPM) service** that **aggregates, normalizes and prioritizes security findings** from AWS services and third-party tools, and runs **automated security best-practice checks** against your accounts.

> Exam shortcut: "**central view of security findings**" / "**aggregate findings across accounts and Regions**" / "**compliance checks (CIS, PCI DSS)**" / "**single pane of glass for security**" -> **Security Hub**. "Detect threats" -> **GuardDuty**. "Sensitive data in S3" -> **Macie**. "Vulnerabilities" -> **Inspector**.

## What it does

- **Aggregates findings** from many sources into one place.
- **Normalizes** them into a standard format: **AWS Security Finding Format (ASFF)**.
- Runs **continuous, automated security checks** against **standards** and reports a **security score**.
- **Prioritizes** findings by severity and lets you **automate remediation**.

## Finding sources

| Source | Examples |
|---|---|
| **AWS services** | **GuardDuty, Inspector, Macie, IAM Access Analyzer, Firewall Manager, Systems Manager Patch Manager, Config** |
| **Third-party partners** | Palo Alto, CrowdStrike, Splunk, Trend Micro and others |
| **Custom** | Your own findings sent with the **BatchImportFindings** API (must be in **ASFF**) |

> Security Hub **does not detect threats itself**. It **collects and checks**. The detection is done by the integrated services.

## Security standards (automated checks)

| Standard | Focus |
|---|---|
| **AWS Foundational Security Best Practices (FSBP)** | AWS-defined best practices across services |
| **CIS AWS Foundations Benchmark** | Center for Internet Security hardening guidance |
| **PCI DSS** | Payment card industry compliance |
| **NIST SP 800-53** | US federal security controls |

- Checks use **AWS Config rules** under the hood, so **AWS Config must be enabled** (with **resource recording**).
- Each control gets a status: **Passed, Failed, Warning, Not available**.
- **Security score**: percentage of controls **passed**, per standard and overall.

## How it works

1. **Enable** Security Hub (and **AWS Config**) in the account, per Region.
2. Enable the **standards** and **product integrations** you want.
3. Findings from integrated services **flow in automatically**.
4. View them in the **dashboard**, filter by severity, resource, account, **insights**.
5. **Act**: manual workflow status or **automated remediation**.

### Insights

- **Insights** are **saved, grouped filters** that highlight a security issue (e.g. "S3 buckets with public write", "resources with most findings").
- **Managed insights** are provided, and you can create **custom insights**.

## Automation and remediation

| Option | Detail |
|---|---|
| **Amazon EventBridge** | Event for **each finding** (or custom action) -> **Lambda, SNS, SQS, Step Functions, SSM Automation** |
| **Custom actions** | Send selected findings to **EventBridge** on **demand** from the console |
| **Automation rules** | **Update findings automatically** (change severity, suppress, set workflow status) without code |
| **Automated response and remediation** | Prebuilt **playbooks** (Security Hub remediation solution) using **SSM Automation** |

> Example: GuardDuty finds a compromised EC2 -> Security Hub -> EventBridge -> **Lambda isolates the instance** (swaps the security group).

## Multi-account and Regions

- Integrates with **AWS Organizations**: **delegated administrator** account manages **all member accounts** and sees **aggregated findings**.
- Security Hub is **Regional**, but you can **aggregate findings across Regions** with a **finding aggregator** (**aggregation Region**, also called **home Region**). Findings, insights and the score sync from **linked Regions**.
- **Central configuration** lets the delegated admin **enable standards and controls** across accounts and Regions through **policies**.

## Pricing

- Pay per **security check** (control evaluation) per account per Region per month.
- Pay per **finding ingestion event** (the first 10,000 per account per Region per month are free, for findings from services other than checks).
- **30-day free trial**.
- **AWS Config** has its own charges.

## Security

- **IAM** access control and **service-linked role**. **CloudTrail** logs API calls.
- Findings are **retained for 90 days** after last update.
- Security Hub **does not remediate by default**. You build or enable the response.

## CLI commands

```bash
# Enable Security Hub (with default standards)
aws securityhub enable-security-hub --enable-default-standards

# List available standards and enable one
aws securityhub describe-standards
aws securityhub batch-enable-standards \
  --standards-subscription-requests StandardsArn=<standards-arn>

# List findings (critical only)
aws securityhub get-findings \
  --filters '{"SeverityLabel":[{"Value":"CRITICAL","Comparison":"EQUALS"}]}'

# Change workflow status of a finding
aws securityhub batch-update-findings \
  --finding-identifiers Id=<id>,ProductArn=<product-arn> \
  --workflow Status=RESOLVED

# Aggregate findings across Regions
aws securityhub create-finding-aggregator --region-linking-mode ALL_REGIONS

# Delegate administration (from Organizations management account)
aws securityhub enable-organization-admin-account --admin-account-id <account-id>

# Disable Security Hub
aws securityhub disable-security-hub
```

## Security Hub vs related services

| Service | Purpose |
|---|---|
| **Security Hub** | **Aggregates** findings + **compliance checks** (CSPM) |
| **GuardDuty** | **Threat detection** (malicious activity, anomalies) from logs |
| **Inspector** | **Vulnerability scanning** of EC2, ECR, Lambda |
| **Macie** | **Sensitive data (PII)** discovery in **S3** |
| **Detective** | **Investigates** and finds the **root cause** of findings |
| **Config** | Resource **configuration** tracking and compliance rules (**used by** Security Hub checks) |
| **Audit Manager** | Collects **audit evidence** for compliance |
| **Firewall Manager** | **Centrally manages** WAF, Shield, SG and firewall policies |
| **Trusted Advisor** | **Best-practice** checks (cost, performance, limits), **not** aggregation |

## Quick reference (exam)

- Security Hub = **central dashboard** that **aggregates and prioritizes** findings from **GuardDuty, Inspector, Macie, Firewall Manager, IAM Access Analyzer** and **partners**.
- Findings use **ASFF** (AWS Security Finding Format).
- **Automated compliance checks**: **FSBP, CIS, PCI DSS, NIST 800-53**. Requires **AWS Config**.
- **Remediation** = **EventBridge** -> **Lambda / SSM Automation / SNS**. **Automation rules** update findings with no code.
- **Regional**, with **cross-Region aggregation**. Multi-account via **Organizations** delegated admin.
- Security Hub **aggregates and checks**. It does **not detect threats** or **fix** on its own.
