# Amazon Detective

> **Week 2 · step 13 of 18.** Needs [GuardDuty](../GuardDuty/README.md) (the findings you investigate) and [CloudTrail](../CloudTrail/README.md). Shared detection-service pattern: [week overview](../README.md#how-the-detection-services-work-together). Next: [Security Hub](../SecurityHub/README.md).

**Amazon Detective** helps you **investigate and find the root cause** of security findings. It ingests logs automatically and uses **machine learning, statistics and graph theory** to build a **behaviour graph** you can explore instead of querying raw logs.

> Exam shortcut: "**investigate**", "**root cause of a security finding**", "**who did what, and how did it spread**" → **Detective**. "**Detect**" → GuardDuty.

## How it works

1. Enable it (**GuardDuty must have been enabled for at least 48 hours**).
2. It ingests data on its own (no log pipelines to build) and keeps up to **1 year** of history in the behaviour graph.
3. You open a finding or an entity and get **visualizations, timelines and baselines**.

| Source | Content |
|---|---|
| CloudTrail logs | API calls and user activity |
| VPC Flow Logs | Network traffic |
| GuardDuty findings | Detected threats |
| EKS audit logs | Kubernetes activity |
| Security Hub findings | Aggregated findings |

## Features

- **Behaviour graph**: entities (IPs, instances, IAM users and roles, accounts, EKS clusters) and their relationships over time.
- **Finding groups**: related findings clustered by ML into **one attack story**.
- **Entity profiles** with baselines, geolocation, new or unusual behaviour; **pivot** from a finding to the role, the IP, the affected resources.
- One click from a **GuardDuty** or **Security Hub** finding into Detective.
- **Read-only**: it changes nothing. Pricing per GB ingested; 30-day trial.

## Commands

```bash
GRAPH_ARN=$(aws detective create-graph --query GraphArn --output text)
aws detective list-graphs
aws detective delete-graph --graph-arn $GRAPH_ARN     # disable
```

## Exam tips

| Requirement | Answer |
|---|---|
| Find the root cause of a GuardDuty finding quickly | **Detective** |
| Visualize how a compromised role was used across resources | **Detective** behaviour graph |
| Investigate without building a log pipeline | **Detective** (vs Athena on CloudTrail) |
| Detective shows nothing for a brand-new account | Needs GuardDuty running **48 h** |

**Practice:** [week 2 exercises, Lab 9](../exercises.md#lab-9--security-hub-as-the-single-pane-and-detective-security-hub-detective).
