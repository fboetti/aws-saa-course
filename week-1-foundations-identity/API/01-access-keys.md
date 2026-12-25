# AWS Access Keys (Programmatic Credentials)

> **Step 1 of 5.** *Who is calling?* Start with the long-term credential; [STS](02-sts.md) (step 2) replaces it with temporary ones, and [SigV4](03-sigv4.md) (step 3) shows how either kind signs a request.

Exam-focused notes on **access keys** — the long-term credentials that let applications, the AWS CLI and the SDKs call AWS service APIs.

## What is an access key?

An access key is a set of credentials used for **programmatic access only** (CLI, SDKs, direct API calls). It has two parts:

| Part | Example | Analogy | Visibility |
|---|---|---|---|
| **Access key ID** | `AKIAIOSFODNN7EXAMPLE` | username | Always visible; not secret (appears in logs, CloudTrail, code) |
| **Secret access key** | `wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY` | password | Shown **only once**, at creation; **cannot be recovered afterwards** |

- The secret signs requests and is never sent: [SigV4](03-sigv4.md).
- Access keys are **per IAM user** (or per role session / federated user), not per account, and are used **only for programmatic access** — the **AWS console** is entered with a username + password (+ MFA), never with an access key.

## Long-term vs temporary credentials

| | **Access keys** (IAM user) | **Temporary credentials** (STS / roles) |
|---|---|---|
| Lifetime | **Never expire** (until you delete them) | Minutes–hours (session duration), renewable |
| Where created | IAM console/CLI (`CreateAccessKey`) | **AWS STS**: `AssumeRole`, `GetSessionToken`, `AssumeRoleWithSAML/WebIdentity` |
| Pairs with | Access key ID + secret access key | Access key ID + secret access key + **session token** |
| Rotation/revocation | Manual (deactivate or delete the key) | Automatic expiry; just stop assuming the role |
| Best for | Legacy apps, CI systems that cannot use roles | Anything on AWS (EC2, Lambda, ECS, EKS) — the **recommended default** |

Temporary credentials are the subject of the next note: [AWS STS](02-sts.md).

What to use instead of a key, per workload: [table](../IAM/10-mfa-passwords-credentials.md#instead-of-access-keys-use).

## Limits and lifecycle (exam numbers)

- A user can have at most **2 active access keys** at a time (create a second, migrate, then deactivate/delete the first — that *is* the zero-downtime rotation procedure).
- The secret access key is displayed **only at creation**. Lost it? You cannot recover it — deactivate the key and create a new one.
- States: `Active` → `Inactive` (deactivated keys still count toward the 2-key limit) → deleted. **Deactivation is instant revocation** — the old key stops working immediately even though the application still has it.
- Root can have access keys too, but [should have none](../IAM/09-root-user.md).
- **Is a key still used?** `aws iam get-access-key-last-used` shows when, where (region) and with which service a key was last used. For all users at once, use the [credential report](../IAM/11-monitoring-auditing.md#credential-report).

## Best practices (the "secure default" list)

1. If a user/CI system truly needs keys, **rotate regularly** (AWS Config rule `access-keys-rotated` flags keys older than a configurable threshold, default 90 days).
2. **Never commit keys to code** or bake them into AMIs/containers — use environment variables, `~/.aws/credentials`, or (better) instance/execution roles. This repo, for example, injects them as Gitpod environment variables instead of writing `~/.aws/credentials`. `git-secrets` and GitHub secret scanning catch mistakes.
3. **Watch the account**: alert on key creation (`iam` events in CloudTrail → CloudWatch alarms), and treat `CreateAccessKey`/`AttachUserPolicy` by non-admins as security events. An SCP can deny `iam:CreateAccessKey` org-wide or outside approved OUs.
4. **Found a leaked key?** Deactivate it **first**, then investigate with **CloudTrail** (what did the key do?), rotate/delete it, and remove anything the attacker created — order matters: stop the bleeding before forensics. AWS scans public repos and may attach **`AWSCompromisedKeyQuarantine`** (denies costly actions), but the key is **not** deleted: you must do it.

Audit and detection tools: [Monitoring and Auditing](../IAM/11-monitoring-auditing.md).

## Quick commands

```bash
# List a user's access keys and their status/age
aws iam list-access-keys --user-name alice

# When/where was a key last used?
aws iam get-access-key-last-used --access-key-id AKIA...

# Rotate: create a second key, then deactivate and delete the old one
aws iam create-access-key --user-name alice
aws iam update-access-key --user-name alice --access-key-id AKIA... --status Inactive
aws iam delete-access-key --user-name alice --access-key-id AKIA...

# Console password (for contrast: console = password, API = access key)
aws iam create-login-profile --user-name alice --password '...' --password-reset-required
```

Related: [AWS STS](02-sts.md), [SigV4](03-sigv4.md), [MFA, Passwords and Credentials](../IAM/10-mfa-passwords-credentials.md), [Root User](../IAM/09-root-user.md).

## References

- Access keys (IAM User Guide): https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_access-keys.html
- Root account best practices: https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html
- SigV4 signing: https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_sigv.html
- AWS STS: https://docs.aws.amazon.com/STS/latest/APIReference/welcome.html
- IAM Access Analyzer: https://docs.aws.amazon.com/IAM/latest/UserGuide/what-is-access-analyzer.html
- Course video: https://www.youtube.com/watch?v=c3Cn4xYfxJY
