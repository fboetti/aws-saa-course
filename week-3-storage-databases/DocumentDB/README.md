# MongoDB and Amazon DocumentDB

**MongoDB** is an open-source **document (NoSQL) database** that stores data as flexible, JSON-like documents (stored as **BSON**). **Amazon DocumentDB (with MongoDB compatibility)** is AWS's **fully managed document database** that implements the **MongoDB API**, so existing MongoDB drivers and tools work with little or no change.

> Exam shortcut: "**MongoDB** workload / JSON documents / flexible schema, managed on AWS" -> **DocumentDB**. See also [Aurora](../Aurora/README.md) (relational) and [RDS](../RDS/README.md).

## MongoDB basics

- **Document model**: Data is stored as **documents** (field/value pairs, nested objects and arrays) in **collections**, which live in **databases**. Roughly: table -> collection, row -> document, column -> field.
- **Schema-flexible**: Documents in the same collection can have different fields. No migrations to add a field.
- **Rich query language**: Filters, projections, aggregation pipeline, secondary indexes, geospatial and text queries.
- **Scaling**: **Replica sets** (HA, one primary + secondaries) and **sharding** (horizontal partitioning across shards).
- **Typical use cases**: Content management, catalogs, user profiles, mobile and web apps, and anything where the data is naturally a JSON object.
- **Where it runs**: Self-managed (on EC2, on-premises) or as the vendor service **MongoDB Atlas** (runs on AWS, Azure, GCP).

Example document:

```json
{
  "_id": "u-1001",
  "name": "Ada",
  "orders": [{ "sku": "A1", "qty": 2 }, { "sku": "B7", "qty": 1 }]
}
```

## Amazon DocumentDB

### What it is

- **Fully managed**: AWS handles provisioning, patching, backups, failure detection and recovery.
- **MongoDB-compatible** (API compatibility for MongoDB **3.6, 4.0, 5.0**, and newer versions as they are added). It is **not MongoDB itself**: AWS built its own engine that emulates the API, so some features differ or are missing.
- Architecture is **similar to Aurora**: compute is separated from a **distributed storage layer**.

### Architecture

- A **cluster** = one **primary (writer) instance** + up to **15 read replicas** + a **shared cluster volume**.
- **Storage**: **6 copies** of the data across **3 AZs**, **auto-grows in 10 GB steps up to 128 TiB** (pay for what you use).
- **Self-healing** storage, with continuous backup to **S3**.
- Replicas read the **same storage** (no data copy), replica lag is typically **under 100 ms**.
- **Failover**: A replica is promoted to primary, usually in **under 30 s**.
- Endpoints: **cluster (writer) endpoint**, **reader endpoint** (load-balanced across replicas), and per-instance endpoints.
- **Scaling**: Scale **compute** by changing instance class or adding replicas, and **reads** by adding replicas (up to 15). **Elastic Clusters** add **sharding** to scale writes and storage horizontally (up to petabytes, millions of reads/writes per second).
- Also available as **DocumentDB Serverless** (capacity measured in **DCUs**, scales automatically) for variable workloads.

### Instance-based vs Elastic clusters

DocumentDB offers two cluster types. You pick one at creation time.

| | **Instance-based cluster** | **Elastic cluster** |
|---|---|---|
| Model | **1 primary + up to 15 read replicas** sharing one storage volume | **Sharded**: data is split across multiple **shards**, each with its own compute and storage |
| Scaling | **Vertical** (bigger instance class) plus **read** scaling with replicas | **Horizontal** for **reads, writes and storage** (add shards / vCPUs) |
| Write scaling | **Single writer** only, limited by the primary's size | **Multiple writers** (one per shard), scales writes |
| Storage | Up to **128 TiB** | Up to **several PiB** |
| Capacity | You choose **instance classes** (or Serverless DCUs) | You choose **shard count** and **vCPUs per shard**, no instances to manage |
| Sharding | None (you cannot shard) | Needs a **shard key** per collection, chosen by you |
| Failover | Replica promoted in **under 30 s** | Handled per shard (shard instances are replicated across AZs) |
| MongoDB compat | Broader (3.6, 4.0, 5.0) | **MongoDB 5.0** API, a few features differ |
| Best for | Typical workloads, read-heavy apps, predictable size | **Very large** datasets and **high write throughput** (millions of reads/writes per second) |

- **Instance-based** = the default and simplest choice. Scale up, and out for reads only.
- **Elastic** = pick it when one writer or 128 TiB is not enough. Choose a good **shard key** to avoid hot shards.
- Instance-based clusters support **Global Clusters**, while Elastic clusters are a separate, sharded design.

### Features

| Feature | Detail |
|---|---|
| **Backups** | Continuous, automated, **point-in-time recovery** within the retention window (**1 to 35 days**), plus manual snapshots |
| **Encryption** | At rest with **KMS**, in transit with **TLS** (TLS is enabled by default) |
| **Network** | Runs **inside a VPC** only (no public endpoint), controlled by **security groups** and subnet groups |
| **Auth** | Database users and passwords, **IAM** for management, **Secrets Manager** integration |
| **Monitoring** | **CloudWatch** metrics, **CloudTrail** audit of API calls, **profiler** and **audit logs** exportable to CloudWatch Logs |
| **Global** | **Global Clusters**: one primary Region + up to **5 secondary Regions** (read-only), cross-Region replication typically **< 1 s** |
| **Change streams** | Capture item-level changes (for example to feed Lambda or analytics) |
| **Multi-AZ** | Replicas in other AZs give HA and failover targets |

### Limitations versus MongoDB

- **Not 100% compatible**: Some operators, commands and features are unsupported or behave differently. Always test your application.
- **VPC-only**: No public access, connect from inside the VPC, via VPN or Direct Connect, or through an SSH tunnel / bastion.
- **Versions lag**: Supports specific MongoDB API versions, not always the latest MongoDB release.
- **No self-managed access**: You cannot access the OS or tune the engine like on a self-hosted MongoDB.
- **AWS only**: MongoDB Atlas is multi-cloud, DocumentDB is not.

## MongoDB on EC2 vs DocumentDB vs Atlas

| | **Self-managed MongoDB (EC2)** | **Amazon DocumentDB** | **MongoDB Atlas** |
|---|---|---|---|
| Management | You do everything (patching, backups, HA) | **AWS-managed** | **Vendor-managed** |
| Compatibility | 100% (real MongoDB) | MongoDB **API** compatible | 100% (real MongoDB) |
| Scaling | Manual replica sets / sharding | Up to 15 replicas, Elastic Clusters | Auto scaling, sharding |
| Storage | EBS you size | Auto-grows to **128 TiB** | Managed |
| Cloud | Anywhere | **AWS only** | AWS, Azure, GCP |
| Best for | Full control, latest features | **AWS-native**, low ops, IAM/VPC/KMS integration | Latest MongoDB features, multi-cloud |

## DocumentDB vs other AWS databases

| Need | Service |
|---|---|
| MongoDB workloads, JSON documents, **flexible schema** | **DocumentDB** |
| Key-value / document at massive scale, **serverless**, single-digit ms, AWS-native API | [DynamoDB](../DynamoDB/README.md) |
| Relational SQL, joins, transactions | [Aurora](../Aurora/README.md) / [RDS](../RDS/README.md) |
| In-memory cache | [ElastiCache](../ElastiCache/README.md) |
| Durable Redis-compatible primary DB | [MemoryDB](../MemoryDB/README.md) |
| Full-text search and log analytics | [OpenSearch](../OpenSearch/README.md) |

## Migration

- Use **AWS DMS** (Database Migration Service) to migrate **MongoDB to DocumentDB**, with **CDC** (change data capture) for minimal downtime. See [DMS](../../week-6-advanced-networking-data/DataTransfer%20(services%20aggregator)/DMS/README.md).
- You can also use `mongodump` / `mongorestore` or `mongoexport` / `mongoimport` for small or offline migrations.
- Run the **DocumentDB compatibility tool** against your app's queries first to find unsupported features.

## Pricing

- **Instance hours** (On-Demand, per second with a 10-minute minimum) by instance class, or **DCU-hours** for Serverless.
- **Storage** (GB-month, only what is used) and **I/O** requests (or the **I/O-Optimized** configuration with no per-I/O charge, better for I/O-heavy workloads).
- **Backup storage** beyond the free amount (equal to cluster storage), and **data transfer** across Regions.

## Exam tips

- Keywords **MongoDB**, **JSON documents**, "migrate MongoDB to AWS with minimal changes" -> **DocumentDB**.
- Storage layout is the **same idea as Aurora**: **6 copies, 3 AZs, auto-grow to 128 TiB, up to 15 replicas, failover < 30 s**.
- DocumentDB is **VPC-only** and uses **KMS** and **TLS** for encryption.
- **Global Clusters** give cross-Region read replicas and DR, **Elastic Clusters** give sharding.
- **Instance-based** = single writer, scale up + read replicas. **Elastic** = sharded, scale writes and storage horizontally (PiB scale).
- If the question says **serverless, key-value, single-digit millisecond at any scale** -> **DynamoDB**, not DocumentDB.
- Need **100% MongoDB** features or multi-cloud -> **MongoDB Atlas** (or MongoDB on EC2).
