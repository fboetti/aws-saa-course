# AWS CloudTrail

> **Week 2 · step 9 of 18.** Needs [KMS](../KMS/README.md) (log encryption) and [Organizations](../../week-1-foundations-identity/Organizations/README.md) (organization trails). It is the raw data that [GuardDuty](../GuardDuty/README.md), [Detective](../Detective/README.md) and [Audit Manager](../AuditManager/README.md) build on. Next: [GuardDuty](../GuardDuty/README.md).

**AWS CloudTrail** records **API calls and account activity**: **who** did **what**, **when**, **from where**, on **which resource**. Calls from the Console, CLI, SDKs and AWS services are all captured. It is **on by default** (event history) and **Regional**, with **multi-Region** and **organization** trails to aggregate.

```
 Console / CLI / SDK / AWS service ──► API call ──► CloudTrail ──┬─► Event history (90 days, free)
                                                                 ├─► Trail ──► S3 (long term) ──► Athena
                                                                 │        └──► CloudWatch Logs (alarms, Insights)
                                                                 ├─► EventBridge (react in near real time)
                                                                 └─► CloudTrail Lake (SQL queries)
```

- **CloudTrail** = *who did what* (audit). **CloudWatch** = *how it performs* (metrics, logs). **Config** = *what it looked like* (configuration history and compliance).
- CloudTrail sees **API activity**, not what happens **inside** instances or apps (that's CloudWatch Logs), and not network traffic (that's [VPC Flow Logs](../VPC/09-monitoring-troubleshooting.md)).

## Event types

| Type | What it records | Default |
|---|---|---|
| **Management events** | **Control plane**: `RunInstances`, `CreateBucket`, `CreateUser`, `AttachRolePolicy`, console sign-ins. Read and write events | **On** |
| **Data events** | **Data plane**, high volume: **S3 object-level** (`GetObject`, `PutObject`), **Lambda invoke**, **DynamoDB item** access… | **Off** (paid) |
| **Insights events** | **Unusual activity** vs baseline (spikes in call volume or error rates) | **Off** (paid) |
| **Network activity events** | API calls made **through VPC endpoints** | **Off** |

## Where events go

| Destination | Notes |
|---|---|
| **Event history** | Last **90 days** of **management events**, searchable, **free**, per Region. Can't be extended, no data events |
| **Trail → S3** | Long-term storage. JSON, gzip, delivered within ~**5–15 minutes**. SSE-S3 by default or **SSE-KMS**. Query with **Athena** |
| **Trail → CloudWatch Logs** | **Metric filters + alarms** (e.g. root login), Logs Insights |
| **EventBridge** | React to API calls (below) |
| **CloudTrail Lake** | Managed event data store, **SQL** queries, retention up to **7 years** (paid) |

### Trails

- A **trail** delivers events to S3 (and optionally CloudWatch Logs). **Multi-Region** is recommended (covers new Regions too); global services (IAM, STS, CloudFront) are included.
- **Organization trail**: created in the management account, logs **every account**; members **can't disable** it.
- **Log file integrity validation**: hourly signed **digest files** (SHA-256 + RSA) prove logs weren't modified or deleted.
- Protect the bucket: bucket policy, **MFA Delete**, **Object Lock**, a separate **security/log-archive account**.

## Anatomy of a record

```json
{
  "eventTime": "2026-11-21T10:15:30Z",
  "eventSource": "ec2.amazonaws.com",
  "eventName": "TerminateInstances",
  "awsRegion": "eu-north-1",
  "sourceIPAddress": "203.0.113.10",
  "userIdentity": { "type": "IAMUser", "arn": "arn:aws:iam::111122223333:user/alice" },
  "requestParameters": { "instancesSet": { "items": [{ "instanceId": "i-0abc123" }] } },
  "errorCode": null,
  "readOnly": false
}
```

| Field | Meaning |
|---|---|
| `userIdentity` | **Who**: IAM user, assumed role (session name), root, service, federated user |
| `eventTime` | **When** (UTC) |
| `eventSource` / `eventName` | **Which service and API** |
| `awsRegion` / `sourceIPAddress` | **Where** from |
| `requestParameters` / `responseElements` | **What** was sent and returned |
| `errorCode` | Present when the call **failed** (e.g. `AccessDenied`) |

## Reacting to API calls: EventBridge patterns

Every API call recorded by CloudTrail becomes an EventBridge event with `detail-type` `"AWS API Call via CloudTrail"` and `source` like `aws.ec2`; the record sits under `detail`. **Management events** reach the default bus without any trail; **data events** need a trail that logs them.

```json
{
  "source": ["aws.ec2"],
  "detail-type": ["AWS API Call via CloudTrail"],
  "detail": { "eventName": ["AuthorizeSecurityGroupIngress"] }
}
```

```json
{
  "source": ["aws.signin"],
  "detail-type": ["AWS Console Sign In via CloudTrail"],
  "detail": { "userIdentity": { "type": ["Root"] } }
}
```

Matching rules: values are **arrays**; several values in a field = **OR**; several fields = **AND**; absent fields are ignored; case-sensitive.

| Operator | Example | Matches |
|---|---|---|
| Exact | `"state": ["running", "stopped"]` | Either value |
| Prefix / suffix | `[{"prefix": "Delete"}]`, `[{"suffix": ".png"}]` | `DeleteBucket`…, `*.png` |
| Equals ignore case | `[{"equals-ignore-case": "alice"}]` | `Alice`, `ALICE` |
| Wildcard | `[{"wildcard": "*/dev/*"}]` | Simple `*` patterns |
| Anything-but | `[{"anything-but": ["Root"]}]` | All except the values |
| Numeric | `[{"numeric": [">", 100, "<=", 500]}]` | Ranges |
| Exists | `"errorCode": [{"exists": true}]` | **Failed** calls |
| CIDR | `[{"cidr": "10.0.0.0/8"}]` | IP in range |
| `$or` | `"$or": [{...}, {...}]` | OR across fields |

Test with **Test event pattern** in the console or `aws events test-event-pattern`. Targets: **SNS**, **Lambda**, **SSM Automation**, **Step Functions**.

## Security and cost

- **One copy of management events per Region is free** (event history and the first trail). Extra trails, data events, Insights and Lake are **paid**.
- Alarm on tampering: `StopLogging`, `DeleteTrail`, `UpdateTrail`, `PutEventSelectors`.

## Commands

```bash
# Last 90 days, free: who terminated instances?
aws cloudtrail lookup-events --lookup-attributes AttributeKey=EventName,AttributeValue=TerminateInstances --max-results 5

# Multi-Region trail with integrity validation, then start it
aws cloudtrail create-trail --name lab-trail --s3-bucket-name $TRAIL_BUCKET --is-multi-region-trail --enable-log-file-validation
aws cloudtrail start-logging --name lab-trail

# Add S3 data events for one bucket
aws cloudtrail put-event-selectors --trail-name lab-trail --advanced-event-selectors \
  '[{"FieldSelectors":[{"Field":"eventCategory","Equals":["Data"]},{"Field":"resources.type","Equals":["AWS::S3::Object"]},{"Field":"resources.ARN","StartsWith":["arn:aws:s3:::my-bucket/"]}]}]'

# Prove the logs weren't modified
aws cloudtrail validate-logs --trail-arn $TRAIL_ARN --start-time 2026-12-01T00:00:00Z
```

## Exam tips

| Requirement | Answer |
|---|---|
| Who deleted / changed this resource? | **CloudTrail** |
| Keep audit logs beyond 90 days | **Trail to S3** (+ Athena) or **CloudTrail Lake** |
| Log S3 object reads or Lambda invocations | **Data events** |
| Detect unusual API activity | **Insights events** (or GuardDuty for threats) |
| Prove logs weren't tampered with | **Log file integrity validation** |
| All accounts and Regions, members can't disable | **Organization trail**, multi-Region |
| React to a specific API call (root login, SG opened) | **EventBridge rule** with a CloudTrail pattern |
| Alarm on API activity | Trail → **CloudWatch Logs** → metric filter → alarm |

**Practice:** [week 2 exercises, Lab 6](../exercises.md#lab-6--cloudtrail-trail-integrity-and-an-alert-on-an-api-call-cloudtrail).
