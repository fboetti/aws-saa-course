# Amazon Inspector

> **Week 2 · step 11 of 18.** Needs [GuardDuty](../GuardDuty/README.md) (to tell *threats* from *vulnerabilities*) and the [VPC](../VPC/README.md) (network reachability findings). Shared detection-service pattern: [week overview](../README.md#how-the-detection-services-work-together). Next: [Macie](../Macie/README.md).

**Amazon Inspector** is **automated, continual vulnerability management**: it finds **software vulnerabilities (CVEs)** and **unintended network exposure** in your workloads and ranks them.

> Exam shortcut: "**vulnerability scanning**", "**CVE**", "**scan EC2 / container images / Lambda**", "**network reachability**" → **Inspector**.

## What it scans

| Resource | What is scanned |
|---|---|
| **EC2 instances** | OS and language-package **CVEs** + **network reachability** |
| **ECR container images** | OS and language packages, on **push** and continuously (this is **ECR enhanced scanning**) |
| **Lambda functions** | Dependencies and, optionally, **code** (injection, leaks, weak crypto) |

Not S3, not RDS, not on-premises servers.

## How it works

1. Enable it (one account or the Organization). It **discovers** EC2, ECR and Lambda automatically.
2. **Continual scanning**: rescans when a **new CVE** is published, a package changes, an instance launches or an image is pushed. No scan schedules.
3. Prioritized findings with remediation guidance.

| EC2 mode | Detail |
|---|---|
| **Agent-based** | Uses the **SSM Agent**: the instance must be SSM-managed |
| **Agentless** | Scans **EBS snapshots**, no agent |
| **Hybrid** | Agent where possible, agentless otherwise |

**Network reachability** (ports reachable via IGW, VPN, DX, peering) needs **no agent**: it is computed from the VPC configuration.

## Findings

- **Inspector risk score 1–10**: the CVSS score adjusted for **context** (reachability, exploit availability).
- Severity Critical / High / Medium / Low / Informational; vulnerable package, **fixed version**, remediation steps.
- **SBOM export**; suppression rules.
- Inspector **finds, doesn't fix**: patch with **SSM Patch Manager**, triggered from EventBridge.
- Pricing per EC2 instance / image scanned / Lambda function per month; 15-day trial. The CLI is `inspector2` (`inspector` is the retired Classic version).

## Commands

```bash
aws inspector2 enable --resource-types EC2 ECR LAMBDA
aws inspector2 list-findings --filter-criteria '{"severity":[{"comparison":"EQUALS","value":"CRITICAL"}]}'
aws inspector2 list-finding-aggregations --aggregation-type REPOSITORY
```

## Exam tips

| Requirement | Answer |
|---|---|
| Find CVEs on EC2 and in container images continuously | **Inspector** |
| Scan EC2 that has no SSM Agent | **Agentless** (snapshot) scanning |
| Which instances have ports open to the internet? | Inspector **network reachability** |
| Fix the vulnerabilities automatically | EventBridge → **SSM Patch Manager / Automation** |
| ECR basic vs enhanced scanning | Enhanced = **Inspector** (continuous, language packages) |

**Practice:** [week 2 exercises, Lab 8](../exercises.md#lab-8--inspector-and-macie-find-what-is-wrong-before-an-attacker-does-inspector-macie).
