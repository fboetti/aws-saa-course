# IAM Policies

> **Step 2 of 13.** *What is each identity allowed to do?* Policies grant; the next two steps cover what **limits** them ([Boundaries and SCPs](03-permission-boundaries-scps.md)) and how AWS **combines** them ([Evaluation](04-policy-evaluation.md)).

A policy is a **JSON document** that defines permissions. It does nothing until attached to an identity or resource.

## Anatomy

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ReadReports",
      "Effect": "Allow",
      "Action": ["s3:GetObject", "s3:ListBucket"],
      "Resource": [
        "arn:aws:s3:::reports-bucket",
        "arn:aws:s3:::reports-bucket/*"
      ],
      "Condition": {
        "IpAddress": { "aws:SourceIp": "203.0.113.0/24" }
      }
    }
  ]
}
```

| Element | Meaning |
|---|---|
| `Version` | Always `2012-10-17` (the current language version; `2008-10-17` lacks policy variables) |
| `Statement` | One or more statements |
| `Sid` | Optional statement ID |
| `Effect` | `Allow` or `Deny` |
| `Principal` / `NotPrincipal` | Who — **only in resource-based policies** (and trust policies) |
| `Action` / `NotAction` | API operations (`service:Operation`, wildcards allowed) |
| `Resource` / `NotResource` | ARNs the action applies to |
| `Condition` | Extra requirements (IP, MFA, time, tags, org, region…) |

Notes:

- Bucket-level actions (`s3:ListBucket`) target the bucket ARN; object-level (`s3:GetObject`) target `bucket/*` — a classic mistake.
- Identity-based policies **omit** `Principal` (it is implied); resource-based policies **require** it.
- `NotAction` with `Allow` does **not** deny the rest — it allows everything *except* the listed actions.

## Principal: who the policy applies to

A **principal** is the entity making the request. The `Principal` element appears **only in resource-based policies**, including role trust policies. It says who the policy applies to.

```json
"Principal": { "AWS": "arn:aws:iam::111122223333:role/DevOps" }   // a role
"Principal": { "AWS": "arn:aws:iam::111122223333:user/lab-alice" }   // a user
"Principal": { "AWS": "arn:aws:iam::111122223333:root" }          // the whole account
"Principal": { "Service": "ec2.amazonaws.com" }                    // an AWS service
"Principal": { "Federated": "arn:aws:iam::123456789012:saml-provider/Okta" }  // a SAML IdP
"Principal": "*"                                                  // anyone (public)
```

- Can be: root user, IAM user, role / role session, federated user, AWS service, or an account (shorthand for "any principal in that account").
- **Cannot be an IAM group** (a group is not an identity).
- `arn:aws:iam::<account>:root` means the **whole account**, not just its root user.
- `"Principal": "*"` makes the resource public, so watch S3 Block Public Access.
- Identity-based policies have **no** `Principal`: it is implied (whoever the policy is attached to).

## ARNs (Amazon Resource Names)

An ARN identifies **one resource anywhere in AWS**. It is **globally unique**, not just unique within a region, because the partition, region and account are part of it:

```
arn:partition:service:region:account-id:resource
arn:aws:lambda:eu-north-1:123456789012:function:my-func
```

| Field | Meaning |
|---|---|
| **partition** | `aws`, `aws-cn` (China), `aws-us-gov` (GovCloud) |
| **service** | `s3`, `iam`, `ec2`, `lambda`… |
| **region** | Where the resource lives (empty for global services) |
| **account-id** | Owning account (empty for some services) |
| **resource** | `type/name`, `type:name` or just a name, depending on the service |

Two functions named `my-func` in different regions or accounts have **different ARNs**.

Some fields can be empty:

- **Global services have no region**: `arn:aws:iam::123456789012:role/MyRole`
- **S3 buckets have no region and no account**: `arn:aws:s3:::my-bucket` (bucket names are already globally unique within a partition)
- **AWS managed policies** use `aws` as the account: `arn:aws:iam::aws:policy/ReadOnlyAccess`

**Unique at a point in time, not forever.** Delete a resource and create a new one with the same name, and it gets the **same ARN**. Any policy naming that ARN now applies to the new resource. IAM users and roles also carry an internal **unique ID** (`AIDA…` for users, `AROA…` for roles) that **changes** when you recreate them. Trust and resource policies in other accounts store that ID, so recreating a role breaks them (the policy then shows the ID instead of the ARN) until you save the policy again.

## Policy types

| Type | Attached to | Grants? | Purpose |
|---|---|---|---|
| **Identity-based** | User, group, role | Yes | What the identity can do |
| **Resource-based** | Resource | Yes | Who can use the resource (incl. cross-account) |
| **Permission boundary** | User or role | No (limits) | Maximum an identity can get |
| **SCP** | Org / OU / account | No (limits) | Maximum for accounts in the org |
| **RCP** (resource control policy) | Org / OU / account | No (limits) | Maximum on resources in the org |
| **Session policy** | Passed on AssumeRole / federation | No (limits) | Narrows one session |
| **ACL** | Resource (S3, VPC NACL, WAF) | Yes (legacy) | Cross-account grants, not JSON policy |

### What is an SCP?

A **Service Control Policy (SCP)** is an **AWS Organizations** policy that sets the **maximum permissions** for the **member accounts** it is attached to. It is a guardrail: it **never grants** anything, it only defines what IAM policies in those accounts are *allowed* to grant.

```
effective permissions = what IAM policies allow  ∩  what the SCP allows
```

- Attach it to the organization **root**, an **OU** or a single **account**; it is inherited down the tree, and an action must be allowed at **every level**.
- Applies to **every principal** in the target accounts, **including each account's root user**.
- Does **not** apply to the **management account** or to **service-linked roles**.
- Typical uses: deny unapproved regions, block leaving the organization, stop CloudTrail/GuardDuty from being disabled.
- Even with an SCP "allow", the principal still needs an Allow in an identity-based or resource-based policy.

Full details and examples: [Permission Boundaries, SCPs and Session Policies](03-permission-boundaries-scps.md#service-control-policies-scps).

## Identity-based policies: AWS managed vs customer managed vs inline

Three ways to package the same JSON permissions. "Managed" means the policy is a **standalone object with its own ARN** that you attach to many identities; "inline" means it is **embedded** in a single identity.

| | AWS managed | Customer managed | Inline |
|---|---|---|---|
| Created and maintained by | **AWS** | **You** | You |
| ARN | `arn:aws:iam::aws:policy/Name` | `arn:aws:iam::<account-id>:policy/Name` | None (not a standalone object) |
| Editable by you | **No** (read-only) | Yes | Yes |
| Reusable across identities | Yes (all accounts) | Yes (within your account) | **No** — strictly 1:1 |
| Attach to | Users, groups, roles | Users, groups, roles | The one user, group or role it lives in |
| Versioning | AWS updates it centrally; you can't roll back | Up to **5 versions**, set default/rollback | **None** |
| Updates propagate to attached identities | Yes, automatically (AWS may add permissions for new services) | Yes, when you change the default version | n/a |
| Deleted when the identity is deleted? | No | No (must detach, then delete) | **Yes** |
| Size limit | 6,144 chars | 6,144 chars | User 2,048 / group 5,120 / role 10,240 (total across all inline policies of that identity) |
| Best for | Quick start, broad job functions | Least-privilege, org-specific permissions | A permission that must never be reused or detached by mistake |
| Examples | `AdministratorAccess`, `ReadOnlyAccess`, `PowerUserAccess` | `S3-ReportsBucket-ReadOnly` | A one-off exception on a single role |

### Example: identity-based policy

Attached to the **role/user/group** (here, a customer managed policy `S3-ReportsBucket-ReadOnly`). It says *what the identity can do*. There is **no `Principal`**: the principal is whoever the policy is attached to.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ReadReports",
      "Effect": "Allow",
      "Action": ["s3:GetObject", "s3:ListBucket"],
      "Resource": [
        "arn:aws:s3:::reports-bucket",
        "arn:aws:s3:::reports-bucket/*"
      ]
    }
  ]
}
```

Attach it to the `DevOps` role: anyone assuming `DevOps` can read `reports-bucket`. If the bucket is in the **same account**, this alone is enough.

### Which to pick

- **AWS managed** — fastest, covers common cases, but often broader than needed (e.g. `AmazonS3FullAccess` covers every bucket). Good starting point; tighten later with [Access Advisor / Access Analyzer](11-monitoring-auditing.md).
- **Customer managed** — the default choice for real workloads: scoped to your resources, reusable, versioned, auditable ("who uses this policy?" is one console click).
- **Inline** — only when you need a strict 1:1 link, so the policy can't be attached to anything else and disappears with the identity. Also what you get from `put-user-policy` / `put-role-policy`.

Note: "managed policy" in exam wording usually means both AWS managed and customer managed together; "inline" is the contrast.

### Job-function managed policies worth knowing

`AdministratorAccess`, `PowerUserAccess` (everything except IAM and Organizations), `ReadOnlyAccess`, `SecurityAudit`, `ViewOnlyAccess`, `DatabaseAdministrator`, `NetworkAdministrator`.

## Resource-based policies

Examples: S3 bucket policy, SQS/SNS queue-topic policy, KMS key policy, Lambda resource policy, ECR repository policy, Secrets Manager resource policy, **role trust policy**.

### Example: resource-based policy

An S3 **bucket policy** attached to `reports-bucket` (account `111122223333`). It says *who can use this resource*, so `Principal` is **required**. Here it lets a role from another account (`444455556666`) read the bucket:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowAnalystRoleFromOtherAccount",
      "Effect": "Allow",
      "Principal": { "AWS": "arn:aws:iam::444455556666:role/Analyst" },
      "Action": ["s3:GetObject", "s3:ListBucket"],
      "Resource": [
        "arn:aws:s3:::reports-bucket",
        "arn:aws:s3:::reports-bucket/*"
      ]
    }
  ]
}
```

Because this is **cross-account**, this is only half the story: the `Analyst` role in `444455556666` also needs an **identity-based policy** allowing the same S3 actions (like the example above). Both sides must allow.

### Identity-based vs resource-based at a glance

| | Identity-based | Resource-based |
|---|---|---|
| Attached to | User / group / role | The resource (bucket, queue, key…) |
| `Principal` element | Absent (implied) | **Required** |
| Answers | "What can this identity do?" | "Who can access this resource?" |
| Cross-account | Needs the resource side to allow too | Can grant directly, but the caller's side must allow too |

### Notes

- Can grant **cross-account** access directly.
- When a principal in the **same account** is named, identity *or* resource policy alone is enough.
- When **cross-account**, **both** sides must allow (caller's identity policy **and** the resource policy).
- KMS is special: the key policy is *required*; IAM policies only work if the key policy allows them (`kms:*` to the account root).

## Common condition keys

| Key | Use |
|---|---|
| `aws:SourceIp` | Restrict to CIDR ranges (public IPs only; not via VPC endpoints) |
| `aws:SourceVpc` / `aws:SourceVpce` | Restrict to a VPC / VPC endpoint |
| `aws:MultiFactorAuthPresent` | Require MFA |
| `aws:RequestedRegion` | Limit regions |
| `aws:PrincipalOrgID` | Allow anyone in the Organization |
| `aws:PrincipalTag/*`, `aws:ResourceTag/*`, `aws:RequestTag/*` | [ABAC](08-abac.md) |
| `aws:SecureTransport` | Force HTTPS |
| `aws:CurrentTime` | Time windows |
| `s3:x-amz-server-side-encryption` | Force encryption on upload |

Operators: `StringEquals`, `StringLike`, `ArnLike`, `IpAddress`, `NotIpAddress`, `Bool`, `DateGreaterThan`, `Null`, plus `ForAllValues` / `ForAnyValue` set modifiers.

## Policy variables

Policy variables are **placeholders** that AWS replaces with values from the request at evaluation time. `${aws:username}` becomes the name of the IAM user making the call, so **one policy behaves differently for each user**: write it once, attach it to a group, and every member gets access to their own slice.

```json
"Resource": "arn:aws:s3:::company-home/${aws:username}/*"
```

For `alice` this resolves to `arn:aws:s3:::company-home/alice/*`; for `bob`, to `arn:aws:s3:::company-home/bob/*`.

### When it is useful

Many identities need the same *shape* of access to *their own* part of a resource. Without variables you would need one policy per user and an edit every time someone joins.

- **Per-user S3 home folders** (the classic case): a private prefix per employee in one shared bucket.
- **Per-user DynamoDB items**: `${aws:userid}` or `${cognito-identity.amazonaws.com:sub}` in a `dynamodb:LeadingKeys` condition.
- **Self-service IAM**: users manage only their own MFA device or access keys, e.g. `arn:aws:iam::*:user/${aws:username}`.

### Example: S3 home folder policy

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ListOwnPrefix",
      "Effect": "Allow",
      "Action": "s3:ListBucket",
      "Resource": "arn:aws:s3:::company-home",
      "Condition": {
        "StringLike": { "s3:prefix": "${aws:username}/*" }
      }
    },
    {
      "Sid": "ReadWriteOwnObjects",
      "Effect": "Allow",
      "Action": ["s3:GetObject", "s3:PutObject"],
      "Resource": "arn:aws:s3:::company-home/${aws:username}/*"
    }
  ]
}
```

`s3:ListBucket` targets the **bucket** ARN, so the per-user restriction goes in an `s3:prefix` condition instead of `Resource`.

### Caveats

- Requires `"Version": "2012-10-17"`. With `2008-10-17` the variable is treated as literal text.
- `aws:username` is only set for **IAM users**. For roles use `${aws:userid}` or, with [ABAC](08-abac.md), `${aws:PrincipalTag/team}`.
- Variables only substitute values from the request. They do not grant anything by themselves.

## Limits worth remembering

- Managed policy size: **6,144** characters; inline: user **2,048**, group **5,120**, role **10,240** (total across the identity).
- Managed policies attached per identity: **10** by default (adjustable to 20).
- Trust policy size: 2,048 characters by default.

## Exam traps

- Policy **without** `Principal` in a bucket policy is invalid; with `Principal` in an identity policy is invalid.
- `"Principal": "*"` makes a resource public (watch S3 Block Public Access).
- Deleting a user deletes its inline policies but not managed ones (AWS or customer managed policies stay and can be re-attached).
- You can't edit an AWS managed policy; to change it, copy it into a customer managed policy.
- `Effect: Allow` + `NotResource` etc. often appears as a wrong answer choice for "least privilege".
