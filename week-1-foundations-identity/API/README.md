# AWS API — Theoretical Overview

Notes on accessing AWS services through the API: credentials, signing and the tools that talk to it (CLI, SDKs). Hands-on CLI/SDK material for S3 lives in [`../S3/`](../../week-3-storage-databases/S3/README.md).

## Study path

Read in this order: each note builds on the previous ones. The steps follow the life of a single API request: get credentials, sign the request, survive the service pushing back.

| # | Note | Question it answers |
|---|---|---|
| **A. Credentials: who is calling** | | |
| 1 | [Access Keys](01-access-keys.md) | What are long-term programmatic credentials? Parts, 2-key limit, rotation, leak response |
| 2 | [AWS STS](02-sts.md) | How do I get *temporary* credentials instead? AssumeRole, federation APIs, durations, session policies |
| **B. Making the request** | | |
| 3 | [SigV4 Signing](03-sigv4.md) | How do credentials become a signed request? Credential scope, presigned URLs, auth errors |
| 4 | [Exponential Backoff](04-exponential-backoff.md) | What if the service throttles or fails? Retry with backoff + jitter, idempotency, SDK retry modes |
| **C. Revision** | | |
| 5 | [Exam Info and Tips](05-exam-tips.md) | Scenario → answer sheet, numbers to memorise, wrong-answer patterns |

Related notes elsewhere: [IAM](../IAM/README.md) (policies and evaluation decide step 3 below), [Cross-Account Roles](../IAM/05-cross-account-roles.md), [Federation](../IAM/06-federation.md), [MFA, Passwords and Credentials](../IAM/10-mfa-passwords-credentials.md).

**Practice:** hands-on labs for every step are in [Exercises](exercises.md).

**Short on time?** Steps 1, 2 and 5 cover the most-tested material; from step 3 the exam mostly asks about presigned URLs.

## The life of an API request

Every AWS action — a console click, a CLI command, an SDK call, a CloudFormation deploy — ends up as a **signed HTTPS request to a service API endpoint**. Four questions decide whether it succeeds:

1. **Which credentials?** Long-term [access keys](01-access-keys.md) (`AKIA…`) or temporary [STS credentials](02-sts.md) (`ASIA…` + session token).
2. **Is the request authentic?** It must carry a valid [SigV4 signature](03-sigv4.md), scoped to date, region and service.
3. **Is it authorized?** IAM evaluates the identity, resource, session and organization policies, explicit deny wins ([Policy Evaluation](../IAM/04-policy-evaluation.md)).
4. **What if the service pushes back?** Throttling and transient errors are retried with [exponential backoff and jitter](04-exponential-backoff.md).

```
credentials ──► SigV4 sign ──► HTTPS ──► AWS endpoint ──► authenticate (signature)
 (step 1–2)      (step 3)                                  └► authorize (IAM policies)
                                                              └► 200 OK  /  403 AccessDenied
                                                              └► 429/503 throttled ──► backoff + retry (step 4)
```

## How credentials are found (CLI and SDKs)

The CLI and SDKs look for credentials in a fixed order and use the **first** they find — the usual cause of "it uses the wrong account":

1. Command-line options (`--profile`, or explicit credentials in code)
2. **Environment variables** — `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_SESSION_TOKEN`, `AWS_PROFILE`
3. **Shared files** — `~/.aws/credentials` and `~/.aws/config` (profiles, `role_arn` + `source_profile`, SSO)
4. **Container credentials** — ECS task role (via `AWS_CONTAINER_CREDENTIALS_RELATIVE_URI`)
5. **EC2 instance profile** — role credentials from the instance metadata service (IMDSv2)

Points 4 and 5 are why the exam answer is almost always "**use an IAM role**": the SDK picks up the role's temporary credentials automatically and refreshes them before they expire. Check what is actually being used with `aws sts get-caller-identity`.

## Exam Info (SAA-C03)

API topics belong to **Domain 1: Design Secure Architectures**; backoff also shows up in **Domain 2: Resilient Architectures**. You will not compute a signature: the questions are about consequences.

Most-tested ideas:

- **Roles over access keys**: temporary credentials auto-expire; never embed keys.
- `AssumeRole` needs **both** a trust policy and the caller's `sts:AssumeRole` permission; role chaining caps at **1 h**.
- Third-party access → **External ID**; on-premises servers → **IAM Roles Anywhere**.
- **S3 presigned URLs**: max 7 days (IAM user), never longer than temporary credentials; CloudFront private content → CloudFront signed URLs/cookies.
- Throttling → **exponential backoff with jitter**, idempotency tokens, DLQs.

More: [Exam Info and Tips](05-exam-tips.md).
