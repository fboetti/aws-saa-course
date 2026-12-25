# Policy Evaluation Logic

> **Step 4 of 13.** The capstone of the core: puts [Policies](02-policies.md) and [Boundaries/SCPs](03-permission-boundaries-scps.md) together to decide allow vs deny.

How AWS decides whether a request is allowed.

## The three rules

1. **Default deny** — everything is denied unless allowed.
2. **Explicit deny beats everything** — one matching `Deny` in any applicable policy ends the evaluation.
3. **Allow needs to survive every limiting layer** — SCP, permission boundary, session policy.

## Evaluation order (same account)

```
Request
  │
  ├─ Any explicit Deny (identity, resource, boundary, SCP, session)?  ──► DENY
  │
  ├─ Organization SCP / RCP allows the action?   no ──► DENY
  │
  ├─ Resource-based policy allows the principal and identity don't? yes ──► ALLOW   (same-account only*)
  │
  ├─ Permission boundary allows?   (if set)      no ──► DENY
  │
  ├─ Session policy allows?        (if set)      no ──► DENY
  │
  ├─ Identity-based policy allows?               yes ──► ALLOW
  │
  └─ otherwise                                       ──► DENY (implicit)
```

\* A resource-based policy that names an **IAM user ARN** directly allows that user even through a boundary; one that names a role/session or the account root still needs an identity-based allow in the usual case. Do not memorise the corner cases for SAA — the ordering above is enough.

How the limiting layers intersect: [schema in step 3](03-permission-boundaries-scps.md#putting-it-together).

## Cross-account

Both accounts must agree. For a direct call from Account A to a resource in Account B, A's identity policy allows **and** B's resource policy allows A. For assuming a role in B, see [Cross-Account Roles](05-cross-account-roles.md).

## Worked examples

| Policies | Result |
|---|---|
| Identity: Allow `s3:*`; bucket policy: Deny `s3:DeleteObject` | Delete **denied** (explicit deny) |
| Identity: Allow `ec2:*`; SCP: only `s3:*` allowed | EC2 **denied** (SCP) |
| Identity: Allow `s3:*`; boundary: Allow `ec2:*` | S3 **denied**, nothing effectively allowed |
| Nothing mentions `sqs:SendMessage` | **Denied** (implicit) |
| Bucket policy Allow for Account B principal, B's IAM user has no S3 permission | **Denied** (cross-account needs both) |

## Debugging

- The `AccessDenied` message says whether it was an **explicit deny** and in which policy type (recent AWS error messages).
- `iam:SimulatePrincipalPolicy` is the API behind the Policy Simulator. Other tools: [Monitoring and Auditing](11-monitoring-auditing.md).
