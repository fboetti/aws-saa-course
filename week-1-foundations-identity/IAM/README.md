# AWS IAM — Theoretical Overview

Notes on **AWS Identity and Access Management (IAM)**, the service that decides **who** can do **what** on **which** resource. Follows the IAM section of the [freeCodeCamp AWS SAA course](https://www.youtube.com/watch?v=c3Cn4xYfxJY&t=63222s) (section starts around **17:33:42**), refined for the **SAA-C03** exam.

## Study path

Read in this order: each note builds on the previous ones. The steps are grouped into five stages.

| # | Note | Question it answers |
|---|---|---|
| **A. Core model: who, what, how AWS decides** | | |
| 1 | [Identities: Root, Users, Groups, Roles](01-identities.md) | Who can exist in an account? Trust policies, service roles, instance profiles |
| 2 | [Policies](02-policies.md) | What can they do? JSON anatomy, ARNs, policy types, managed vs inline, conditions |
| 3 | [Permission Boundaries, SCPs, Session Policies](03-permission-boundaries-scps.md) | What *caps* permissions? Guardrails that limit but never grant |
| 4 | [Policy Evaluation Logic](04-policy-evaluation.md) | How does AWS combine all of it into allow/deny? |
| **B. Access beyond one account and one user** | | |
| 5 | [Cross-Account Roles](05-cross-account-roles.md) | How does another account get in? Trust + permission, External ID, role vs resource policy |
| 6 | [Identity Federation](06-federation.md) | How do external identities (SAML, OIDC, Cognito) get temporary credentials? |
| 7 | [IAM Identity Center](07-identity-center.md) | How do employees sign in once to many accounts? |
| 8 | [ABAC and Tags](08-abac.md) | How do I scale permissions with tags instead of policy sprawl? |
| **C. Securing credentials** | | |
| 9 | [Root User](09-root-user.md) | Root-only tasks, hardening, compromise response |
| 10 | [MFA, Passwords and Credentials](10-mfa-passwords-credentials.md) | MFA types, password policy, credential lifecycle (keys and STS have [their own notes](../API/README.md)) |
| **D. Operating it well** | | |
| 11 | [Monitoring and Auditing](11-monitoring-auditing.md) | Credential report, Access Advisor, Access Analyzer, CloudTrail, simulator |
| 12 | [Least Privilege](12-least-privilege.md) | Putting it all together: tools, JEA/JIT, adaptive access |
| **E. Revision** | | |
| 13 | [Exam Info and Tips](13-exam-tips.md) | Scenario → answer sheet, numbers to memorise, wrong-answer patterns |

Related notes elsewhere: [AWS STS](../API/02-sts.md), [Access Keys](../API/01-access-keys.md), [SigV4](../API/03-sigv4.md), [Organizations](../Organizations/README.md).

**Practice:** hands-on labs for every step are in [Exercises](exercises.md).

**Short on time?** Steps 1, 2, 4, 5 and 13 cover the most-tested material.

## What is IAM?

IAM is the **authentication and authorization** layer of every AWS account:

- **Authentication** — *who are you?* (password + MFA, access keys, temporary STS credentials)
- **Authorization** — *what may you do?* (policies attached to identities, resources, organizations)

Key properties:

- **Global service** — IAM is not tied to a region; users, groups, roles and policies exist account-wide and are replicated everywhere.
- **Free** — there is no charge for IAM itself (you pay for what the identities use).
- **Default deny** — a new identity can do nothing until a policy allows it.
- **Eventually consistent** — a change can take a few seconds to propagate; do not put IAM writes in a hot path.
- **Every request is checked** — console, CLI, SDK and service-to-service calls all go through IAM.

## The Building Blocks

```
AWS account
├── Root user                  all-powerful, email + password, lock it away
├── IAM users                  long-lived person/app identity (password and/or access keys)
│    └── IAM groups            collection of users; policies attach here (groups cannot nest)
├── IAM roles                  assumed identity with temporary credentials (no password/keys)
│    ├── trust policy          WHO may assume the role
│    └── permission policies   WHAT the role may do
└── IAM policies               JSON documents: Effect / Action / Resource / Condition
```

| Concept | One-liner |
|---|---|
| **Principal** | The entity making the request: root, user, role session, federated user, AWS service |
| **Identity-based policy** | Attached to a user/group/role: "this identity can do X" |
| **Resource-based policy** | Attached to a resource (S3 bucket, SQS queue, KMS key, role trust policy): "these principals can do X to me" |
| **Permission boundary** | Maximum permissions an identity may ever have (never grants by itself) |
| **SCP** | Organization-level maximum permissions for member accounts (never grants by itself) |
| **Session policy** | Inline filter passed when assuming a role/federating; narrows the session |
| **ARN** | `arn:partition:service:region:account-id:resource` — how policies name resources; globally unique ([details](02-policies.md#arns-amazon-resource-names)) |

## Users vs Roles — the Core Decision

| | IAM user | IAM role |
|---|---|---|
| Credentials | Long-term (password, access keys) | **Temporary** (STS, 15 min – 12 h) |
| Belongs to | One person/app | Anyone/anything who assumes it |
| Typical use | Legacy / break-glass; humans should use Identity Center | EC2, Lambda, ECS, cross-account, federation |
| Exam preference | Avoid | **Preferred** |

> Exam rule of thumb: **"application on AWS needs access" → role; "other account needs access" → role; "employees sign in with corporate directory" → federation / IAM Identity Center; never embed access keys.**

## How a Request Is Authorized (short version)

1. Default is **deny**.
2. Any **explicit Deny** in any applicable policy → denied. Final.
3. Otherwise an **Allow** must exist in the identity-based or resource-based policy (same account) — and must **not** be blocked by an SCP, permission boundary or session policy.
4. No allow found → implicit deny.

Details and the cross-account variant: [Policy Evaluation Logic](04-policy-evaluation.md).

## Security Best Practices (also exam answers)

- **Lock down the root user**: strong password, **MFA**, no access keys, use only for the few root-only tasks.
- **Grant least privilege**; start from AWS managed policies, tighten with Access Analyzer / Access Advisor.
- **Use groups** to assign permissions to users; use **roles** for workloads and cross-account access.
- **Use temporary credentials** (roles, Identity Center) instead of long-term access keys.
- **Enable MFA** for all humans, especially privileged ones.
- **Rotate** credentials and **remove unused** users, keys and roles.
- Use **conditions** (`aws:SourceIp`, `aws:MultiFactorAuthPresent`, `aws:PrincipalOrgID`, …) to tighten policies.
- Use **SCPs** and **permission boundaries** as guardrails, **CloudTrail** for an audit trail.

## Exam Info (SAA-C03)

IAM is part of **Domain 1: Design Secure Architectures** (30 % of the exam) and is touched by almost every other domain.

Most-tested ideas:

- Roles over access keys (EC2 instance profile, Lambda execution role, cross-account `AssumeRole`).
- **Explicit deny always wins**; SCPs and boundaries only *limit*, never *grant*.
- Resource-based policies allow **cross-account** access without assuming a role.
- Root user: MFA, no keys, root-only tasks.
- IAM Identity Center for multi-account workforce access; Cognito is for *application customers*, not employees.
- Credential report (account-wide, CSV) vs Access Advisor (per-identity, last-accessed) vs Access Analyzer (external access findings).

More: [Exam Info and Tips](13-exam-tips.md).
