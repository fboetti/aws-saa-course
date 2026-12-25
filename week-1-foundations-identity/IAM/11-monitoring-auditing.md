# Monitoring and Auditing IAM

> **Step 11 of 13.** The tools that show what is used, shared or misconfigured. They feed [Least Privilege](12-least-privilege.md).

| Tool | Scope | Answers |
|---|---|---|
| **Credential report** | Account (CSV) | Which users have passwords/keys/MFA, when last used/rotated? |
| **Access Advisor** (last accessed) | One user/group/role/policy | Which services were actually used? → trim permissions |
| **Access Analyzer** | Account / Org | Which resources are shared **externally**? Unused access? Policy validation |
| **CloudTrail** | Account | Who called which API, when, from where |
| **Policy Simulator** | Policy | What-if testing of allow/deny |
| **AWS Config** | Resources | IAM config compliance rules: `iam-user-mfa-enabled`, `access-keys-rotated`, `iam-user-no-policies-check` |
| **Security Hub / GuardDuty** | Account | Findings on compromised credentials, anomalous API use (`IAMAnomalousBehavior`) |

## Credential report

- Account-level **CSV** listing all users and their credential status (password enabled, last used, last rotated, MFA, access keys 1/2 active, last used).
- Generated at most **once every 4 hours**.
- Great for finding unused credentials and missing MFA.

```bash
aws iam generate-credential-report
aws iam get-credential-report --query Content --output text | base64 --decode
```

## Access Advisor

- Per-identity view of **service last accessed** (and actions for some services).
- Use it to **remove unused permissions** → least privilege.
- Data window: up to 400 days (tracking period).

## IAM Access Analyzer

- **External access findings**: S3 buckets, IAM roles, KMS keys, Lambda, SQS, Secrets Manager, etc. shared outside your **zone of trust** (account or organization).
- **Unused access findings**: unused roles, keys, permissions.
- **Policy validation** and **custom policy checks**.
- **Policy generation** from CloudTrail activity → builds a least-privilege policy.
- Free for external access (unused access analyzer is paid).

## CloudTrail

- IAM and STS events are in the **global** service events; logged in `us-east-1` for the global endpoint.
- Look for `ConsoleLogin`, `AssumeRole`, `CreateAccessKey`, `AttachUserPolicy`, `AccessDenied` error codes.
- Send to S3 + CloudWatch Logs; alert via EventBridge (e.g. root user login).
