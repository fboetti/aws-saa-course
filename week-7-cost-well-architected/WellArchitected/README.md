# AWS Well-Architected Framework

Set of **best practices** to evaluate architectures. Exam domains map directly onto the pillars.

> Exam shortcut: every scenario asks for the "**most secure / resilient / performant / cost-effective**" option, which is a pillar. Read the **keyword** and pick the matching pillar.

## The 6 pillars

| Pillar | Design principles | Key services |
|---|---|---|
| **Operational Excellence** | Operations as code, small reversible changes, learn from failure | CloudFormation, CloudWatch, Config, Systems Manager |
| **Security** | Strong identity, traceability, **defense in depth**, protect data in transit/at rest, **least privilege**, automate | IAM, KMS, GuardDuty, WAF, Shield, CloudTrail, Macie |
| **Reliability** | **Auto recovery**, test recovery, scale horizontally, **stop guessing capacity** | Multi-AZ, Auto Scaling, Route 53, ELB, Backup |
| **Performance Efficiency** | Go global in minutes, **serverless**, experiment, mechanical sympathy | CloudFront, Lambda, ElastiCache, Global Accelerator |
| **Cost Optimization** | Consumption model, **measure efficiency**, stop undifferentiated heavy lifting, attribute spend | Budgets, Cost Explorer, Savings Plans, Spot |
| **Sustainability** | Maximize utilization, managed services, Graviton, reduce downstream impact | Graviton, Auto Scaling, serverless |

## Exam domains <-> pillars

| SAA-C03 domain | Weight | Pillar |
|---|---|---|
| Design **Secure** Architectures | 30% | Security |
| Design **Resilient** Architectures | 26% | Reliability |
| Design **High-Performing** Architectures | 24% | Performance Efficiency |
| Design **Cost-Optimized** Architectures | 20% | Cost Optimization |

## Tools

- **AWS Well-Architected Tool**: review workloads against the pillars (console, free).
- **Well-Architected Labs**, **Lenses** (Serverless, SaaS, Data Analytics...).
- **Trusted Advisor** and **Architecture Center** for reference diagrams.

## Cross-cutting rules of thumb

- **Decouple** components (SQS/SNS/EventBridge); avoid single points of failure.
- Prefer **managed / serverless** services over self-managed EC2.
- **Multi-AZ** for HA, **multi-Region** for DR; see [concepts/resilience](../../week-1-foundations-identity/concepts/resilience/README.md).
- **Encrypt** everything, **least privilege**, **log** everything.
