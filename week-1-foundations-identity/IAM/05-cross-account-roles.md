# Cross-Account Roles

> **Step 5 of 13.** Needs [Identities](01-identities.md) (roles, trust policy) and [Evaluation](04-policy-evaluation.md) (both sides must allow). [Federation](06-federation.md) reuses the same `AssumeRole` mechanics for external identities.

A **role in Account B (trusting)** that principals from **Account A (trusted)** can assume to get **temporary credentials** in B. No IAM user or keys are created in B.

```
Account A (trusted)                         Account B (trusting)
 user/role ── sts:AssumeRole ─────────────► role "ReadProd"
   needs identity policy allowing           ├─ trust policy: trusts Account A
   sts:AssumeRole on B's role ARN           └─ permission policy: what it can do
                         ◄── temporary credentials (AccessKeyId, Secret, SessionToken)
```

## Both sides must allow

| Side | What is needed |
|---|---|
| **Account B** (role owner) | **Trust policy** naming Account A (or a specific principal) + **permission policy** on the role |
| **Account A** (caller) | **Identity policy** allowing `sts:AssumeRole` on the role's ARN. Always required **cross-account**, even if the trust policy names the exact principal |

Same-account exception: if the trust policy names the **exact user/role ARN**, no identity policy is needed. If it names the account **`:root`**, the caller's identity policy must allow `sts:AssumeRole`.

Trust policy in Account B:

```json
{
  "Effect": "Allow",
  "Principal": { "AWS": "arn:aws:iam::111111111111:role/DevOps" },
  "Action": "sts:AssumeRole",
  "Condition": { "Bool": { "aws:MultiFactorAuthPresent": "true" } }
}
```

Permission in Account A:

```json
{
  "Effect": "Allow",
  "Action": "sts:AssumeRole",
  "Resource": "arn:aws:iam::222222222222:role/ReadProd"
}
```

CLI: a profile in `~/.aws/config` (the raw call is in [AWS STS](../API/02-sts.md#assumerole-in-detail)):

```ini
[profile prod]
role_arn = arn:aws:iam::222222222222:role/ReadProd
source_profile = default
```

Console: **Switch Role** (account ID + role name).

## Key behaviour

- Named principal in the trust policy = tighter (only that user/role).
- CloudTrail logs the call in **both** accounts; session name identifies who.

## Third parties: External ID

For SaaS vendors, add `sts:ExternalId` to the trust policy to prevent the **confused deputy** problem. The vendor passes your unique ID on every `AssumeRole`:

```json
"Condition": { "StringEquals": { "sts:ExternalId": "unique-customer-id" } }
```

## Cross-account role vs resource-based policy

| | Assume a role | Resource-based policy |
|---|---|---|
| Identity used | **Role's** (caller's own permissions dropped) | Caller keeps **own** identity |
| Works for | Any service/API | Only services with resource policies (S3, SQS, SNS, KMS, Lambda…) |
| Typical use | Admin/ops access, deployments, audits | Share one bucket/queue/key |

## Common uses

- Central **security/audit** account reading all member accounts
- **CI/CD** account deploying to dev/test/prod accounts
- **Organizations**: `OrganizationAccountAccessRole` (created in new member accounts; the management account assumes it)
- Third-party monitoring/backup vendors
- Centralized logging, networking or shared-services accounts

Related: [Identities](01-identities.md), [AWS STS](../API/02-sts.md), [Policy Evaluation](04-policy-evaluation.md), [Federation](06-federation.md).
