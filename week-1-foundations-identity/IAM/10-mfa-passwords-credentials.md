# MFA, Passwords and Credentials

> **Step 10 of 13.** Strengthening *authentication*: second factor, password rules, and what to use instead of long-term credentials. Root hardening lives in [Root User](09-root-user.md).

## Multi-Factor Authentication (MFA)

Something you **know** (password) + something you **have** (device).

| MFA type | Examples |
|---|---|
| **Virtual MFA** | Authy, Google Authenticator, 1Password (TOTP app) |
| **FIDO2 / passkey / security key** | YubiKey, Touch ID, Windows Hello |
| **Hardware TOTP token** | Gemalto token, SurePassID |

- Up to **8 MFA devices** per user/root (since 2022).
- IAM has no "force MFA" switch: enforce it with a policy condition, `"Bool": {"aws:MultiFactorAuthPresent": "true"}` (e.g. deny everything except `iam:*MFA*` until MFA is set).
- CLI with MFA: `aws sts get-session-token --serial-number <arn> --token-code <code>`.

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

## Access keys and temporary credentials

Limits, rotation, leak response: [Access Keys](../API/01-access-keys.md). Session lifetimes: [AWS STS](../API/02-sts.md).

### Instead of access keys, use…

| Workload | Use |
|---|---|
| EC2 / Lambda / ECS / EKS | **IAM role** (instance profile, execution role, task role, IRSA) |
| Human CLI access | **IAM Identity Center** (`aws configure sso`) or **CloudShell** |
| On-premises servers | **IAM Roles Anywhere** (X.509 certificate → temporary credentials) |
| Third-party SaaS | Cross-account role + [External ID](05-cross-account-roles.md#third-parties-external-id) |
| Secrets for other systems | **Secrets Manager** / SSM Parameter Store |

CI/CD, employees and app customers: [Federation: choosing quickly](06-federation.md#choosing-quickly).

## AWS CLI sign-in options

| Method | Command |
|---|---|
| Long-term keys | `aws configure` |
| Identity Center | `aws configure sso` → `aws sso login` |
| Assume role | profile with `role_arn` + `source_profile` |
| CloudShell | Uses console session credentials |
