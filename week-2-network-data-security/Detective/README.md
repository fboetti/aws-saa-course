# Amazon Detective

**Amazon Detective** helps you **analyze, investigate and quickly identify the root cause** of security findings or suspicious activity. It automatically collects **log data** from your AWS resources and uses **machine learning, statistical analysis and graph theory** to build a **linked set of data (behavior graph)** for fast investigation.

> Exam shortcut: "**investigate**" / "**root cause analysis of a security finding**" / "**who did what, and how did it spread**" -> **Detective**. "**Detect** threats" -> **GuardDuty**. "Aggregate findings" -> **Security Hub**.

## How it works

1. Enable Detective (needs **GuardDuty enabled for at least 48 hours** in the account for a new account).
2. Detective **automatically ingests** data from several sources and builds a **behavior graph** (up to **1 year** of history retained).
3. You investigate a finding or entity and see **visualizations, timelines and baselines** instead of querying raw logs.
4. No agents to install and no log pipelines to build.

## Data sources

| Source | Content |
|---|---|
| **AWS CloudTrail** logs | API calls and user activity |
| **Amazon VPC Flow Logs** | Network traffic |
| **Amazon GuardDuty** findings | Detected threats |
| **Amazon EKS audit logs** | Kubernetes activity |
| **AWS Security Hub** findings | Aggregated security findings |

> Detective **reads these on its own**: you do **not** need to enable or configure the logs yourself for Detective (unlike Athena or CloudWatch Logs Insights investigations).

## Key features

- **Behavior graph**: entities (IP addresses, EC2 instances, IAM users and roles, accounts, EKS clusters) and the **relationships** between them over time.
- **Finding groups**: related findings clustered together (using ML) to show a **single attack** across resources.
- **Entity profiles**: activity, baselines, geolocation, new or unusual behavior.
- **Investigations**: scope and **pivot** between related entities (for example from a finding to the role, to the IP, to affected resources).
- **Visualizations and timelines**: charts of API volume, failed calls, network flows compared with **normal baseline**.
- **Integrates with GuardDuty and Security Hub**: pivot **from a finding directly into Detective**.
- **Detective Investigation** (automated): analyze IAM entities for indicators of compromise and **MITRE ATT&CK** mapping.

## Multi-account

- Uses **AWS Organizations**: a **delegated administrator** account enables Detective for **member accounts** and **centralizes** the behavior graph.
- The behavior graph is **Regional**: enable Detective in **each Region**.

## Pricing

- **30-day free trial**.
- Pay by **volume of data ingested** (GB) from the sources, per Region and account.

## Security

- Data is **encrypted** in transit and at rest.
- **IAM** controls who can use Detective. **CloudTrail** logs Detective API calls.
- Detective is **read-only analysis**: it does **not** change or remediate resources.

## CLI commands

```bash
# Create a behavior graph (enables Detective in the Region)
aws detective create-graph

# List graphs
aws detective list-graphs

# Add / list member accounts
aws detective create-members --graph-arn <arn> --accounts AccountId=<id>,EmailAddress=<email>
aws detective list-members --graph-arn <arn>

# Delete the graph (disable Detective)
aws detective delete-graph --graph-arn <arn>
```

## Security services comparison

| Service | Role |
|---|---|
| **GuardDuty** | **Detects** threats (continuous monitoring, findings) |
| **Detective** | **Investigates** findings, finds the **root cause** |
| **Security Hub** | **Aggregates** findings and compliance checks |
| **Inspector** | **Vulnerability** scanning (EC2, ECR, Lambda) |
| **Macie** | Finds **sensitive data (PII)** in **S3** |
| **Config** | Resource **configuration** history and compliance |
| **CloudTrail** | **API activity** logs (raw data) |
| **Audit Manager** | **Compliance evidence** for audits |

## Quick reference (exam)

- Detective = **investigation and root cause analysis** of security issues, built on a **behavior graph**.
- Sources: **CloudTrail, VPC Flow Logs, GuardDuty, EKS audit logs** (and Security Hub).
- Uses **ML, statistical analysis, graph theory**. **No agents**, no manual log setup.
- **Detects nothing by itself**: pair with **GuardDuty** (detection) and **Security Hub**.
- Multi-account via **Organizations** (delegated admin). **Regional**.
- Analysis only, **no remediation** (use EventBridge/Lambda/Systems Manager to remediate).
