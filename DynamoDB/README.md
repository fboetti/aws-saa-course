# Amazon DynamoDB

**Amazon DynamoDB** is AWS's **fully managed, serverless NoSQL key-value and document database**. It delivers **single-digit millisecond** latency at any scale, with no servers, patching or capacity planning required. Data is stored across **multiple AZs** automatically.

> Exam shortcut: "**serverless**, key-value, massive scale, single-digit ms, millions of requests per second" -> **DynamoDB**. For MongoDB workloads see [DocumentDB](../DocumentDB/README.md), for SQL see [Aurora](../Aurora/README.md) / [RDS](../RDS/README.md).

## Data model

- **Table**: Collection of items. There are **no servers or instances** to size, you just create a table.
- **Item**: A row (max **400 KB**). Items in a table can have different attributes (schema-less except for the key).
- **Attribute**: A field. Types: scalar (string, number, binary, boolean, null), **set**, and **document** types (**list**, **map**).
- **Primary key** (set at creation, cannot change):
  - **Partition key** (simple): One attribute, hashed to pick the physical partition.
  - **Partition key + sort key** (composite): Items with the same partition key are stored together, sorted by the sort key, which allows range queries (`begins_with`, `between`, `<`, `>`).
- **Partitioning**: Data is spread over partitions by the partition key hash. Pick a **high-cardinality** key to avoid **hot partitions**.

## Capacity modes

| | **On-Demand** | **Provisioned** |
|---|---|---|
| You set | Nothing | **RCU** and **WCU** (optionally with **auto scaling**) |
| Scaling | Instant, pay per request | Auto scaling follows a target utilization, throttles if exceeded |
| Best for | **Unpredictable** or spiky traffic, new tables | **Predictable** traffic, cheapest at steady load (supports **Reserved capacity**) |
| Billing | Per read/write request unit | Per provisioned RCU/WCU-hour |

- **1 RCU** = one **strongly consistent** read/s of up to **4 KB** (or **2 eventually consistent** reads/s). **Transactional** reads cost **2x**.
- **1 WCU** = one write/s of up to **1 KB**. **Transactional** writes cost **2x**.
- Exceeding provisioned capacity gives **ProvisionedThroughputExceededException** (throttling). Fix with **exponential backoff**, a better key, or more capacity. See [exponential backoff](../API/exponential-backoff.md).
- You can switch between modes (limited to once per 24 h).

## Table classes

- **Standard**: Default, best for frequently accessed data.
- **Standard-IA** (Infrequent Access): About **60% lower storage cost**, higher read/write cost. For rarely accessed data (logs, old history).

## Reading data

- **Consistency**: **Eventually consistent** (default, cheaper, may be stale for ~1 s) or **strongly consistent** (latest data, 2x cost, not available on **GSIs** or global table replicas).
- **GetItem / BatchGetItem**: Fetch by full primary key.
- **Query**: Partition key (+ optional sort key condition). Efficient.
- **Scan**: Reads the **whole table**, then filters. Slow and expensive, avoid on big tables (use **parallel scan**, **filters** and **pagination** if you must).
- Results are **paginated** (1 MB per call).

## Secondary indexes

| | **LSI** (Local) | **GSI** (Global) |
|---|---|---|
| Partition key | **Same** as the table | **Different** (any attribute) |
| Sort key | Different | Different (optional) |
| When created | **Only at table creation** | **Anytime** |
| Capacity | Shares the table's | **Own RCU/WCU** |
| Consistency | Strong or eventual | **Eventual only** |
| Limit | **5** per table, **10 GB** per partition key | **20** per table |

- A throttled GSI can **throttle writes to the base table**, so size it carefully.

## Features

| Feature | Detail |
|---|---|
| **DAX** | **DynamoDB Accelerator**, in-memory cache, **microsecond** reads, API compatible, **write-through**. Only helps **eventually consistent reads**. Not for write-heavy or strongly consistent workloads. |
| **TTL** | Per-item expiry timestamp (epoch). Items are deleted **free of charge** in the background (usually within days), and deletions show in Streams. |
| **Streams** | Ordered log of item changes for **24 h**. Triggers **Lambda**, feeds analytics, replication, audit. View types: keys only, new image, old image, both. |
| **Kinesis Data Streams** | Alternative stream destination with **longer retention (up to 1 year)** and more consumers. |
| **Transactions** | **ACID** across multiple items/tables (`TransactWriteItems`, `TransactGetItems`, up to 100 items), 2x capacity cost. |
| **Conditional writes** | Write only if a condition is true (**optimistic locking**, avoids overwrites). |
| **Batch operations** | `BatchGetItem` (100 items), `BatchWriteItem` (25 items), partial failures possible. |
| **PartiQL** | SQL-compatible query language for DynamoDB. |

## Global tables

- **Multi-Region, multi-active** replication: every Region replica accepts **reads and writes**.
- Typical replication latency **under 1 s**. Conflict resolution is **last writer wins**.
- Requires **Streams** enabled. Gives **low-latency global access** and **DR** (RPO/RTO near zero).

## Backup and recovery

- **PITR** (Point-in-Time Recovery): Continuous backups, restore to any second in the last **35 days** (off by default). Restore always creates a **new table**.
- **On-demand backups**: Manual full backups, kept until deleted, no performance impact. Can be managed by **AWS Backup** (cross-Region/account copies).
- **Export to S3** (from PITR, no capacity used) and **Import from S3** (CSV, JSON, Ion) for analytics with [Athena](../Athena/README.md) or loading data.

## Security

- **IAM** for access control, with **fine-grained access** using condition keys (`dynamodb:LeadingKeys` for row-level, `dynamodb:Attributes` for column-level).
- **Encryption at rest** always on (**KMS**: AWS owned, AWS managed, or customer managed key), **TLS** in transit.
- **VPC gateway endpoint** for private access (no internet needed, no charge).
- **CloudTrail** logs API calls, **CloudWatch** has metrics and alarms (throttling, consumed capacity).

## DynamoDB vs other databases

| Need | Service |
|---|---|
| **Serverless** key-value / document, any scale, single-digit ms | **DynamoDB** |
| MongoDB-compatible documents | [DocumentDB](../DocumentDB/README.md) |
| Relational, joins, complex queries, ACID | [Aurora](../Aurora/README.md) / [RDS](../RDS/README.md) |
| Microsecond cache in front of DynamoDB | **DAX** |
| General in-memory cache | [ElastiCache](../ElastiCache/README.md) |
| Durable Redis-compatible primary DB | [MemoryDB](../MemoryDB/README.md) |
| Search and log analytics | [OpenSearch](../OpenSearch/README.md) |
| Large objects (over 400 KB) | Store in **S3**, keep the **S3 key** in DynamoDB |

## Design tips

- **Model for access patterns first** (not normalized like SQL). Often **one table** with composite keys serves several patterns.
- Choose a **high-cardinality partition key** to spread load evenly (for example `userId`, not `status`). Add a random/calculated suffix (**write sharding**) for hot keys.
- Prefer **Query** over **Scan**, and **GSIs** for extra access patterns.
- Keep items **small**, put big blobs in **S3**.
- Use **projection expressions** to read only the attributes needed.

## Pricing

- **Reads/writes**: Per request unit (On-Demand) or per provisioned RCU/WCU-hour.
- **Storage**: Per GB-month (first **25 GB free**), cheaper in Standard-IA.
- **Extras**: Global tables (replicated writes), PITR and backups, Streams reads, DAX nodes, data transfer out.

## Exam tips

- **Serverless, millisecond latency, scales to millions of requests/s** -> **DynamoDB**.
- **Unpredictable traffic** -> **On-Demand**. **Steady traffic** -> **Provisioned + auto scaling** (and reserved capacity).
- **Microsecond reads / cache** -> **DAX**. **React to changes** -> **Streams + Lambda**. **Auto-expire items** -> **TTL**.
- **Multi-Region active-active** -> **Global tables**. **Restore to a point in time** -> **PITR** (35 days, new table).
- **Throttling** -> check for **hot partitions**, use **exponential backoff**, add capacity or a better key.
- **Different query pattern** -> add a **GSI** (anytime). **LSI** only at table creation.
- **Large items (over 400 KB)** -> store in **S3** and keep a pointer in DynamoDB.
- Needs **joins / complex SQL** -> not DynamoDB, use **RDS/Aurora**.
