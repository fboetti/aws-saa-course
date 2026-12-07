# Cost management & optimization

> Exam shortcut: "**alert when spend exceeds**" -> **Budgets**. "**analyze / forecast past spend**" -> **Cost Explorer**. "**detailed line items**" -> **Cost and Usage Report (CUR)**. "**right-size**" -> **Compute Optimizer**. "**estimate before deploying**" -> **Pricing Calculator**. "**cost by project/team**" -> **cost allocation tags**.

## Tools

| Tool | What it does |
|---|---|
| **Cost Explorer** | Visualize and **forecast** cost/usage (up to 12 months), filter by service, tag, account. **RI / Savings Plans recommendations**. |
| **AWS Budgets** | **Cost, usage, RI/SP coverage & utilization** budgets with **alerts** (SNS/email) and **actions** (apply IAM/SCP, stop EC2/RDS). |
| **Cost and Usage Report (CUR)** | Most granular data, delivered to **S3**, query with **Athena/QuickSight**. |
| **Cost Anomaly Detection** | ML-based detection of **unexpected spend**. |
| **Cost allocation tags** | **AWS-generated** (`aws:createdBy`) and **user-defined** tags; must be **activated** in Billing. Enforce with **Organizations tag policies**. |
| **Pricing Calculator** | **Estimate** the cost of an architecture before building it. |
| **Trusted Advisor** | Checks on **cost, security, fault tolerance, performance, limits** (full set needs Business/Enterprise support). |
| [**Compute Optimizer**](../ComputeOptimizer/README.md) | **Right-sizing** recommendations (EC2, EBS, Lambda, ASG). |
| **Billing / Free Tier alerts** | CloudWatch billing alarm (**us-east-1**). |

## Pricing models (compute)

| Model | Discount | Commitment | Use |
|---|---|---|---|
| **On-Demand** | 0 | none | Short, unpredictable |
| **Reserved Instances** (Standard / Convertible) | up to ~72% | 1 or 3 years | **Steady-state**, specific instance |
| **Compute Savings Plans** | up to ~66% | $/hour 1-3 years | **Flexible** across EC2, Fargate, Lambda, any Region/family |
| **EC2 Instance Savings Plans** | up to ~72% | 1-3 years | One family in one Region |
| **Spot** | up to ~90% | none, **can be interrupted (2-min notice)** | **Fault-tolerant**, batch, stateless |
| **Dedicated Hosts** | - | On-demand / reserved | **BYOL**, compliance |
| **Capacity Reservations** | 0 | none | Guarantee capacity in an AZ |

Details: [EC2/purchasing-options.md](../../week-4-compute-decoupling/EC2/purchasing-options.md).

## Common cost levers

- **S3**: **lifecycle** rules, **Intelligent-Tiering**, Glacier classes ([S3/storage-classes.md](../../week-3-storage-databases/S3/storage-classes.md)).
- **Data transfer**: **in is free**; **out to internet**, **cross-AZ** and **cross-Region** cost money. Use **VPC endpoints**, **CloudFront**, keep traffic **in the same AZ**.
- **NAT Gateway**: hourly + per-GB. Use **S3/DynamoDB gateway endpoints** (free) to avoid NAT charges; one NAT per AZ for HA vs cost.
- **Idle resources**: unattached **EBS**, idle **ELB**, unused **Elastic IPs** (public IPv4 now charged), stopped-but-provisioned **RDS**.
- **Serverless** (Lambda, DynamoDB on-demand, Aurora Serverless) for spiky loads; **Graviton** for ~20% better price/performance.
- **Support plans**: Basic, Developer, Business, Enterprise On-Ramp, Enterprise.
