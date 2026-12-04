# AWS Firewall Manager

**AWS Firewall Manager** is a **security management service** to **centrally configure and manage firewall rules** across **all accounts and resources** in an **AWS Organization**. You define a **policy once** and it is **automatically applied** to existing and **newly created** resources.

> Exam shortcut: "**centrally manage WAF / security group / Shield / Network Firewall rules across multiple accounts**" / "**enforce on every new resource automatically**" -> **Firewall Manager**. It is **not** a firewall itself: it **manages** other services.

## What it manages (policy types)

| Policy type | Manages | Applies to |
|---|---|---|
| **AWS WAF** / **WAF Classic** | **Web ACLs** and rule groups | **ALB, API Gateway, CloudFront**, AppSync, Cognito user pools |
| **AWS Shield Advanced** | **DDoS protection** (and automatic response) | ALB, CLB, NLB, **CloudFront, Elastic IPs, Route 53** hosted zones |
| **Security groups** | **Common**, **audit** and **content/usage** security group policies | **EC2 instances, ENIs**, ALB/CLB, VPCs |
| **AWS Network Firewall** | **Firewall endpoints** and rule groups in VPCs | **VPCs** |
| **Route 53 Resolver DNS Firewall** | **DNS filtering** rule groups | **VPCs** |
| **Third-party firewalls** | **Palo Alto**, **Fortigate**, etc. via Marketplace | VPCs |
| **Network ACLs** | Common NACL rules across VPC subnets | VPC subnets |

## How it works

1. **AWS Organizations** with **all features** enabled.
2. Designate a **Firewall Manager administrator account** (**delegated** from the management account).
3. Enable **AWS Config** in every member account and Region (Firewall Manager relies on it to **track resources**).
4. Create a **policy**: choose type, **scope** (accounts, **OUs**, resource types, **tags**), and rules.
5. Firewall Manager **applies** the policy to **in-scope resources**, **automatically covers new accounts and resources**, and reports **non-compliance**.

## Key features

- **Central policies** across accounts and Regions.
- **Automatic enforcement** on new resources and **new accounts** joining the organization.
- **Scope control**: include/exclude **accounts, OUs, resource tags, resource types**.
- **Auto remediation** (optional): **fix** non-compliant resources (for example **create/associate** the WAF web ACL, or **remove** security group rules that violate the policy).
- **Compliance dashboard** (**per account, per resource**), findings sent to **Security Hub**, **SNS** notifications for **attacks** and non-compliance.
- **Rule ordering** in WAF policies: Firewall Manager rule groups run **first and last**, accounts can add their **own rules in between**.
- **Regional** (except **CloudFront** WAF policies, managed in **us-east-1**).

## Security group policy types

| Type | Purpose |
|---|---|
| **Common** | Apply the **same security groups** to many resources |
| **Content audit** | **Audit** rules: flag security groups with **overly permissive** rules (for example 0.0.0.0/0), optionally **auto-remove** |
| **Usage audit** | Find **unused or redundant** security groups, clean them up |

## Requirements and prerequisites

- **AWS Organizations** (all features), not for standalone accounts.
- **AWS Config** enabled in **all** member accounts and Regions in scope.
- A **Firewall Manager admin account**.
- Shield Advanced policies need a **Shield Advanced subscription** in the accounts.

## Pricing

- **Per policy, per Region, per month** (flat fee), plus the cost of the **underlying services** (WAF, Shield Advanced, Network Firewall, Config).

## CLI commands

```bash
# Set the administrator account (run from the Organizations management account)
aws fms associate-admin-account --admin-account <account-id>

# List / inspect policies
aws fms list-policies
aws fms get-policy --policy-id <id>

# Create or update a policy
aws fms put-policy --cli-input-json file://policy.json

# Compliance
aws fms list-compliance-status --policy-id <id>
aws fms get-compliance-detail --policy-id <id> --member-account <account-id>

# Delete a policy (optionally clean up resources)
aws fms delete-policy --policy-id <id> --delete-all-policy-resources
```

## Firewall Manager vs related services

| Service | Role |
|---|---|
| **Firewall Manager** | **Central management** of firewall policies across an **Organization** |
| **AWS WAF** | **Layer 7** web firewall (rules, web ACLs) |
| **AWS Shield** | **DDoS** protection (Standard free, Advanced paid) |
| **Network Firewall** | **VPC network** firewall (L3 to L7, stateful inspection) |
| **Security groups / NACLs** | **Instance / subnet** level virtual firewalls |
| **AWS Organizations SCPs** | **Permission guardrails** on API actions, **not** network/web rules |
| **AWS Config** | **Records and checks** configuration (**required** by Firewall Manager) |
| **Security Hub** | **Aggregates** findings (receives Firewall Manager findings) |

## Quick reference (exam)

- Firewall Manager = **central governance** of **WAF, Shield Advanced, security groups, Network Firewall, DNS Firewall** across **all accounts** in an **Organization**.
- Needs **Organizations** + a **delegated Firewall Manager admin** + **AWS Config**.
- **Automatically applies** policies to **new resources and accounts** and can **auto-remediate** non-compliant ones.
- Use **tags / OUs** to **scope** policies.
- It **does not filter traffic itself**: the actual protection comes from **WAF / Shield / Network Firewall / security groups**.
- Need to protect **one account** only -> use **WAF / Shield** directly, **Firewall Manager** is for **multi-account** governance.
- **SCPs** restrict **API permissions**, **Firewall Manager** manages **firewall rules**.
