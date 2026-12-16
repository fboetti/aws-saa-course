# Week 2 — Network & Data Security (D1 · tasks 1.2, 1.3)

Week 1 decided **who** may call AWS. Week 2 protects **the network the workloads run in** and **the data they hold**, then adds the tools that **record, detect and prove** what happened. Exam weight: Domain 1, *Design Secure Architectures*, is **30 %**.

## Study path

Read in this order: each service builds on the ones before it. Inside each service, follow its own README.

| # | Service | Why here | Builds on |
|---|---|---|---|
| **A. The network** | | | |
| 1 | [VPC](VPC/README.md) (17 notes) | Everything else runs inside or in front of it; SGs and NACLs are the first security layer | Week 1 regions/AZs, IAM policies |
| **B. Edge protection: L7, DDoS, governance** | | | |
| 2 | [WAF](WAF/README.md) | Picks up where SGs/NACLs stop: inspects HTTP requests | VPC 6–7 |
| 3 | [Shield](Shield/README.md) | DDoS; Advanced builds on WAF | WAF |
| 4 | [Firewall Manager](FirewallManager/README.md) | Applies WAF, Shield and SG rules across all accounts | WAF, Shield, Organizations |
| **C. Data protection: keys, certificates, secrets** | | | |
| 5 | [KMS](KMS/README.md) | Encryption at rest for almost every service from here on | IAM policies, cross-account roles |
| 6 | [CloudHSM](CloudHSM/README.md) | KMS's single-tenant alternative; the KMS vs CloudHSM comparison | KMS |
| 7 | [ACM](ACM/README.md) | Encryption in transit (TLS) | KMS |
| 8 | [Secrets Manager](SecretsManager/README.md) | Credentials, encrypted with KMS, rotated by Lambda | KMS, IAM roles, VPC endpoints |
| **D. Logging, detection and response** | | | |
| 9 | [CloudTrail](CloudTrail/README.md) | The API audit log every detection tool reads | KMS, Organizations |
| 10 | [GuardDuty](GuardDuty/README.md) | Threat detection on CloudTrail, Flow Logs, DNS | CloudTrail, VPC 9 |
| 11 | [Inspector](Inspector/README.md) | Vulnerabilities (CVEs) and network exposure | GuardDuty (threat vs vulnerability) |
| 12 | [Macie](Macie/README.md) | Sensitive data in S3 | KMS |
| 13 | [Detective](Detective/README.md) | Root cause of a finding | GuardDuty, CloudTrail |
| 14 | [Security Hub](SecurityHub/README.md) | Aggregates every finding, runs compliance checks | 4, 10–12 |
| **E. Compliance** | | | |
| 15 | [Artifact](Artifact/README.md) | **AWS's** compliance reports | Shared responsibility |
| 16 | [Audit Manager](AuditManager/README.md) | **Your** compliance evidence | CloudTrail, Security Hub |
| **F. Identity for applications** | | | |
| 17 | [Cognito](Cognito/README.md) | App-customer sign-in and AWS credentials | Week 1 federation, ACM |
| 18 | [Directory Service](DirectoryService/README.md) | Active Directory in AWS | Federation, VPN / Direct Connect |

**Practice:** [VPC exercises](VPC/exercises.md) for stage A and [week 2 exercises](exercises.md) for stages B–F.

**Short on time?** VPC (steps 2, 3, 6, 7, 10, 12, 17), KMS, WAF/Shield, CloudTrail, GuardDuty and Secrets Manager cover the most-tested material.

## The security services in one table

Each service README describes only its own job; this is the one place that compares them.

| Service | Verb | Looks at | Output | Fixes anything? |
|---|---|---|---|---|
| **Security groups / NACLs** | **Filter** packets | IP, port, protocol | Allow / drop | Prevents |
| **WAF** | **Filter** web requests | HTTP content, IP, geo, rate | Allow / block / count | Prevents |
| **Shield** | **Absorb** DDoS | L3/L4 (L7 with Advanced) | Mitigation | Prevents |
| **Firewall Manager** | **Govern** firewall rules | Policies across accounts | Compliance, auto-remediation | Applies rules |
| **KMS / CloudHSM** | **Encrypt** (keys) | Data at rest | Ciphertext | Protects |
| **ACM** | **Encrypt** in transit | TLS endpoints | Certificates | Protects |
| **Secrets Manager** | **Store and rotate** secrets | Credentials | Secret values | Protects |
| **CloudTrail** | **Record** API calls | Control and data plane | Event logs | No |
| **GuardDuty** | **Detect** threats | CloudTrail, Flow Logs, DNS, EKS, RDS logins | Threat findings | No |
| **Inspector** | **Scan** for vulnerabilities | EC2, ECR images, Lambda | CVE / reachability findings | No |
| **Macie** | **Discover** sensitive data | S3 objects and bucket posture | PII / policy findings | No |
| **Detective** | **Investigate** | CloudTrail, Flow Logs, GuardDuty | Behaviour graph | No |
| **Security Hub** | **Aggregate and check** | All of the above + Config rules | Normalized findings, security score | No (EventBridge does) |
| **AWS Config** (week 7) | **Record configuration**, evaluate rules | Resource settings | Compliance status | Optional remediation |
| **Audit Manager** | **Collect evidence** | CloudTrail, Config, Security Hub | Audit reports | No |
| **Artifact** | **Download** AWS's reports | AWS's compliance | SOC/PCI/ISO documents, BAA | No |

Memory hook: **GuardDuty detects, Inspector scans, Macie classifies, Detective investigates, Security Hub aggregates, Audit Manager proves, Artifact downloads.**

## How the detection services work together

GuardDuty, Inspector, Macie, Detective and Security Hub share the same operating model, so it is described once here:

- **Regional**: enable them **in every Region** you use (Security Hub can then aggregate Regions into a home Region).
- **Multi-account**: a **delegated administrator** account (from Organizations) enables them for all members, **auto-enables new accounts** and sees aggregated findings.
- **No agents** for GuardDuty, Macie, Detective; Inspector uses the **SSM Agent** or agentless snapshot scans.
- **Findings → EventBridge → response**: Lambda (isolate, revoke, quarantine), SNS (notify), SSM Automation / Step Functions (runbooks). None of them remediates on its own.
- **Findings → Security Hub** (normalized as ASFF) → **Detective** for root cause.
- **Free trial** (15–30 days), then pay per volume analyzed / resource scanned.

```
 CloudTrail ─┐
 Flow Logs  ─┼─► GuardDuty ─┐
 DNS logs   ─┘              │
 EC2/ECR/Lambda ► Inspector ┼─► Security Hub ──► EventBridge ──► Lambda / SNS / SSM Automation
 S3 ────────────► Macie ────┤        │
 Firewall Manager, Access   │        └─► Detective (root cause)
 Analyzer, partners ────────┘
```

## Commonly confused pairs (week 2)

| Pair | Tell them apart by |
|---|---|
| SG vs NACL | Stateful/ENI/allow-only vs stateless/subnet/allow+deny → [VPC 7](VPC/07-nacls.md) |
| Gateway vs interface endpoint | S3/DynamoDB, free, route table vs ENI, paid, works from on-prem → [VPC 10](VPC/10-vpc-endpoints.md) |
| Peering vs TGW vs PrivateLink | 1:1 vs hub vs one service → [VPC 14](VPC/14-vpc-lattice.md#choosing-how-to-connect-vpcs) |
| VPN vs Direct Connect | Internet + encrypted + minutes vs dedicated + unencrypted + months → [VPC 16](VPC/16-direct-connect.md) |
| WAF vs Shield vs Firewall Manager | L7 filter vs DDoS vs multi-account governance |
| KMS vs CloudHSM | Shared, IAM, integrated vs dedicated, you own keys → [CloudHSM](CloudHSM/README.md) |
| Secrets Manager vs Parameter Store | Rotation, replication, paid vs config, free → [Secrets Manager](SecretsManager/README.md) |
| CloudTrail vs Config vs CloudWatch | Who did what vs what it looked like vs how it performs |
| Cognito vs Identity Center vs Directory Service | App customers vs employees on AWS vs Active Directory → [Cognito](Cognito/README.md) |
| Artifact vs Audit Manager | AWS's compliance vs yours |
