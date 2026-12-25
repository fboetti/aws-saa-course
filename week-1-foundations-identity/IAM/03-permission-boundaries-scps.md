# Permission Boundaries, SCPs and Session Policies

> **Step 3 of 13.** Needs [Policies](02-policies.md). These are the layers that *cap* permissions; [Policy Evaluation](04-policy-evaluation.md) shows how they combine with grants.

Three different guardrails that **limit** but never **grant**.

| | Permission boundary | SCP | Session policy |
|---|---|---|---|
| Scope | One IAM **user or role** | **Accounts / OUs** in an Organization | One **role session** or federated user |
| Set by | IAM admins in the account | Organization management account | Whoever calls AssumeRole / federation |
| Grants permissions? | No | No | No |
| Affects root user? | n/a | **Yes** (member accounts) | n/a |
| Affects management account? | n/a | **No** | n/a |
| Typical use | Delegate IAM admin safely | Account-wide guardrails (deny regions, services) | Per-session least privilege |

## Permission boundaries

A managed policy used as the **maximum** permissions for a user or role.

```
effective permissions = identity policy  ∩  boundary
```

Classic use case — **delegated administration**: let developers create roles/users, but only if the new identity has a boundary attached, so they can't escalate beyond it.

```json
{
  "Effect": "Allow",
  "Action": ["iam:CreateRole", "iam:AttachRolePolicy"],
  "Resource": "*",
  "Condition": {
    "StringEquals": {
      "iam:PermissionsBoundary": "arn:aws:iam::123456789012:policy/DevBoundary"
    }
  }
}
```

- Supported on **users and roles**, **not groups**.
- A boundary alone gives nothing.

## Service Control Policies (SCPs)

Part of **AWS Organizations**; apply to every principal in the target accounts (including each account's root).

- Attached and inherited along the [organization tree](../Organizations/README.md#structure).
- An action is allowed only if **every level** (root → OU → account) allows it.
- Default `FullAWSAccess` SCP is attached; remove it and you must allow explicitly (**allow-list**), or leave it and add **Deny** statements (**deny-list**, the common approach).
- **Do not** affect the management account or **[service-linked roles](01-identities.md#role-flavours)** (so a guardrail can't break the service itself). They **do** apply to **service roles** you create and pass to a service, e.g. a Lambda execution role.
- Require "All features" mode of Organizations.

Typical SCPs:

- Deny leaving the organization
- Deny all actions outside approved regions (`aws:RequestedRegion`)
- Deny disabling CloudTrail / GuardDuty
- Deny root user actions ([JSON](09-root-user.md#scp-that-blocks-the-root-user-in-member-accounts))
- Require encryption or specific instance types

```json
{
  "Effect": "Deny",
  "NotAction": ["iam:*", "organizations:*", "support:*"],
  "Resource": "*",
  "Condition": { "StringNotEquals": { "aws:RequestedRegion": ["eu-west-1", "eu-central-1"] } }
}
```

## Resource Control Policies (RCPs)

Org-level guardrail on **resources** (e.g. S3, KMS, STS, SQS, Secrets Manager): cap what external principals can do to your resources, regardless of resource policies. Think "SCP for resources".

## Session policies

Passed as a parameter on `AssumeRole`, `AssumeRoleWithSAML`, `GetFederationToken` or the console federation URL. The session gets the **intersection** of the role's policies and the session policy.

## Putting it together

```
Org SCP        ──┐
Permission     ──┼─►  intersect  ─► what the identity can possibly do
 boundary        │                   (still needs an Allow in an identity/resource policy)
Session policy ──┘
```
