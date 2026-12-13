# MFA, Passwords and Credentials

> **Step 10 of 13.** Strengthening *authentication*: second factor, password rules, and the lifecycle of long-term credentials. Root hardening lives in [Root User](09-root-user.md).

## Multi-Factor Authentication (MFA)

Something you **know** (password) + something you **have** (device).

| MFA type | Examples |
|---|---|
| **Virtual MFA** | Authy, Google Authenticator, 1Password (TOTP app) |
| **FIDO2 / passkey / security key** | YubiKey, Touch ID, Windows Hello |
| **Hardware TOTP token** | Gemalto token, SurePassID |

- Up to **8 MFA devices** per user/root (since 2022).
- Enforce with a policy condition: `"Bool": {"aws:MultiFactorAuthPresent": "true"}` (e.g. deny everything except `iam:*MFA*` until MFA is set).
- CLI with MFA: `aws sts get-session-token --serial-number <arn> --token-code <code>`.
- **MFA Delete** (S3 versioning) — enabled only by the bucket-owner **root**, via CLI.

## Password policy

An **account-wide** setting that defines the rules for **IAM user console passwords**. One policy per account (set in IAM → Account settings), applied to all IAM users.

| Setting | Options / range |
|---|---|
| Minimum length | **6–128** characters |
| Character types | Require uppercase, lowercase, number, non-alphanumeric symbol |
| Password expiration | Enable, **1–1095 days** |
| Expiration requires admin reset | Users can't set a new password after expiry; an admin must reset it |
| Allow users to change own password | Needs `iam:ChangePassword` too (the console option adds it) |
| Prevent password reuse | Remember the last **1–24** passwords |

CLI: `aws iam update-account-password-policy --minimum-password-length 14 --require-numbers --max-password-age 90 --password-reuse-prevention 12`.

### What it does and does not cover

| Covered | Not covered |
|---|---|
| IAM users' **console passwords** | **Root user** password |
| Users changing their password | **Access keys** (use rotation, not the policy) |
| | **MFA** (separate; enforce via policy conditions) |
| | Identity Center / federated / Cognito users (they have their own policies in their directory or user pool) |

### Behaviour worth knowing

- Changes apply to **new** passwords; existing passwords stay valid until they expire or are changed.
- Expired password → user must change it at next sign-in (unless "admin reset required" is on).
- Administrators can force a reset by setting **"user must create a new password at next sign-in"**.
- Without a custom policy, the AWS default applies (min 8 characters, at least 3 of the 4 character types, no expiry).
- Combine with **MFA** (the policy only raises password quality; it doesn't stop phished passwords).
- Reuse prevention and expiry are largely **legacy advice**; current guidance (NIST) favours **long passphrases + MFA** over frequent forced rotation.
- Audit with the [credential report](11-monitoring-auditing.md): `password_last_changed`, `password_next_rotation`, `password_last_used`. AWS Config rule `iam-password-policy` checks compliance.

### Exam hints

- "Enforce strong passwords / rotation for IAM users" → **IAM account password policy**.
- "Password policy for the root user" → **doesn't apply**; use MFA and a strong password.
- "Prevent users reusing old passwords" → **password reuse prevention** (1–24).
- "Force users to change password every 90 days" → **password expiration** (max 1095 days).
- "Check for compliance across accounts" → **AWS Config** managed rule `iam-password-policy`.
- "Passwords for employees" → better answer is often **Identity Center / federation with MFA**, not IAM users.

## Credential types and lifecycle

| Credential | Rotation / limits | Full notes |
|---|---|---|
| Console password | Account password policy (above) | this page |
| Access keys (`AKIA…`) | Max **2** per user; never expire; rotate: create 2nd → switch apps → deactivate old → delete | [Access Keys](../API/01-access-keys.md) |
| Temporary STS credentials (`ASIA…`) | Auto-expire (15 min – 12 h), no rotation needed | [AWS STS](../API/02-sts.md) |
| MFA | Resync / replace device | this page |
| Root | MFA, **no access keys** | [Root User](09-root-user.md) |

Key hygiene:

- **Prefer temporary credentials** (roles, Identity Center) over long-term keys: a leak is then time-limited.
- Never commit keys to Git (`git-secrets`, GitHub secret scanning). AWS scans public repos and may attach **`AWSCompromisedKeyQuarantine`** (denies costly actions); the key is **not** deleted, you must do it.
- Leaked key response order: **deactivate → check CloudTrail → rotate/delete → remove anything the attacker created**.
- Find stale keys with the [credential report](11-monitoring-auditing.md) or the AWS Config rule `access-keys-rotated`. Block key creation org-wide with an SCP denying `iam:CreateAccessKey`.

### Instead of access keys, use…

| Workload | Use |
|---|---|
| EC2 / Lambda / ECS / EKS | **IAM role** (instance profile, execution role, task role, IRSA) |
| Human CLI access | **IAM Identity Center** (`aws configure sso`) or **CloudShell** |
| CI/CD (GitHub Actions, GitLab) | **OIDC provider + `AssumeRoleWithWebIdentity`** |
| On-premises servers | **IAM Roles Anywhere** (X.509 certificate → temporary credentials) |
| Third-party SaaS | Cross-account role + **External ID** |
| Secrets for other systems | **Secrets Manager** / SSM Parameter Store |

**Exam hint:** "avoid long-term credentials / expire automatically / cross-account / federated users" → **temporary credentials via STS (role)**; "key leaked" → deactivate, rotate, CloudTrail.

## AWS CLI sign-in options

| Method | Command |
|---|---|
| Long-term keys | `aws configure` |
| Identity Center | `aws configure sso` → `aws sso login` |
| Assume role | profile with `role_arn` + `source_profile` |
| CloudShell | Uses console session credentials |

## Exam traps

- MFA cannot be "forced" by IAM alone — you enforce it with **conditions/deny policies**.
- Password policy ≠ root.
- "Lost access keys / compromised keys" → deactivate, rotate, check CloudTrail.
- "Programmatic access with MFA" → `GetSessionToken`.
- "More than 2 access keys needed" → impossible (2 per user); use roles.
- "Key ID starts with `ASIA`" → temporary credentials (needs a session token).
