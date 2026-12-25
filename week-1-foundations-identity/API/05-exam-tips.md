# AWS API — Exam Info and Tips (SAA-C03)

> **Step 5 of 5.** Revision sheet: read after the other notes. All API "question says → answer" lines live here; roles, cross-account, federation and guardrails are in the [IAM sheet](../IAM/13-exam-tips.md).

## Scenario → answer

| Scenario | Answer | Note |
|---|---|---|
| **Access keys** | | |
| Rotate an application's access key with no downtime | Create 2nd key → update app → **deactivate** old → delete old | [1](01-access-keys.md) |
| A secret access key was committed to GitHub | **Deactivate** first, audit with **CloudTrail**, rotate, then fix the leak | [1](01-access-keys.md) |
| Flag access keys older than 90 days | **AWS Config** `access-keys-rotated` | [1](01-access-keys.md) |
| Credentials used from an unusual country/IP | **GuardDuty** finding → revoke the key | [1](01-access-keys.md) |
| People keep sharing/leaking long-term keys | **IAM Identity Center** sessions instead of IAM user keys | [1](01-access-keys.md) |
| On-premises server needs AWS access without long-term keys | **IAM Roles Anywhere** (X.509 → `CreateSession` → role credentials) | [1](01-access-keys.md), [2](02-sts.md) |
| **STS** | | |
| MFA for CLI/API calls made by an IAM user | `GetSessionToken` with the MFA code | [2](02-sts.md) |
| Role session expires after 1 h even though max is 12 h | **Role chaining** cap: assume the role again | [2](02-sts.md) |
| Restrict an assumed role further for one session | **Session policy** | [2](02-sts.md) |
| Which account / identity is this key? | `aws sts get-caller-identity` | [2](02-sts.md) |
| **Signing** | | |
| Temporary download access to one private S3 object | **S3 presigned URL** with a short expiry | [3](03-sigv4.md) |
| Presigned URL must die in ≤ 1 hour | `--expires-in 3600`, or `s3:signatureAge` in the bucket policy | [3](03-sigv4.md) |
| Presigned URL stopped working before its expiry | Signed with **temporary credentials** that expired | [3](03-sigv4.md) |
| Private content through CloudFront | **CloudFront signed URL/cookie** (key group), not S3 presigned | [3](03-sigv4.md) |
| Custom app gets `SignatureDoesNotMatch` | Use the **SDK/CLI**; check clock, region, session token, signed headers | [3](03-sigv4.md) |
| Request works in one region, fails in another | Signature **credential scope** | [3](03-sigv4.md) |
| Streaming upload of unknown size to S3 | Chunked SigV4 (`STREAMING-AWS4-HMAC-SHA256-PAYLOAD`) | [3](03-sigv4.md) |
| Multi-Region S3 access point | **SigV4a** (automatic in SDK/CLI) | [3](03-sigv4.md) |
| Protect against replayed requests | Timestamp + 5-minute window; short presigned expiry | [3](03-sigv4.md) |
| **Retries** | | |
| Intermittent throttling / `503 SlowDown` / `ProvisionedThroughputExceededException` | **Exponential backoff with jitter** + retry limit (built into SDKs) | [4](04-exponential-backoff.md) |
| Many clients retry at once and overload the service again | Add **jitter** | [4](04-exponential-backoff.md) |
| Retries create duplicate resources/orders | **Idempotency** (client token) | [4](04-exponential-backoff.md) |
| Messages keep failing after all retries | **Dead-letter queue** | [4](04-exponential-backoff.md) |
| Sustained throttling on a DynamoDB table | Backoff **and** more capacity (on-demand / auto scaling), better partition key | [4](04-exponential-backoff.md) |

## Numbers to memorise

Each number is kept in one place: [access keys](01-access-keys.md#limits-and-lifecycle-exam-numbers), [STS durations](02-sts.md#duration-limits-memorize-the-odd-ones), [presigned URLs](03-sigv4.md#presigned-url-limits-s3-memorized-numbers), [retry attempts](04-exponential-backoff.md#you-usually-dont-implement-it-yourself).

Facts that make wrong answers easy to spot: [STS traps](02-sts.md#exam-traps), [SigV4 traps](03-sigv4.md#exam-traps), [what not to retry](04-exponential-backoff.md#what-to-retry).
