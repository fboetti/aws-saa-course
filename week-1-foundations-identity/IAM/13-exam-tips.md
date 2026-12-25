# IAM — Exam Info and Tips (SAA-C03)

> **Step 13 of 13.** Revision sheet: read after the other notes. All IAM "question says → answer" lines live here; keys, STS calls, signing and retries are in the [API sheet](../API/05-exam-tips.md).

## Scenario → answer

| Scenario | Answer | Note |
|---|---|---|
| **Identities and policies** | | |
| EC2 app needs to read S3 | **IAM role via instance profile** (no keys) | [1](01-identities.md) |
| Lambda needs to write to DynamoDB | Lambda **execution role** | [1](01-identities.md) |
| Give a group access to a role | Group policy allowing `sts:AssumeRole`, not attaching the role | [1](01-identities.md) |
| Restrict S3 to traffic from a VPC | `aws:SourceVpce` / `aws:SourceVpc` condition in bucket policy | [2](02-policies.md) |
| Restrict API calls to corporate IP | `aws:SourceIp` condition | [2](02-policies.md) |
| Force HTTPS to S3 | `aws:SecureTransport` deny | [2](02-policies.md) |
| Only allow users in my Organization | `aws:PrincipalOrgID` (bucket or trust policy) | [2](02-policies.md) |
| API calls only from MFA-verified sessions | `aws:MultiFactorAuthPresent` condition | [2](02-policies.md) |
| **Guardrails** | | |
| Prevent anyone in the org from using a region/service | **SCP** | [3](03-permission-boundaries-scps.md) |
| Let devs create roles without escalating privilege | **Permission boundary** (condition on `iam:PermissionsBoundary`) | [3](03-permission-boundaries-scps.md) |
| Allow in one policy, Deny in another | **Deny** | [4](04-policy-evaluation.md) |
| One bill, volume discounts for many accounts | **Organizations** consolidated billing | [Organizations](../Organizations/README.md) |
| **Other accounts and external identities** | | |
| Other AWS account needs access to my bucket | Bucket policy naming the account, or cross-account role | [5](05-cross-account-roles.md) |
| Caller must keep its own identity and permissions | **Resource-based policy**, not a role | [5](05-cross-account-roles.md) |
| Third party needs access; prevent confused deputy | Cross-account role with **External ID** | [5](05-cross-account-roles.md) |
| Employees, app customers, CI/CD, legacy IdP, AD | Pick from [Federation: choosing quickly](06-federation.md#choosing-quickly) | [6](06-federation.md), [7](07-identity-center.md) |
| Scale permissions by project/team tag, least overhead as projects grow | **ABAC** ("job function" → RBAC) | [8](08-abac.md) |
| Corporate IdP attributes should control access | **Session tags**, or Identity Center attributes | [8](08-abac.md) |
| Users gain access by editing tags | Restrict `CreateTags` / `TagUser`, or Deny on `aws:TagKeys` | [8](08-abac.md) |
| Consistent tag keys/values across accounts | Organizations **tag policies** | [8](08-abac.md) |
| Resources must be created with a tag | `aws:RequestTag` / `aws:TagKeys` condition in IAM policy or SCP | [8](08-abac.md) |
| **Root, passwords** | | |
| Most secure way to protect root | **MFA**, no access keys, minimal use | [9](09-root-user.md) |
| Change Support plan / close account / enable MFA Delete | **Root user** | [9](09-root-user.md) |
| Bucket policy denies everyone, or last IAM admin locked out | Sign in as **root** to fix it (bucket policy: also a centralized root session) | [9](09-root-user.md) |
| Restrict what root can do | **SCP**, member accounts only | [9](09-root-user.md) |
| Reduce root risk across many accounts | **Centralized root access** (remove member root credentials) | [9](09-root-user.md) |
| Alert when root logs in | **CloudTrail + EventBridge/CloudWatch alarm → SNS** | [9](09-root-user.md) |
| Strong passwords, 90-day expiry, no reuse for IAM users | **Account password policy** (does not cover root) | [10](10-mfa-passwords-credentials.md) |
| Check password policy compliance across accounts | **AWS Config** rule `iam-password-policy` | [10](10-mfa-passwords-credentials.md) |
| **Audit and least privilege** | | |
| Users with no MFA / old keys / unused | **Credential report** | [11](11-monitoring-auditing.md) |
| Find permissions never used | **Access Advisor** | [11](11-monitoring-auditing.md) |
| Draft a policy from real usage | **Access Analyzer policy generation** | [11](11-monitoring-auditing.md) |
| Find resources shared outside the org | **IAM Access Analyzer** | [11](11-monitoring-auditing.md) |
| Who deleted this role? | **CloudTrail** | [11](11-monitoring-auditing.md) |
| "Minimum permissions", one app reading one bucket | Role / customer managed policy scoped to that ARN, never `AdministratorAccess` | [12](12-least-privilege.md) |
| Contractor, or access only when needed, expiring by itself | **JIT**: role or Identity Center with a short session | [12](12-least-privilege.md) |
| Operators perform only specific tasks | **JEA**: scoped policies, SSM Automation runbooks | [12](12-least-privilege.md) |
| Risk-based sign-in for app customers | **Cognito adaptive authentication** | [12](12-least-privilege.md) |
| Compromised role credentials already issued | **Revoke active sessions** (`aws:TokenIssueTime` deny) | [12](12-least-privilege.md) |

## Numbers to memorise

Each number is kept in one place: [users and groups](01-identities.md#iam-users), [policy sizes and counts](02-policies.md#limits-worth-remembering), [managed policy versions](02-policies.md#identity-based-policies-aws-managed-vs-customer-managed-vs-inline), [MFA devices](10-mfa-passwords-credentials.md#multi-factor-authentication-mfa), [credential report refresh](11-monitoring-auditing.md#credential-report), [access keys](../API/01-access-keys.md#limits-and-lifecycle-exam-numbers), [STS durations](../API/02-sts.md#duration-limits-memorize-the-odd-ones).

## Common wrong-answer patterns

- Using **Cognito** for employees or **Identity Center** for app customers.
- Believing an SCP can grant access.
- Sharing the root credentials with admins.
- Attaching a permission boundary to a group.

## Related services (often paired with IAM in questions)

- **KMS** — key policies + grants
- **Secrets Manager / SSM Parameter Store** — secrets instead of keys
- **Control Tower** — multi-account governance on top of Organizations
