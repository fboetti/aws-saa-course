# AWS API — Exam Info and Tips (SAA-C03)

> **Step 5 of 5.** Revision sheet: read after the other notes. Each note keeps its own detailed exam mapping; this page puts the most-tested lines side by side.

## Scenario → answer

| Scenario | Answer | Note |
|---|---|---|
| EC2/Lambda/container needs to call other AWS services | **IAM role** (instance profile / execution role / task role), not access keys | [1](01-access-keys.md) |
| Rotate an application's access key with no downtime | Create 2nd key → update app → **deactivate** old → delete old | [1](01-access-keys.md) |
| A secret access key was committed to GitHub | **Deactivate** first, rotate, audit with **CloudTrail**, then fix the leak | [1](01-access-keys.md) |
| Find IAM users with stale (>90 days) keys | **AWS Config** `access-keys-rotated`, or the **IAM credential report** | [1](01-access-keys.md) |
| Credentials used from an unusual country/IP | **GuardDuty** finding → revoke the key | [1](01-access-keys.md) |
| On-premises server needs AWS access without long-term keys | **IAM Roles Anywhere** (X.509 → temporary role credentials) | [1](01-access-keys.md), [2](02-sts.md) |
| One account needs to act in another account | `AssumeRole` + trust policy + caller's `sts:AssumeRole` permission | [2](02-sts.md) |
| Third-party vendor accesses our account; prevent confused deputy | `AssumeRole` + **`sts:ExternalId`** | [2](02-sts.md) |
| Employees sign in with corporate AD → console | **SAML 2.0** (`AssumeRoleWithSAML`) / **IAM Identity Center** | [2](02-sts.md) |
| Mobile app users sign in with Google and upload to S3 | **Cognito Identity Pools** (`AssumeRoleWithWebIdentity`) | [2](02-sts.md) |
| CI pipeline needs AWS access with no stored secrets | OIDC + `AssumeRoleWithWebIdentity` | [2](02-sts.md) |
| Custom login portal that can't do SAML/OIDC | **`GetFederationToken`** (custom identity broker) | [2](02-sts.md) |
| Sensitive API calls must require MFA | `GetSessionToken` / `AssumeRole` + `aws:MultiFactorAuthPresent` | [2](02-sts.md) |
| Role session expires after 1 h even though max is 12 h | **Role chaining** cap | [2](02-sts.md) |
| Restrict an assumed role further for one session | **Session policy** (intersection, never expansion) | [2](02-sts.md) |
| Which account / identity is this key? | `aws sts get-caller-identity` (needs no permissions) | [2](02-sts.md) |
| Temporary download access to one private S3 object | **S3 presigned URL** with a short expiry | [3](03-sigv4.md) |
| Presigned URL stopped working before its expiry | Signed with **temporary credentials** that expired | [3](03-sigv4.md) |
| Private content through CloudFront | **CloudFront signed URL/cookie** (key group), not S3 presigned | [3](03-sigv4.md) |
| Custom app gets `SignatureDoesNotMatch` | Use the **SDK/CLI**; check clock, region, session token, signed headers | [3](03-sigv4.md) |
| Intermittent throttling / `503 SlowDown` / `ProvisionedThroughputExceededException` | **Exponential backoff with jitter** + retry limit (built into SDKs) | [4](04-exponential-backoff.md) |
| Many clients retry at once and overload the service again | Add **jitter** | [4](04-exponential-backoff.md) |
| Retries create duplicate resources/orders | **Idempotency** (client token) | [4](04-exponential-backoff.md) |
| Messages keep failing after all retries | **Dead-letter queue** | [4](04-exponential-backoff.md) |

## Core rules to memorise

1. **Roles over access keys.** Temporary credentials (`ASIA…` + session token) beat long-term keys (`AKIA…`).
2. The CLI/SDK uses the **first** credentials in the provider chain: flags → env vars → `~/.aws` files → container role → instance profile ([README](README.md#how-credentials-are-found-cli-and-sdks)).
3. Cross-account `AssumeRole` = **trust policy + caller permission**, both required.
4. `Principal: arn:aws:iam::<account>:root` trusts the **whole account**, not the root user.
5. Federation calls (`AssumeRoleWithSAML`, `AssumeRoleWithWebIdentity`) need **no AWS credentials**.
6. Session policies and `GetFederationToken` only **narrow** permissions.
7. The **secret key never travels**; the signature is scoped to **date/region/service**.
8. A presigned URL is a **bearer token** limited by the signer's permissions and lifetime.
9. Retry **throttling and 5xx**, never `AccessDenied` or validation errors.

## Quick numbers

| Item | Value |
|---|---|
| Access keys per user | **2** (inactive keys count) |
| Access key rotation flag (Config default) | 90 days |
| STS minimum duration (every call) | 15 min |
| `AssumeRole` default / max | 1 h / **12 h** (role `MaxSessionDuration`) |
| Role chaining max | **1 h** |
| `GetSessionToken` / `GetFederationToken` default / max | 12 h / **36 h** (root: 1 h) |
| SigV4 request clock window | ~5 min |
| Presigned URL max (IAM user, CLI/SDK) | **7 days** |
| Presigned URL from S3 console | 1 min – 12 h |
| SDK `standard` retry mode attempts | 3 |

## Common wrong-answer patterns

- Creating an IAM user with access keys for an application running on AWS.
- Root user with access keys, or root calling `AssumeRole` (it can't).
- Forgetting one side of cross-account access (trust policy *or* caller permission).
- Expecting `GetFederationToken` credentials to assume a role.
- Sending the secret key "securely over HTTPS".
- S3 presigned URL for private **CloudFront** content.
- Retrying `AccessDenied`, or retrying without jitter.
- "Never retry 4xx": many AWS throttling errors are HTTP 400.

Related: [IAM Exam Info and Tips](../IAM/13-exam-tips.md).
