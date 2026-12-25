# AWS Organizations

**AWS Organizations** manages **multiple AWS accounts** centrally: **consolidated billing**, **account creation**, **policies** and **service integration**.

## Structure

- **Management account**: pays the bills, creates accounts and policies.
- **Member accounts**: grouped in **Organizational Units (OUs)** (nested hierarchy under the **root**).
- Policies attach to the **root**, an **OU** or an **account** and are **inherited**.

## Policy types

| Policy | Purpose |
|---|---|
| **SCP** (Service Control Policy) | **Guardrail** on what member accounts can do: rules, examples and exceptions in [Permission Boundaries, SCPs and Session Policies](../IAM/03-permission-boundaries-scps.md#service-control-policies-scps). |
| **Tag policy** | Enforce **consistent tag keys/values** (cost allocation). |
| **Backup policy** | Central **AWS Backup** plans. |
| **AI services opt-out policy** | Control data use by AI services. |

## Benefits

- **Consolidated billing**: one bill, **volume discounts**, **shared Reserved Instances / Savings Plans** across accounts.
- **Account vending** via API/**Control Tower** (landing zone, guardrails).
- **Trusted access** integrations: **CloudTrail org trail**, **GuardDuty, Security Hub, Macie, Config, Firewall Manager, IAM Identity Center, RAM, Backup** with a **delegated administrator**.
- **Resource Access Manager (RAM)**: share subnets, Transit Gateway, etc. across accounts.

## Multi-account best practice

Separate accounts for **security/log archive**, **shared services/network**, **prod**, **dev/test**. Accounts are the strongest **blast-radius** and **billing** boundary.
