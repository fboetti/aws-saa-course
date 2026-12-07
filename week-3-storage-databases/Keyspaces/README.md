# Amazon Keyspaces (for Apache Cassandra)

**Amazon Keyspaces** is a **serverless, fully managed, Apache Cassandra-compatible** database. You run your existing **Cassandra Query Language (CQL)** code, drivers and tools, without managing Cassandra nodes, patching or scaling.

> Exam shortcut: "**Cassandra**" / "**CQL**" / wide-column NoSQL, managed on AWS -> **Keyspaces**. For AWS-native key-value see [DynamoDB](../DynamoDB/README.md), for MongoDB see [DocumentDB](../DocumentDB/README.md).

## Apache Cassandra basics

- Open-source, **distributed wide-column** NoSQL database built for **high write throughput**, **linear scaling** and **no single point of failure** (peer-to-peer ring, no leader).
- Queried with **CQL**, a SQL-like language (no joins, limited aggregations).
- Data is organized as **keyspace -> table -> rows**, each row has a **partition key** (plus optional **clustering columns** that sort rows inside the partition).
- Typical use cases: **IoT and time-series**, messaging, user activity feeds, telemetry, fraud signals, large-scale **write-heavy** apps.

| Cassandra term | Meaning | Rough SQL equivalent |
|---|---|---|
| **Keyspace** | Top-level namespace, defines replication | Database / schema |
| **Table** | Rows with a defined schema | Table |
| **Partition key** | Decides which node/partition holds the row | Hash key |
| **Clustering column** | Sorts rows within a partition | Sort key |

```sql
CREATE TABLE sensors.readings (
  device_id  text,
  ts         timestamp,
  temp       double,
  PRIMARY KEY ((device_id), ts)   -- partition key, clustering column
) WITH CLUSTERING ORDER BY (ts DESC);
```

## Amazon Keyspaces

### What it is

- **Serverless**: No clusters or nodes. Tables **scale up and down automatically** and you pay for what you use.
- **Cassandra compatible**: Uses **CQL v3.11** and the standard Cassandra **drivers** (port **9142**, **TLS** required).
- **Data replicated 3 times** across **3 AZs** in a Region, with built-in HA (no repair, compaction or ring management for you).
- **Single-digit millisecond** latency at any scale, with virtually unlimited throughput and table size.
- **Not Cassandra itself**: Keyspaces is an AWS-built service that implements the Cassandra API, so a few features are unsupported or differ.

### Capacity modes

| | **On-Demand** | **Provisioned** |
|---|---|---|
| You set | Nothing | **RCUs** and **WCUs** (optional **auto scaling**) |
| Billing | Per read/write request | Per provisioned capacity-hour |
| Best for | **Unpredictable** or new workloads | **Predictable** traffic, cheapest at steady load |

- Same idea as [DynamoDB capacity modes](../DynamoDB/README.md#capacity-modes). Throttled requests return a **capacity exceeded** error, retry with **exponential backoff**.
- **Read units**: **LOCAL_QUORUM** reads and **LOCAL_ONE** (eventually consistent) reads are supported, with different costs.
- **Write units**: Writes are always replicated to 3 AZs.

### Features

| Feature | Detail |
|---|---|
| **PITR** | **Point-in-time recovery** to any second in the last **35 days** (must be enabled), restores into a **new table** |
| **On-demand backups** | Manual full backups through **AWS Backup** |
| **TTL** | Per-row or per-column expiry, expired data is removed automatically at no cost |
| **Multi-Region replication** | **Multi-Region tables** with **active-active** writes, **last writer wins** |
| **Encryption** | At rest always on (**KMS**: AWS owned or customer managed key), **TLS** in transit |
| **Auth** | **IAM** (access keys / SigV4 plugin or **service-specific credentials**) |
| **Network** | Public endpoint or **VPC interface endpoint** (PrivateLink) for private access |
| **Monitoring** | **CloudWatch** metrics, **CloudTrail** for API and DDL audit |
| **Change data capture** | **CDC streams** of row changes (similar to DynamoDB Streams) |
| **Integration** | Works with **Lambda**, **Glue**, **Spark** (Keyspaces connector), **AWS SDKs** and **cqlsh** |

### Limitations versus Cassandra

- **Not 100% compatible**: Some CQL features and cluster-level operations are unsupported (no node/ring access, no custom replication strategy, limited **lightweight transactions** and **batch** behavior, no user-defined functions).
- **Managed schema operations**: Table creation and changes are **asynchronous**, wait for the table to become active.
- **Limits**: Row size up to **1 MB** and requests are billed per row, partition key design still matters.
- **AWS only**: Cannot run on-premises or other clouds.

## Keyspaces vs DynamoDB vs self-managed Cassandra

| | **Keyspaces** | **DynamoDB** | **Cassandra on EC2** |
|---|---|---|---|
| API | **CQL** (Cassandra) | DynamoDB API / PartiQL | CQL (100% Cassandra) |
| Management | **Serverless** | **Serverless** | You manage nodes, repair, upgrades |
| Data model | Wide-column | Key-value / document | Wide-column |
| Best for | **Existing Cassandra** apps moving to AWS | **New** AWS-native apps | Full control, full feature set |
| Scaling | Automatic | Automatic | Add nodes manually |

- **Choose Keyspaces** to **lift and shift Cassandra** with little code change and no ops.
- **Choose DynamoDB** for new apps when you do not need CQL.

## Migration

- Use `cqlsh COPY`, the **Spark Cassandra connector**, or **AWS Glue** to move data into Keyspaces.
- **AWS DMS** supports Cassandra sources/targets for ongoing replication, see [DMS](../../week-6-advanced-networking-data/DataTransfer%20(services%20aggregator)/DMS/README.md).
- Point existing drivers at the Keyspaces **regional endpoint** and switch to TLS and IAM credentials.

## Pricing

- **Reads and writes**: Per request unit (On-Demand) or per provisioned RCU/WCU-hour.
- **Storage**: Per GB-month, only what you use.
- **Extras**: PITR backup storage, Multi-Region replicated writes, data transfer, TTL deletes are free.

## Exam tips

- Keywords **Cassandra**, **CQL**, **wide-column** -> **Keyspaces**.
- **Serverless and Cassandra-compatible**, migrate Cassandra to AWS with **minimal changes** -> **Keyspaces**.
- Data is **replicated 3 times across 3 AZs**, **PITR up to 35 days**, **TLS always required**, **encrypted at rest** by default.
- **Capacity modes** are **On-Demand** (spiky) or **Provisioned + auto scaling** (steady), just like DynamoDB.
- Need **joins / SQL** -> RDS/Aurora, **MongoDB** -> DocumentDB, **AWS-native key-value** -> DynamoDB.
