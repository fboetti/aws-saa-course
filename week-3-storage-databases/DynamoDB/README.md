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

## Anatomy of a DynamoDB table

A table is made of **items**, and each item is made of **attributes**. Only the **primary key** attributes are mandatory and fixed, everything else is free-form.

Example table `Orders` (partition key `CustomerId`, sort key `OrderDate`):

```
                  PRIMARY KEY
        ┌───────────────┬──────────────┐
        │ Partition key │   Sort key   │        Other attributes (schema-less)
        │  CustomerId   │  OrderDate   │
        ├───────────────┼──────────────┼───────────────────────────────────────────────┐
Item 1  │ c-100         │ 2026-01-05   │ Total: 40   Status: "SHIPPED"                 │
Item 2  │ c-100         │ 2026-03-17   │ Total: 15   Items: [{sku:"A1", qty:2}]        │
Item 3  │ c-200         │ 2026-02-01   │ Total: 99   Coupon: "WELCOME"  Gift: true     │
        └───────────────┴──────────────┴───────────────────────────────────────────────┘
```

- **Partition key** (hash key) decides **which partition** stores the item.
- **Sort key** (range key) orders items **inside** the partition, so `c-100` items are stored together and sorted by date.
- The **full primary key must be unique** per item (partition key alone, or partition key + sort key).
- Items 1 to 3 have **different non-key attributes**, which is fine (no schema).
- Each item is limited to **400 KB** (names + values of all attributes).

### What happens inside

1. A request reaches the DynamoDB **request router**, which authenticates it (IAM) and checks capacity.
2. The router **hashes the partition key** to locate the right **partition**.
3. A **partition** is a slice of the table backed by **SSD storage**, with a limit of about **10 GB** of data and **3,000 RCU / 1,000 WCU**. DynamoDB **splits partitions automatically** as data or throughput grows.
4. Each partition is **replicated to 3 AZs**. One replica is the **leader** (handles writes and strongly consistent reads), the other two are followers. A write is acknowledged once **2 of 3** replicas have it (a quorum).
5. **Eventually consistent reads** can be served by any replica (so they may lag slightly), **strongly consistent reads** go to the leader.
6. Inside a partition, items with the same partition key are kept in **sort key order** (B-tree), which makes `Query` with a sort key condition cheap.

Consequences:

- Throughput is **spread across partitions**, so a key that gets all the traffic creates a **hot partition** and throttling, even if the table's total capacity is fine.
- A **Query** touches **one partition key**, a **Scan** touches **every partition**.
- You never see partitions, DynamoDB manages splits and placement for you (**adaptive capacity** also shifts throughput to hot partitions).

### Automatic partitioning and primary keys

DynamoDB creates and manages partitions for you. You never choose their number, the **primary key** is what drives how data and traffic are spread.

**When does DynamoDB add partitions?**

- **Data size**: A partition holds about **10 GB**. When it fills, it **splits** in two.
- **Throughput**: A partition serves about **3,000 RCU / 1,000 WCU**. If provisioned (or On-Demand peak) throughput needs more, it splits.
- Splits are **automatic and online** (no downtime). Partitions are **not merged back** when the table shrinks, which is why capacity per partition can end up lower than expected.
- An **On-Demand** table starts with a few partitions and grows with your traffic. A new table with a heavy first burst can still throttle briefly.

**How the primary key picks the partition**

| Key type | Placement | Query options |
|---|---|---|
| **Partition key only** (simple) | `hash(partition key)` -> partition. Items are spread **randomly and evenly**. | `GetItem` by exact key only. No range queries. |
| **Partition key + sort key** (composite) | `hash(partition key)` -> partition. Items with the **same partition key** stay **together, sorted by sort key**. | `Query` with `=` on partition key and `=`, `<`, `>`, `between`, `begins_with` on sort key. |

- The **hash** is what spreads items, so partition keys with **many distinct, evenly accessed values** (user ID, order ID, device ID) scale best.
- All items sharing one partition key live in the **same partition** (an **item collection**). With a **LSI** that collection is capped at **10 GB**.
- Keys **cannot be changed** after creation. To change them, create a new table and migrate.

**Good vs bad partition keys**

| Key | Verdict | Why |
|---|---|---|
| `UserId`, `OrderId`, `DeviceId` | Good | Many values, traffic spread out |
| `Status` (`OPEN`/`CLOSED`), `Country`, today's date | Bad | Few values, one **hot partition** takes all traffic |
| `Date` as partition key for time-series | Bad | All current writes hit today's partition. Use `DeviceId` as partition key and the **timestamp as sort key** |

**Fixing a hot key**

- **Write sharding**: Append a suffix, for example `2026-03-17#0` to `2026-03-17#9`, and query all 10 and merge (or use a calculated suffix from another attribute).
- **Adaptive capacity** automatically **shifts throughput to hot partitions** and can isolate a hot item, but it cannot exceed the **per-partition limit** (3,000 RCU / 1,000 WCU) for a single key.
- Put a cache (**DAX**) in front of hot **reads**.

### Anatomy of an item in JSON

DynamoDB's low-level API wraps each value with a **type descriptor**: `S` string, `N` number (sent as a string), `B` binary, `BOOL`, `NULL`, `SS`/`NS`/`BS` sets, `L` list, `M` map.

```json
{
  "CustomerId": { "S": "c-100" },
  "OrderDate":  { "S": "2026-03-17" },
  "Total":      { "N": "15" },
  "Items": { "L": [
    { "M": { "sku": { "S": "A1" }, "qty": { "N": "2" } } }
  ]},
  "Gift": { "BOOL": false }
}
```

SDK high-level clients (for example boto3 `resource`) hide these descriptors and let you use plain Python/JSON types.

## Capacity modes

| | **On-Demand** | **Provisioned** |
|---|---|---|
| You set | Nothing | **RCU** and **WCU** (optionally with **auto scaling**) |
| Scaling | Instant, pay per request | Auto scaling follows a target utilization, throttles if exceeded |
| Best for | **Unpredictable** or spiky traffic, new tables | **Predictable** traffic, cheapest at steady load (supports **Reserved capacity**) |
| Billing | Per read/write request unit | Per provisioned RCU/WCU-hour |

- **1 RCU** = one **strongly consistent** read/s of up to **4 KB** (or **2 eventually consistent** reads/s). **Transactional** reads cost **2x**.
- **1 WCU** = one write/s of up to **1 KB**. **Transactional** writes cost **2x**.
- Exceeding provisioned capacity gives **ProvisionedThroughputExceededException** (throttling). Fix with **exponential backoff**, a better key, or more capacity. See [exponential backoff](../../week-1-foundations-identity/API/04-exponential-backoff.md).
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

### Query vs Scan

| | **Query** | **Scan** |
|---|---|---|
| Reads | Items of **one partition key** (optionally a sort key range) | **Every item** in the table or index |
| Requires | **Partition key `=`** (mandatory) | Nothing |
| Sort key condition | `=`, `<`, `<=`, `>`, `>=`, `between`, `begins_with` | n/a |
| Cost | Capacity for items **read** in that one partition | Capacity for **all items scanned** (filters do **not** reduce it) |
| Speed | Fast, scales with result size | Slow, grows with table size |
| Order | Sorted by sort key (`ScanIndexForward=false` for descending) | No guaranteed order |
| Works on | Table, **LSI**, **GSI** | Table, LSI, GSI |
| Use for | Normal access patterns | Rare jobs: exports, migrations, small tables |

- **Filter expressions** (both operations) are applied **after** reading, so you still **pay for the read items** and the 1 MB page limit applies before filtering. Put the selective condition in the **key condition** instead.
- **Projection expressions** return only some attributes (saves bandwidth, not read capacity).
- **Pagination**: Each call returns at most **1 MB** plus a `LastEvaluatedKey`. Pass it as `ExclusiveStartKey` to get the next page. `Limit` caps items evaluated per call.
- **Parallel Scan**: Split a scan into **segments** (`Segment` / `TotalSegments`) and run workers concurrently. Faster, but consumes capacity quickly and can **throttle** other traffic.
- **Reducing Scan impact**: Use smaller pages (`Limit`) with pauses, scan a **GSI** that holds only the needed items, or **export to S3** and query with [Athena](../../week-6-advanced-networking-data/Athena/README.md) instead.
- To query by a different attribute, add a **GSI** rather than scanning. Never use Scan for a repeated access pattern.

```bash
# Query: all orders for one customer in 2026, newest first
aws dynamodb query --table-name Orders \
  --key-condition-expression "CustomerId = :c AND begins_with(OrderDate, :y)" \
  --expression-attribute-values '{":c":{"S":"c-100"},":y":{"S":"2026"}}' \
  --no-scan-index-forward

# Scan: reads the whole table, filter only trims the response
aws dynamodb scan --table-name Orders \
  --filter-expression "Total > :t" \
  --expression-attribute-values '{":t":{"N":"50"}}'
```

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
- **Export to S3** (from PITR, no capacity used) and **Import from S3** (CSV, JSON, Ion) for analytics with [Athena](../../week-6-advanced-networking-data/Athena/README.md) or loading data.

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
- **Query** needs the partition key and is cheap. **Scan** reads everything and **filters don't save capacity**. Avoid Scan, use a **GSI** or **parallel scan** if unavoidable.
- **Different query pattern** -> add a **GSI** (anytime). **LSI** only at table creation.
- **Large items (over 400 KB)** -> store in **S3** and keep a pointer in DynamoDB.
- Needs **joins / complex SQL** -> not DynamoDB, use **RDS/Aurora**.
