# AWS Organizations

**AWS Organizations** manages **multiple AWS accounts** centrally: **consolidated billing**, **account creation**, **policies** and **service integration**.

> Exam shortcut: "**multiple accounts**", "**block a Region / service for all accounts**", "**consolidated billing / volume discounts**" -> **Organizations** (+ **SCP**).

## Structure

- **Management account**: pays the bills, creates accounts and policies. **SCPs do not apply to it**.
- **Member accounts**: grouped in **Organizational Units (OUs)** (nested hierarchy under the **root**).
- Policies attach to the **root**, an **OU** or an **account** and are **inherited**.

## Policy types

| Policy | Purpose |
|---|---|
| **SCP** (Service Control Policy) | **Guardrail**: sets the **maximum permissions** for accounts. **Never grants** permissions, only filters. |
| **Tag policy** | Enforce **consistent tag keys/values** (cost allocation). |
| **Backup policy** | Central **AWS Backup** plans. |
| **AI services opt-out policy** | Control data use by AI services. |

### SCP rules
- Effective permission = **IAM policy ∩ SCP** (both must allow). Explicit **Deny** wins.
- Typical use: **deny Regions** (`aws:RequestedRegion`), **deny leaving the org**, **deny disabling CloudTrail/GuardDuty**, **deny root user actions**.
- Affects **all users and roles** of member accounts, **including root user** of the member account.
- Does **not** affect **service-linked roles** and the **management account**.

See also [IAM/03-permission-boundaries-scps.md](../IAM/03-permission-boundaries-scps.md).

## Benefits

- **Consolidated billing**: one bill, **volume discounts**, **shared Reserved Instances / Savings Plans** across accounts.
- **Account vending** via API/**Control Tower** (landing zone, guardrails).
- **Trusted access** integrations: **CloudTrail org trail**, **GuardDuty, Security Hub, Macie, Config, Firewall Manager, IAM Identity Center, RAM, Backup** with a **delegated administrator**.
- **Resource Access Manager (RAM)**: share subnets, Transit Gateway, etc. across accounts.

## Multi-account best practice

Separate accounts for **security/log archive**, **shared services/network**, **prod**, **dev/test**. Accounts are the strongest **blast-radius** and **billing** boundary.
