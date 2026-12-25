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
| 10 | [MFA, Passwords and Credentials](10-mfa-passwords-credentials.md) | MFA types, password policy, what to use instead of access keys (keys and STS have [their own notes](../API/README.md)) |
| **D. Operating it well** | | |
| 11 | [Monitoring and Auditing](11-monitoring-auditing.md) | Credential report, Access Advisor, Access Analyzer, CloudTrail, simulator |
| 12 | [Least Privilege](12-least-privilege.md) | Putting it all together: tools, JEA/JIT, adaptive access |
| **E. Revision** | | |
| 13 | [Exam Info and Tips](13-exam-tips.md) | Scenario → answer sheet, where the numbers live, wrong-answer patterns |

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

Every policy type, and whether it grants or limits: [Policies](02-policies.md#policy-types).

## Users vs Roles — the Core Decision

| | IAM user | IAM role |
|---|---|---|
| Credentials | Long-term (password, access keys) | **Temporary** ([STS](../API/02-sts.md#duration-limits-memorize-the-odd-ones)) |
| Belongs to | One person/app | Anyone/anything who assumes it |
| Typical use | Legacy / break-glass; humans should use Identity Center | EC2, Lambda, ECS, cross-account, federation |
| Exam preference | Avoid | **Preferred** |

## Exam Info (SAA-C03)

IAM is part of **Domain 1: Design Secure Architectures** (30 % of the exam) and is touched by almost every other domain. Scenarios: [Exam Info and Tips](13-exam-tips.md).
