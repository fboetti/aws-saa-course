# AWS Firewall Manager

> **Week 2 · step 4 of 18.** Needs [WAF](../WAF/README.md), [Shield](../Shield/README.md), [security groups](../VPC/06-security-groups.md) and [Organizations](../../week-1-foundations-identity/Organizations/README.md). It is not a firewall: it **manages** the others. Next: [KMS](../KMS/README.md).

**AWS Firewall Manager** **centrally configures firewall rules across every account in an AWS Organization**. You define a **policy once**; it is applied to existing and **newly created** resources and accounts.

> Exam shortcut: "**centrally manage WAF / security group / Shield / Network Firewall rules across multiple accounts**" / "**enforce on every new resource automatically**" → **Firewall Manager**.

## Policy types

| Policy type | Manages | Applies to |
|---|---|---|
| **AWS WAF** | Web ACLs and rule groups | ALB, API Gateway, CloudFront, AppSync, Cognito user pools |
| **Shield Advanced** | DDoS protection | ALB, CLB, NLB, CloudFront, Elastic IPs, Route 53 hosted zones |
| **Security groups** | Common, content-audit and usage-audit policies | EC2 instances, ENIs, load balancers |
| **Network Firewall** | Firewall endpoints and rule groups | VPCs |
| **Route 53 Resolver DNS Firewall** | DNS filtering rule groups | VPCs |
| **Network ACLs** | Common NACL rules | Subnets |
| **Third-party firewalls** | Palo Alto, Fortigate… (Marketplace) | VPCs |

Security group policies:

| Type | Purpose |
|---|---|
| **Common** | Apply the same SGs to many resources |
| **Content audit** | Flag overly permissive rules (e.g. `0.0.0.0/0` on 22), optionally auto-remove |
| **Usage audit** | Find unused or redundant SGs |

## How it works

1. **Organizations** with **all features**.
2. A **Firewall Manager administrator account** (delegated from the management account).
3. **AWS Config** enabled in every member account and Region in scope (Firewall Manager tracks resources through it).
4. Create a policy: type, **scope** (accounts, **OUs**, resource types, **tags**) and rules.
5. Firewall Manager applies it, **covers new accounts and resources automatically**, reports non-compliance and can **auto-remediate**.

- In WAF policies, Firewall Manager rule groups run **first and last**; accounts add their own rules in between.
- Findings go to **Security Hub** ([step 14](../SecurityHub/README.md)); SNS notifications for attacks and non-compliance.
- Regional (CloudFront policies in us-east-1). Pricing: **per policy per Region per month** + the underlying services.

## Exam tips

- **Multi-account** firewall governance → Firewall Manager; **one account** → use WAF/Shield directly.
- Prerequisites: **Organizations + admin account + AWS Config**.
- **SCPs** restrict **API permissions**; Firewall Manager manages **firewall rules**. Different tools.
- It **doesn't filter traffic itself**: WAF, Shield, Network Firewall and SGs do.

**Practice:** [week 2 exercises, Lab 2](../exercises.md#lab-2--shield-and-firewall-manager-on-paper-shield-firewall-manager).
