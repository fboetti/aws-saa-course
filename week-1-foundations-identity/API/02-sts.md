# AWS STS (Security Token Service)

> **Step 2 of 5.** Needs [Access Keys](01-access-keys.md) (the long-term credential STS replaces). The IAM side of the same mechanics: [Identities](../IAM/01-identities.md) (trust policy), [Cross-Account Roles](../IAM/05-cross-account-roles.md), [Federation](../IAM/06-federation.md).

Exam-specific notes on **STS** — the service that vends **temporary, limited-privilege credentials**. Almost every "how do I get credentials without hard-coding access keys?" question resolves to STS.

## What STS issues

Temporary credentials are **three values + an expiry**, not two:

| Part | Example | Notes |
|---|---|---|
| Access key ID | `ASIAIOSFODNN7EXAMPLE` | Starts with **`ASIA`** (long-term IAM user keys start with `AKIA`) |
| Secret access key | `wJalrXUtnFEMI/...` | Signs the request (SigV4) |
| **Session token** | long base64 blob | **Required with every request**; SDKs/CLI send it automatically (`x-amz-security-token`) |
| Expiration | timestamp | Credentials **cannot be renewed** — call STS again to get fresh ones |

- STS is a **global service**, but AWS recommends the **regional endpoints** (`sts.<region>.amazonaws.com`) over the legacy global one (`sts.amazonaws.com`, pinned to us-east-1) for latency and resilience.

## The API calls you must know

| API | Who calls it | Use case (exam trigger) |
|---|---|---|
| **`AssumeRole`** | IAM user/role/app | **The workhorse.** Cross-account access, EC2/Lambda/ECS roles, CLI profiles, role chaining. Needs `sts:AssumeRole` permission in the caller **and** a trust policy on the target role. |
| **`AssumeRoleWithSAML`** | Enterprise IdP / user | **SAML 2.0 federation**: AD FS, Okta, Azure AD, Ping → console or API access. **No AWS credentials required to call it.** |
| **`AssumeRoleWithWebIdentity`** | Web/mobile app, CI | **OIDC/web identity federation**: Cognito, Google/Facebook, GitHub Actions, EKS IRSA. **No AWS credentials required to call it.** |
| **`GetSessionToken`** | IAM user | Get temp credentials **for MFA-protected API calls** (also used to hand MFA-verified creds to a script). |
| **`GetFederationToken`** | IAM user ("custom identity broker") | Federation when you *cannot* use SAML/OIDC: your own login portal authenticates users, then calls STS. |
| **`GetCallerIdentity`** | Anyone | Returns account ID + ARN of the caller; **needs no permissions** — the debugging/identity check. |
| **`DecodeAuthorizationMessage`** | Anyone with the permission | Decodes the opaque encoded message in an `AccessDenied` error. |

## `AssumeRole` in detail

Who may assume a role and what both sides need, with policies and External ID: [Cross-Account Roles](../IAM/05-cross-account-roles.md). This section is the call itself.

```bash
aws sts assume-role \
  --role-arn arn:aws:iam::111122223333:role/ReadOnly \
  --role-session-name my-app-session \
  --duration-seconds 3600
```

Key knobs and traps:

- **`DurationSeconds`** — default **1 hour** (3600 s). Max is the role's **`MaxSessionDuration`** (1–12 h). You cannot request longer than the role allows.
- **Role chaining** (using role A's temporary credentials to assume role B) caps the session at **1 hour**, regardless of `MaxSessionDuration` — a classic trap.
- **`RoleSessionName`** is required; it appears in CloudTrail as `arn:aws:sts::<account>:assumed-role/<RoleName>/<session-name>` — this is how you audit *who* used the role.
- **Session policies** (`--policy`) [narrow the session](../IAM/03-permission-boundaries-scps.md#session-policies).
- **Session tags** (`--tags`) feed [ABAC](../IAM/08-abac.md#session-tags-and-federation).
- **MFA**: require it in the trust policy with `aws:MultiFactorAuthPresent` (optionally `aws:MultiFactorAuthAge`); get the MFA-verified token via `GetSessionToken` (or an MFA-conditional `AssumeRole`).

Which federation option fits which scenario: [Identity Federation](../IAM/06-federation.md#choosing-quickly).

## Duration limits (memorize the odd ones)

| Credential | Default | Maximum |
|---|---|---|
| `AssumeRole` | 1 h | **12 h** (role's `MaxSessionDuration`) |
| `AssumeRole` **chained** | 1 h | **1 h** (hard cap) |
| `AssumeRoleWithSAML` / `WithWebIdentity` | 1 h | **12 h** (role's `MaxSessionDuration`) |
| `GetSessionToken` (IAM user, MFA) | 12 h | **36 h** (root user: **1 h**) |
| `GetFederationToken` | 12 h | **36 h** (root user: **1 h**) |
| IAM role credentials on EC2/Lambda/ECS | auto-rotated | role max, refreshed before expiry |

The **minimum** for every call is **15 minutes** (900 s).

## What each kind of temporary credential can't do

| Credentials from | Restrictions |
|---|---|
| `GetSessionToken` | Cannot call **IAM** APIs unless MFA was included; cannot call STS except `AssumeRole` and `GetCallerIdentity` |
| `GetFederationToken` | Limited to the calling IAM user's permissions ∩ session policy; cannot call **IAM** APIs; cannot call STS except `GetCallerIdentity` (so **no `AssumeRole`**) |
| `AssumeRole*` | Limited to the role's permissions ∩ session policy; can assume other roles (role chaining, 1 h cap) |

## Exam traps

- **Root user credentials cannot call `AssumeRole`** at all — it must be called by an IAM user or role.

Related: [Access Keys](01-access-keys.md), [SigV4](03-sigv4.md), [Cross-Account Roles](../IAM/05-cross-account-roles.md), [Federation](../IAM/06-federation.md), [Identity Center](../IAM/07-identity-center.md).

## References

- AWS STS API reference: https://docs.aws.amazon.com/STS/latest/APIReference/welcome.html
- Temporary credentials (IAM User Guide): https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_temp.html
- AssumeRole: https://docs.aws.amazon.com/STS/latest/APIReference/API_AssumeRole.html
- SAML federation: https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_providers_saml.html
- Web identity federation: https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_providers_oidc.html
- Course video: https://www.youtube.com/watch?v=c3Cn4xYfxJY
