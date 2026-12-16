# AWS Security Hub

> **Week 2 · step 14 of 18.** Needs the services whose findings it collects: [GuardDuty](../GuardDuty/README.md), [Inspector](../Inspector/README.md), [Macie](../Macie/README.md), [Firewall Manager](../FirewallManager/README.md). It closes the detection stage. Next: [Artifact](../Artifact/README.md).

**AWS Security Hub** is a **cloud security posture management (CSPM)** service: it **aggregates, normalizes and prioritizes findings** from AWS services and partners, and runs **automated best-practice checks** against your accounts.

> Exam shortcut: "**central view of security findings**", "**aggregate findings across accounts and Regions**", "**CIS / PCI DSS compliance checks**", "**single pane of glass**" → **Security Hub**. It **detects no threats itself**.

## Finding sources

| Source | Examples |
|---|---|
| **AWS services** | GuardDuty, Inspector, Macie, **IAM Access Analyzer**, Firewall Manager, SSM Patch Manager, Config |
| **Partners** | Palo Alto, CrowdStrike, Splunk, Trend Micro… |
| **Custom** | Your own, via `BatchImportFindings` |

All findings are normalized into the **AWS Security Finding Format (ASFF)**.

## Security standards

| Standard | Focus |
|---|---|
| **AWS Foundational Security Best Practices (FSBP)** | AWS-defined best practices |
| **CIS AWS Foundations Benchmark** | CIS hardening guidance |
| **PCI DSS** | Payment card industry |
| **NIST SP 800-53** | US federal controls |

- Checks run as **AWS Config rules**, so **Config must be enabled** with resource recording (and is billed separately).
- Each control: Passed / Failed / Warning / Not available. **Security score** = % of controls passed.
- **Insights**: saved, grouped filters ("S3 buckets with public write", "resources with most findings"); managed and custom.

## Automation

| Option | Detail |
|---|---|
| **EventBridge** | Event per finding → Lambda, SNS, Step Functions, SSM Automation |
| **Custom actions** | Send selected findings to EventBridge from the console on demand |
| **Automation rules** | Update findings automatically (severity, suppression, workflow status), no code |
| **Remediation playbooks** | Prebuilt SSM Automation runbooks |

Example: GuardDuty flags a compromised EC2 → Security Hub → EventBridge → Lambda swaps its SG to an isolation SG.

## Multi-account and Regions

- **Delegated administrator** sees all member accounts; **central configuration** enables standards and controls through policies.
- Regional, but a **finding aggregator** in a **home Region** collects findings, insights and scores from linked Regions.
- Findings retained **90 days** after last update. Pricing per check and per ingested finding (first 10,000 per account/Region/month free); 30-day trial.

## Commands

```bash
aws securityhub enable-security-hub --enable-default-standards
aws securityhub get-findings --filters '{"SeverityLabel":[{"Value":"CRITICAL","Comparison":"EQUALS"}]}' --max-items 5
aws securityhub create-finding-aggregator --region-linking-mode ALL_REGIONS
aws securityhub batch-update-findings --finding-identifiers Id=<id>,ProductArn=<arn> --workflow Status=RESOLVED
```

## Exam tips

| Requirement | Answer |
|---|---|
| One dashboard for GuardDuty, Inspector, Macie findings in all accounts | **Security Hub** + delegated admin |
| Findings from every Region in one place | **Finding aggregator** (home Region) |
| Continuous CIS / PCI DSS checks | Security Hub **standards** (needs **Config**) |
| Auto-remediate a finding type | **EventBridge** → Lambda / SSM Automation |
| Auto-suppress known-acceptable findings | **Automation rules** |

**Practice:** [week 2 exercises, Lab 9](../exercises.md#lab-9--security-hub-as-the-single-pane-and-detective-security-hub-detective).
