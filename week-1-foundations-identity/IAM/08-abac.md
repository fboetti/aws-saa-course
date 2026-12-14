# ABAC — Attribute-Based Access Control

> **Step 8 of 13.** Needs [Policies](02-policies.md) (conditions) and [Federation](06-federation.md) (session tags).

Authorize based on **tags** (attributes) instead of enumerating resources per identity.

| | RBAC (classic IAM) | ABAC |
|---|---|---|
| Model | Policy per job function | Policy per **attribute match** |
| New project/resource | Edit or add policies | **Just tag** the resource and principal |
| Policy count | Grows with resources | Small, stable |
| Risk | Policy sprawl | Tag governance (who may set tags?) |

## What is a tag?

A **tag** is a simple **key-value label** (`Key=Value`) you attach to AWS resources and to IAM principals (users, roles). Tags are free-form metadata: AWS doesn't interpret them, but IAM policies can use them to make allow/deny decisions.

Concrete examples:

| Attached to | Tag | Meaning |
|---|---|---|
| EC2 instance | `Project=Blue` | Belongs to the Blue project |
| EC2 instance | `Environment=Prod` | Production workload |
| S3 bucket | `Department=Finance` | Owned by Finance |
| RDS database | `CostCenter=1234` | Billed to cost center 1234 |
| IAM user `alice` | `Project=Blue` | Alice works on Blue |
| IAM role `DevRole` | `Team=Backend` | Role used by the backend team |
| IAM Identity Center user (from IdP) | `Department=HR` | Passed as a session/principal tag |

Rules of thumb:
- Max **50 tags** per resource; keys are **case-sensitive** (`project` ≠ `Project`).
- Tags starting with `aws:` are reserved for AWS (e.g. `aws:createdBy`).
- Tags are **not secret**: never put sensitive data in them.
- Don't confuse with **cost allocation tags** (same mechanism, used for billing reports, no permission effect on their own).

## Advantages of ABAC

1. **Scales without policy changes**: new project "Green"? Tag the new resources and users `Project=Green`. The existing policy already covers it.
2. **Few, stable policies**: one policy replaces N per-team policies (avoids the 10 managed policies per user / 6,144 character policy size limits).
3. **Least privilege by default**: each person only touches resources matching their own attributes.
4. **Easy onboarding/offboarding**: moving someone to another team = change their tag, no policy edits.
5. **Fits federation**: corporate attributes (department, cost center) flow in from the IdP as session tags, so no AWS-side user management.
6. **Better auditing and cost tracking**: the same tags drive cost allocation and resource inventory.

### Example: RBAC vs ABAC at scale

- **RBAC**: 3 projects → 3 policies (`BlueDevPolicy`, `GreenDevPolicy`, `RedDevPolicy`), each listing explicit ARNs. Project 4 → write a 4th policy and attach it.
- **ABAC**: 1 policy using `${aws:PrincipalTag/Project}`. Project 4 → tag users and instances `Project=Purple`. Done.

## How it works

Match a tag on the **principal** with a tag on the **resource**:

```json
{
  "Effect": "Allow",
  "Action": ["ec2:StartInstances", "ec2:StopInstances"],
  "Resource": "arn:aws:ec2:*:*:instance/*",
  "Condition": {
    "StringEquals": { "aws:ResourceTag/Project": "${aws:PrincipalTag/Project}" }
  }
}
```

A user tagged `Project=Blue` can only start/stop instances tagged `Project=Blue`.

## Tag condition keys

| Key | Refers to |
|---|---|
| `aws:PrincipalTag/key` | Tag on the user/role making the call |
| `aws:ResourceTag/key` or `ec2:ResourceTag/key` | Tag on the target resource |
| `aws:RequestTag/key` | Tag passed in the create/tag request |
| `aws:TagKeys` | Which tag keys are in the request |

## Session tags and federation

- Pass **session tags** on `AssumeRole`/SAML/OIDC so corporate attributes (department, cost-center) become principal tags.
- IAM Identity Center can pass IdP attributes as principal tags (ABAC for workforce).

## Governance

- Restrict who can add/modify tags (`ec2:CreateTags`, `iam:TagUser`…), otherwise users can tag themselves into access.
- Use **tag policies** (Organizations) to standardise keys/values.
- Not every service/action supports tag-based authorization; check the service's "Actions, resources and condition keys" docs.

## More policy examples

**Deny tag tampering** (users can't change the tag that grants them access):

```json
{
  "Effect": "Deny",
  "Action": ["ec2:CreateTags", "ec2:DeleteTags"],
  "Resource": "arn:aws:ec2:*:*:instance/*",
  "Condition": {
    "ForAllValues:StringEquals": { "aws:TagKeys": ["Project"] }
  }
}
```

**Force new resources to carry the creator's project tag**:

```json
{
  "Effect": "Allow",
  "Action": "ec2:RunInstances",
  "Resource": "arn:aws:ec2:*:*:instance/*",
  "Condition": {
    "StringEquals": { "aws:RequestTag/Project": "${aws:PrincipalTag/Project}" }
  }
}
```

**Prod-only access for tagged admins**:

```json
"Condition": { "StringEquals": { "aws:ResourceTag/Environment": "Prod",
                                  "aws:PrincipalTag/Role": "Admin" } }
```

## Exam hints

- "Scale permissions as projects/teams grow without editing policies" → **ABAC**.
- "Fewer policies, tag-based" → ABAC; "job function" → RBAC.
- "Least operational overhead as the number of resources/projects grows" → ABAC.
- "Users must only access resources of their own department/project" → ABAC with `aws:PrincipalTag` = `aws:ResourceTag`.
- "Corporate IdP attributes should control access in AWS" → **session tags** (SAML/OIDC) or IAM Identity Center attributes for access control.
- "Prevent users from granting themselves access by changing tags" → restrict `CreateTags`/`TagUser`, or Deny on `aws:TagKeys`.
- "Enforce consistent tag keys/values across accounts" → **Organizations tag policies** (they standardise tags; they do NOT grant/deny access).
- "Enforce that resources are created with a tag" → `aws:RequestTag` / `aws:TagKeys` conditions in an IAM policy or SCP (tag policies alone don't block creation unless enforcement is enabled for that resource type).

### Typical exam scenarios

1. *A company has 100 developers on 20 projects. Each developer may only manage EC2 instances of their own project. New projects start monthly. Which solution has the least admin effort?*
   → Tag users and instances with `Project`, one IAM policy comparing `aws:PrincipalTag/Project` to `aws:ResourceTag/Project`. (Wrong answers: one policy per project; one group per project with explicit ARNs.)

2. *Employees authenticate via corporate SAML IdP and their department must determine S3 access.*
   → Pass `Department` as a **session tag** in the SAML assertion and use `aws:PrincipalTag/Department` in the policy.

3. *Developers can tag instances and are gaining access to other teams' resources by editing tags. How to fix?*
   → Limit tagging permissions (Deny `ec2:CreateTags`/`DeleteTags` on the access-controlling tag key, or require tag changes via a privileged role).

4. *Auditors need to ensure every resource has a `CostCenter` tag with an allowed value.*
   → **Tag policies** (+ AWS Config `required-tags` rule for compliance reporting).

### Common traps

- ABAC is **not** supported by every service/action; for those you still need resource-based ARNs.
- `aws:ResourceTag` doesn't work on `Create*` actions (the resource doesn't exist yet): use `aws:RequestTag`.
- Tag policies ≠ IAM policies: they don't grant or deny API calls.
- Tag keys/values are case-sensitive; `Project=blue` won't match `Project=Blue`.
