# AWS Regions

A **region** is a separate geographical area containing multiple Availability Zones.
Every resource you launch - an EC2 instance, an S3 bucket, a database - lives in exactly
one region.

## Anatomy of a region name

`eu-north-1` = `<geo>`-`<place>`-`<number>`

| Part    | Example | Meaning                                      |
|---------|---------|----------------------------------------------|
| `eu`    | geo     | Geographic area: `us`, `eu`, `ap`, `sa`, `ca`, `me`, `af` |
| `north` | place   | Directional qualifier inside that area       |
| `1`     | number  | Sequence number, for areas with several regions (`us-east-1`, `us-east-2`) |

The **region code** (`eu-north-1`) is what you put in `AWS_DEFAULT_REGION`, in Terraform
`provider "aws" { region = ... }`, and in resource ARNs.

The **console name** (`Europe (Stockholm)`) is only for humans.

## What a region guarantees

- **Data residency** - data stored in the region stays in that geographic area unless you
  choose otherwise. This is the driver behind sovereignty and compliance requirements.
- **Service isolation** - an outage or an API throttle in one region does not affect
  another.
- **Independent pricing** - AWS prices services per region, so the same EC2 instance type
  costs different amounts in `us-east-1` versus `ap-southeast-3`.

## Global services (not tied to one region)

Most services are **regional**: resources live in one region and are invisible from another.
A few are **global** (one control plane for the whole account/partition) or **edge-based**.

| Service | Scope | Notes |
|---|---|---|
| **IAM** | Global | Users, groups, roles, policies are shared by all regions. Its endpoint is `iam.amazonaws.com` |
| **AWS Organizations** | Global | Control plane is in `us-east-1`. SCPs apply across regions |
| **Route 53** | Global | Hosted zones and DNS records are global. Health checks are too |
| **CloudFront** | Global (edge) | Distributions are global. ACM certificates used by it must be in `us-east-1` |
| **AWS WAF (for CloudFront)** | Global | Web ACLs with scope `CLOUDFRONT` must be created in `us-east-1` |
| **AWS Shield Advanced** | Global | Protects CloudFront and Route 53 globally |
| **Global Accelerator** | Global | Two static anycast IPs, API in `us-west-2` |
| **AWS Billing / Cost Explorer / Budgets** | Global | Console and data are account-wide |
| **AWS Artifact** | Global | Compliance reports |
| **IAM Identity Center (SSO)** | One home region | Enabled in a single region you choose, access is account-wide |
| **S3 bucket names** | Global namespace | The bucket itself is **regional**. Only the name must be globally unique |
| **DynamoDB Global Tables** | Multi-region | Replicated tables, each replica is regional |
| **Aurora Global Database** | Multi-region | One primary region, up to 5 read-only secondary regions |

**Regional but often mistaken for global**: S3 buckets, EC2 AMIs, EBS snapshots, VPCs,
key pairs, KMS keys, security groups, Lambda functions, SNS topics, SQS queues.

**Not in a region at all**
- **Edge locations** - the CloudFront / Route 53 / Global Accelerator points of presence
  that sit in front of regions (hundreds of them worldwide).

## Choosing a region (a typical exam question)

Weigh these factors in roughly this order:

1. **Compliance / data residency** - does the law require the data to stay in a country or
   bloc (GDPR, data localization)? If yes, this decides the region for you.
2. **Proximity to users** - lower latency. Pick the region closest to the majority of
   traffic.
3. **Service availability** - not every AWS service launches in every region at the same
   time. Verify with the [AWS Regional Services list](https://aws.amazon.com/about-aws/global-infrastructure/regional-product-services/).
4. **Cost** - prices vary by region; `us-east-1` is usually the cheapest.
5. **Resilience strategy** - the primary region must have at least two AZs (all current
   regions do) if you want multi-AZ designs.

## Region opt-in

Regions launched **after March 20, 2019** are **disabled by default** and must be enabled per
account before use. Regions launched earlier are enabled by default.

| `OptInStatus` | Meaning |
|---|---|
| `opt-in-not-required` | Enabled by default (older regions) |
| `not-opted-in` | Opt-in region, not enabled yet: unusable |
| `opted-in` | Opt-in region, enabled: usable |

**Does it cost anything? No.** Enabling (or disabling) a region has **no fee**. You are billed
only for resources and usage inside that region, at that region's prices (opt-in regions are
often a bit pricier than `us-east-1`). An enabled region with no resources costs $0.

Things to know:
- Enabling takes a few minutes up to ~1 hour (status `ENABLING`).
- Only the **root user** or a principal with `account:EnableRegion` / `account:DisableRegion`
  can do it. In an Organization, the management account can do it for member accounts.
- To block regions you don't want used, even enabled ones, use an
  [SCP](../../IAM/03-permission-boundaries-scps.md#service-control-policies-scps).

```bash
aws account enable-region --region-name af-south-1
aws account list-regions --region-opt-status-contains ENABLED ENABLED_BY_DEFAULT
```

## Useful commands

```bash
# List regions with their opt-in status
aws ec2 describe-regions --all-regions \
  --query "Regions[?OptInStatus!='opt-in-not-required'].[RegionName,OptInStatus]" \
  --output table

# What is the current region?
aws configure get region
echo $AWS_REGION

# Per-region service availability
aws ec2 describe-regions --region-names eu-north-1 us-east-1
```

## Exam traps

- **Opt-in is NOT needed for most regions.** Only regions launched **after March 20, 2019**
  (e.g. `af-south-1`, `ap-east-1`, `me-south-1`, `eu-south-1`, `ap-southeast-3`) are disabled
  by default. Older ones (Frankfurt, Tokyo, Sydney, Mumbai, Sao Paulo...) work out of the box.
  Statements claiming "all regions except us-east-1/us-west-2/eu-west-1 need opt-in" are false.
- **Opting in is free**, you only pay for the resources you create there.
- A resource is regional by default; "global" resources (IAM users, Route 53 hosted zones,
  CloudFront distributions) are exceptions you have to memorize (see the table above).
- An S3 bucket **name** is global but the bucket is **regional**.
- ACM certificates for CloudFront and WAF web ACLs for CloudFront must be in **`us-east-1`**.
- Moving between regions means **copying or replicating** - there is no automatic
  cross-region movement of data.

Next: [Availability Zones](../availability-zones/README.md)
