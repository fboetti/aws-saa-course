# Amazon Aurora

**Amazon Aurora** is AWS's cloud-native **relational database (SQL / OLTP)**, **MySQL- and PostgreSQL-compatible**. It is part of the RDS family (managed, same console and APIs) but has its own **distributed storage layer**. AWS claims up to **5x the throughput of standard MySQL** and **3x of standard PostgreSQL**, at about **1/10 the cost of commercial engines** (Oracle, SQL Server). See also the shorter section in [RDS](../RDS/README.md).

## Architecture: compute and storage are separated

- A **DB cluster** = one **writer (primary) instance** + 0 to **15 Aurora Replicas** (reader instances) + one **shared cluster volume**.
- **Cluster volume**: SSD-backed, spans **3 AZs** with **6 copies** of the data (2 per AZ). It **auto-grows in 10 GB steps up to 128 TiB**, and you pay only for what is used.
- **Quorum**: Writes need **4 of 6** copies, reads need **3 of 6**. Aurora tolerates the loss of **an entire AZ plus one more copy for reads** and **one AZ for writes** with no data loss.
- **Self-healing**: Storage continuously scans and repairs bad blocks/disks using the other copies, in 10 GB segments, in the background.
- Replicas read the **same storage**, so there is **no replication of data between instances**. Replica lag is typically **under 100 ms**, and adding a replica is fast (no data copy).
- **Failover**: A replica is promoted to writer, usually in **~30 s or less** (priority tiers 0 to 15 decide which replica wins). With no replica, Aurora creates a new instance, which takes longer (about 10 minutes).
- Even a **single-instance cluster** keeps 6 storage copies across 3 AZs, but compute is not redundant until you add a replica.

## Writer and reader instances

| | **Writer (primary)** | **Reader (Aurora Replica)** |
|---|---|---|
| Count | Exactly **1** per cluster (single-writer mode) | **0 to 15** |
| Operations | **Read and write** (DDL, DML) | **Read-only** (writes are rejected) |
| Storage | Writes to the shared cluster volume | Reads the **same** volume (no data copy, lag typically **< 100 ms**) |
| On failure | Replaced by a promoted reader (**~30 s or less**) | Removed from the reader endpoint, others keep serving |
| Reached via | **Cluster (writer) endpoint** | **Reader endpoint** (load-balanced) |

- Readers do double duty: **read scaling** and **failover targets** (HA). Classic RDS read replicas only scale reads.
- **Failover priority** (tier **0 to 15**, lowest wins) picks which reader is promoted. Ties go to the **largest instance**.
- Readers can be a **different size** than the writer, but keep them equal or larger so a promoted reader can handle the write load.
- Place readers in **different AZs** from the writer for resilience.
- Reader load balancing happens at **connection (DNS) level**, not per query. Long-lived connections can pile up on one reader.
- Replication to readers is **asynchronous in effect** (they see changes after the storage commit, so reads can be slightly stale).

## Provisioned vs Serverless

When you create an Aurora cluster you choose the **capacity type** for its instances: **Provisioned** (you pick a fixed instance class) or **Serverless v2** (you set a capacity range and Aurora scales within it).

| | **Provisioned** | **Serverless v2** |
|---|---|---|
| Capacity | Fixed **instance class** (for example `db.r6g.large`) | **ACU range** (min to max), scales automatically |
| Scaling | Manual resize (brief outage/failover) or add replicas | **Seconds**, in place, in small steps, no dropped connections |
| Billing | **Per instance-hour** (On-Demand or **Reserved**) | **Per ACU-second** actually used |
| Best for | **Steady, predictable** workloads | **Variable, spiky, unpredictable**, dev/test, new apps |
| Cost | Cheaper at constant high load (esp. with Reserved) | Cheaper when load fluctuates or idles |

- **Mixed clusters**: One cluster can contain **both** types. For example, a **provisioned writer** with **Serverless v2 readers** to absorb read spikes, or the reverse.
- **Switching** is possible by adding instances of the other type and failing over, with no data migration, because storage is shared and separate from compute.
- Serverless v2 supports the **same features** as provisioned: Multi-AZ, readers, Global Database, and so on. The minimum can be set low (down to **0 ACU** with auto-pause on supported versions), but a **higher minimum** keeps the buffer cache warm and gives faster scale-up.
- **Serverless v1** is the legacy version (scale to zero with cold starts, limited features). Prefer **v2**.

## Endpoints

| Endpoint | Points to | Use for |
|---|---|---|
| **Cluster (writer) endpoint** | Current **primary** instance (follows failover) | All writes, and reads that need the latest data |
| **Reader endpoint** | **Load-balances** across replicas (connection level) | Read scaling |
| **Custom endpoint** | A **chosen subset** of instances | Route analytics to big instances, other apps to small ones |
| **Instance endpoint** | One specific instance | Debugging, specific tuning |

Always connect through the **cluster/reader endpoints** (DNS) so failover is transparent. Cache DNS carefully, because a long TTL delays failover.

## Key features

- **Aurora Auto Scaling**: Adds/removes **replicas** based on a CloudWatch metric (CPU or connections), through Application Auto Scaling. It scales **reads**, not writes.
- **Aurora Serverless v2**: Capacity measured in **ACUs** (Aurora Capacity Units, ~2 GiB RAM each), scaling in **fine-grained steps within seconds** and in place, without dropping connections. It can mix with provisioned instances in one cluster. It suits **variable, unpredictable, or dev/test** workloads, and supports Multi-AZ, replicas, and Global Database. (Serverless **v1** is legacy.)
- **Aurora Global Database**: **One primary Region** (read/write) and up to **5 secondary Regions** (read-only). Storage-level replication, typically **under 1 second** of lag, with **no impact on primary performance**. Promote a secondary for **cross-Region DR**: **RPO ~1 s, RTO < 1 minute** (managed failover or unplanned). Secondaries can serve **local low-latency reads**, and **write forwarding** can send writes to the primary.
- **Backtrack** (**Aurora MySQL only**): **Rewind** the cluster to a point in time (up to **72 hours**) **in place, without restoring** from a backup. It is fast, and good for undoing a bad `DELETE` or `UPDATE`. It must be enabled at creation/restore time, and is not available on Global Database.
- **Cloning**: **Copy-on-write** clone of the cluster volume, created in minutes regardless of size, with extra storage only for changes. Good for **dev/test** and for running analytics on a copy of production.
- **Backups**: **Continuous and incremental**, retained **1 to 35 days**, with **no performance impact** and **PITR** (the restore creates a **new cluster**). Manual snapshots are kept until deleted.
- **Parallel Query** (Aurora MySQL): Pushes query processing down to the storage layer for faster analytic queries on fresh data.
- **Aurora Machine Learning**: Call **SageMaker** and **Comprehend** (and Bedrock) from SQL for predictions, sentiment, etc.
- **Data API** (Serverless): Run SQL over **HTTPS** with no persistent connections or drivers. Useful for **Lambda** and **AppSync**.
- **Zero-ETL integration with Redshift**: Near-real-time replication of transactional data into Redshift for analytics, with no pipeline to build.
- **Export to S3**: Export snapshot data to S3 in **Parquet** for Athena.
- **Aurora Multi-Master** (Aurora MySQL): Multiple writers. **Legacy**, no longer available for new clusters.
- **Database Activity Streams**: Near-real-time audit stream to **Kinesis**.
- **Babelfish for Aurora PostgreSQL**: Accepts **SQL Server** wire protocol and T-SQL, to ease **migration off SQL Server**.

## Aurora Global Database

A single Aurora database spanning **multiple Regions**, for **cross-Region disaster recovery** and **low-latency global reads**.

- **Topology**: **1 primary Region** (read/write cluster) + up to **5 secondary Regions** (read-only clusters, each with up to **16 readers**).
- **Replication**: Done by the **storage layer** (dedicated infrastructure), not by the DB engine. Typical lag is **under 1 second**, with **no impact on primary performance**.
- **Failover**:
  - **Unplanned** (Region outage): **detach and promote** a secondary to a standalone read/write cluster. **RPO ~1 s, RTO typically under 1 minute** (a few minutes in practice for app/DNS changes).
  - **Planned** (switchover/maintenance): **Managed switchover** swaps roles with **no data loss** (RPO 0).
- **Write forwarding**: Secondary clusters can **forward writes** to the primary, so apps can use a local endpoint.
- **Each Region has its own endpoints**. You must **repoint the app** (or use Route 53) after a failover.
- Works with **provisioned and Serverless v2**. Both engines supported (MySQL and PostgreSQL).
- **Not the same as a cross-Region read replica**: that one uses **engine-level** (binlog) replication with higher lag and manual promotion.
- **Exam**: "Cross-Region DR, RPO of seconds, RTO under a minute, local reads in other Regions" -> **Aurora Global Database**.

## RDS Data API

An **HTTPS (REST) endpoint** to run SQL against Aurora **without database connections, drivers, or being inside the VPC**.

- Calls: `ExecuteStatement`, `BatchExecuteStatement`, `BeginTransaction`, `CommitTransaction`, `RollbackTransaction` (via the AWS SDK, CLI, or the **Query Editor** in the console).
- **Auth**: **IAM** permissions on the cluster plus credentials in **Secrets Manager** (no DB password in code, no network path to the DB needed).
- **Why it matters**: Removes **connection management**, so it fits **Lambda** (no connection storms) and other **serverless** apps (**AppSync**, **Step Functions**) well.
- Calls are **stateless** and go over the **public AWS API endpoint** (or a **VPC interface endpoint** to keep traffic private). It adds some **latency** versus a native connection, so it is not for high-throughput, latency-critical workloads.
- Has **payload and result-size limits** (about 1 MiB per response), and supports **Aurora Serverless v2** and provisioned clusters on supported engine versions (must be **enabled** on the cluster).
- Alternatives for connection pooling: **RDS Proxy** (keeps the native driver, pools connections). Data API drops the driver entirely.
- **Exam**: "Lambda needs to query Aurora without managing connections or VPC access" -> **Data API** (or **RDS Proxy** if a native connection is required).

## Babelfish for Aurora PostgreSQL

A compatibility layer that lets **Aurora PostgreSQL** understand **Microsoft SQL Server** clients, to ease **migrating off SQL Server** with few application changes.

- **Speaks T-SQL** and the SQL Server **wire protocol (TDS)**, so existing SQL Server apps and drivers (ODBC, JDBC, .NET) can connect to Aurora, usually just by changing the **connection string**.
- The same cluster also accepts **native PostgreSQL** connections (**port 5432**), while **TDS** clients use **port 1433**. This allows a **gradual rewrite** of the app toward PostgreSQL.
- Supports many T-SQL features: **stored procedures, T-SQL syntax, SQL Server data types, and common functions**. Not everything is covered, so run the **Babelfish Compass** tool to assess compatibility and find unsupported features **before** migrating.
- **Benefits**: No **SQL Server licensing** costs, plus Aurora's HA, replicas, and backups.
- **Migration path**: Assess with **Compass**, convert the schema with **AWS SCT**, move data with **DMS**.
- **Cost**: Babelfish itself is **free** (open source, available on Aurora PostgreSQL and also RDS for PostgreSQL). You pay only for Aurora.
- **Exam**: "Move a SQL Server app to AWS with **minimal code changes** and **no SQL Server license**" -> **Babelfish for Aurora PostgreSQL**. If the app can be rewritten freely -> **SCT + DMS** to native PostgreSQL.

## Pricing models

| Mode | How you pay | Best for |
|---|---|---|
| **Aurora Standard** | Instance hours + storage + **per-I/O requests** | Moderate I/O |
| **Aurora I/O-Optimized** | Higher instance and storage price, **no I/O charges** | **I/O-heavy** workloads (I/O above ~25% of the bill) |
| **Serverless v2** | **ACU-hours** (per second) | Variable/unpredictable load |
| **Reserved Instances** | 1 or 3 year commitment (provisioned only) | Steady production |

- Aurora costs about **20% more** than comparable RDS, but delivers better performance and availability.
- Also billed: backup storage beyond the cluster volume size, snapshots, and **cross-Region data transfer** (Global Database replication).
- **Aurora Limitless Database** (PostgreSQL): **Horizontal sharding** that scales writes and storage beyond a single writer.
- **Aurora DSQL**: Newer **serverless, distributed, active-active** PostgreSQL-compatible database, multi-Region, with strong consistency. A different product from classic Aurora.

## Security

- **Encryption at rest** with **KMS** (set **at cluster creation**; applies to the volume, replicas, backups, snapshots). **In transit** with **TLS/SSL**.
- **Encrypt an existing unencrypted cluster**: snapshot, **copy as encrypted**, restore.
- Placed in a **VPC** using a **DB subnet group** (min. 2 AZs), with **security groups** controlling ports (**3306** Aurora MySQL, **5432** Aurora PostgreSQL).
- Auth: DB users, **IAM database authentication**, and **Secrets Manager** (managed master password with rotation).
- **RDS Proxy** pools connections (great for **Lambda**) and speeds up failover.
- **Cross-Region read replica** of a cluster is possible (a separate feature from Global Database, with higher lag and manual promotion).

## Migrating to Aurora

- From **RDS MySQL/PostgreSQL**: Create an **Aurora Read Replica** of the instance, then promote it. Or restore from a **snapshot**.
- From **on-premises / other engines**: **DMS** (with **SCT** for heterogeneous migrations), or native tools (for example **Percona XtraBackup** into Aurora MySQL from S3).
- From **SQL Server**: **Babelfish** can reduce application changes.

## Aurora vs other options

| Need | Pick |
|---|---|
| Relational OLTP, high performance, up to 15 replicas, fast failover | **Aurora** |
| Relational OLTP, cheaper, or needs Oracle/SQL Server/MariaDB/Db2 | **RDS** |
| Spiky, unpredictable, or infrequent DB use | **Aurora Serverless v2** |
| Cross-Region DR / low-latency global reads | **Aurora Global Database** |
| Analytics / OLAP, data warehouse | **Redshift** |
| Key-value NoSQL, single-digit ms at any scale | **DynamoDB** |

## Exam tips (SAA)

- **Highly available relational DB, fast failover, 6 copies across 3 AZs** -> **Aurora**.
- **Scale reads** -> **Aurora Replicas** (up to **15**) + **reader endpoint** (+ **Auto Scaling**). **Scale writes** -> bigger instance (vertical), or **Limitless Database**.
- **Unpredictable workload, no capacity planning** -> **Aurora Serverless v2**.
- **Cross-Region DR, RPO of seconds, RTO under a minute** -> **Aurora Global Database**.
- **Undo a mistake quickly without restoring a backup** -> **Backtrack** (**MySQL only**).
- **Fast copy of prod for testing** -> **Cloning**. **Test a major upgrade with minimal downtime** -> **Blue/Green Deployments**.
- **Heavy I/O charges** -> **Aurora I/O-Optimized**.
- **Lambda exhausting DB connections** -> **RDS Proxy**. **No connection management at all** -> **Data API**.
- **Analytics on transactional data without ETL** -> **Zero-ETL to Redshift**.
- **Migrate from RDS MySQL/PostgreSQL with minimal downtime** -> **Aurora read replica**, then promote.
- **Migrating SQL Server apps with minimal code change** -> **Babelfish for Aurora PostgreSQL**.
- Storage **cannot be shrunk manually**, but it **reclaims space automatically** when data is dropped. Max is **128 TiB**.
- Aurora replicas serve reads and are **also failover targets**, so they give **both read scaling and HA** (unlike classic RDS read replicas).
