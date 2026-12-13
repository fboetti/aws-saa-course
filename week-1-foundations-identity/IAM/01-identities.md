# IAM Identities: Root, Users, Groups and Roles

> **Step 1 of 13.** *Who can exist in an account?* Next you learn what each identity is allowed to do: [Policies](02-policies.md).

## Root user

Created with the account; signs in with **email + password** and has **unrestricted access that IAM policies cannot limit** (an SCP can restrict the root of a *member* account). Use it only for the few root-only tasks, protect it with MFA, and never create access keys for it.

Everything else (root-only task list, hardening, compromise response) is in **[Root User](09-root-user.md)**.

## IAM users

An identity for **one person or application** with long-term credentials.

| Credential | Use |
|---|---|
| Console password | Sign in to the Management Console |
| Access keys (`AKIA…`) | CLI / SDK / API (max **2** per user) |
| MFA device | Second factor |
| SSH public keys / Git credentials | CodeCommit |

- Start with **no permissions** (implicit deny).
- Up to **5,000 users** per account (quota); **10 groups** per user.
- Prefer federation / Identity Center for humans; keep IAM users for edge cases (break-glass admin, third-party tools that cannot assume roles).

## IAM groups

A **collection of users** to attach permissions to in bulk.

- A group is **not an identity** — it cannot be a `Principal` in a policy and cannot be assumed.
- **No nesting** (groups cannot contain groups).
- A user can belong to **several** groups (up to 10); permissions are the **union**.
- Users need not belong to any group.
- Default quota: 300 groups per account.

### What you can attach to a group

- **Policies only** (AWS-managed, customer-managed, or inline). **Roles cannot be attached to a group**: roles are *assumed*, not attached.
- To let a group's members use a role, attach a policy to the group allowing `sts:AssumeRole` on that role's ARN. The role's trust policy must also trust the account or those users.
- Exam trap: "give a group access to a role" → group policy granting `sts:AssumeRole`, not attaching the role.

## IAM roles

An identity with **permissions but no long-term credentials**. Anyone/anything trusted can **assume** it and receives **temporary credentials** from STS.

Two policy types make a role work:

| Policy | Question it answers |
|---|---|
| **Trust policy** (a resource-based policy on the role) | *Who* may assume this role? |
| **Permissions policy** | *What* may the role do once assumed? |

Example trust policy letting EC2 assume the role:

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": { "Service": "ec2.amazonaws.com" },
    "Action": "sts:AssumeRole"
  }]
}
```

### Who can assume a role

- AWS services (EC2, Lambda, ECS tasks, …) — **service roles**
- IAM users/roles in the **same** account
- Principals from **another** account (cross-account)
- Federated users (SAML 2.0, OIDC / web identity)

### Role flavours

| Type | Notes |
|---|---|
| **Service role** | Role a service assumes on your behalf (Lambda execution role, CodePipeline role) |
| **Service-linked role** | Predefined by the service, trust policy fixed, you can't edit permissions (e.g. `AWSServiceRoleForElasticLoadBalancing`); deleted via the service |
| **Instance profile** | Container that passes a role to an EC2 instance; console creates it automatically, CLI/CFN need it explicit |
| **Cross-account role** | Trust policy names the other account; both sides need permission |
| **Federated role** | Trust names a SAML/OIDC provider |

> "Flavours" = kinds/variants of the same IAM role construct, not separate resource types. They're different angles and can overlap (e.g. a service role attached to an EC2 instance via an instance profile). Exam tip: identify the flavour from the scenario to pick the right trust policy and who manages the permissions.

### Assuming a role

- API: `sts:AssumeRole` (also `AssumeRoleWithSAML`, `AssumeRoleWithWebIdentity`).
- Returns `AccessKeyId`, `SecretAccessKey`, `SessionToken` valid **15 min – 12 h** (default 1 h; role-chaining capped at **1 h**).
- When you assume a role you **give up** your original permissions for that session and get the role's.
- Details: [AWS STS](../API/02-sts.md).

### EC2 and instance profiles

```
EC2 instance → instance profile → IAM role → temporary creds via IMDS (169.254.169.254)
```

- One role per instance profile; the credentials are rotated automatically.
- Use **IMDSv2** (session-token based) to blunt SSRF attacks.
- Never store access keys on the instance.

## Cross-account access

Two ways: **assume a role** in the other account, or use a **resource-based policy** (the caller keeps its own identity). Comparison and examples: [Cross-Account Roles](05-cross-account-roles.md).

## Exam traps

- Groups can't be nested and can't be principals.
- Roles don't have passwords or permanent keys.
- "Application on EC2 needs S3 access" → **instance profile role**, not keys.
- Service-linked roles can't be edited; you only delete them when the service no longer uses them.
