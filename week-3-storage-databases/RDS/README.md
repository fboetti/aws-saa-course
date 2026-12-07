# Amazon RDS (Relational Database Service)

**Amazon RDS** is a managed **relational database (SQL / OLTP)** service. AWS handles provisioning, OS and engine patching, backups, failover, and monitoring. You manage the schema, queries, and tuning. You **cannot SSH** into the underlying instance (except with RDS Custom).

## Supported engines

- **MySQL**, **PostgreSQL**, **MariaDB**
- **Oracle**, **Microsoft SQL Server** (license included or BYOL)
- **IBM Db2**
- **Aurora** (MySQL- and PostgreSQL-compatible, AWS-built, see below)

## What RDS manages for you

- Automated provisioning, OS patching, and engine minor-version upgrades (maintenance window)
- **Automated backups** and **point-in-time recovery**
- **Multi-AZ** high availability and **read replicas**
- Monitoring (CloudWatch, Enhanced Monitoring, Performance Insights)
- Storage scaling (EBS-backed)

## DB instances and instance classes

A **DB instance** is the isolated database environment (compute + memory + storage) that RDS runs for you. A **DB instance class** sets its CPU, memory, and network capacity.

| Class family | Prefix | Use for |
|---|---|---|
| **General purpose** | `db.m` (for example `db.m6g`, `db.m7i`) | Balanced, most workloads |
| **Memory optimized** | `db.r` (for example `db.r6g`), `db.x` | Large in-memory working sets, heavy queries, caching |
| **Burstable** | `db.t` (for example `db.t3`, `db.t4g`) | Dev/test, small or spiky workloads. Uses **CPU credits** and can be throttled when credits run out |

- Suffix **`g`** = **Graviton** (ARM), usually the best price/performance. Suffix **`d`** = local NVMe storage.
- You can **change the class** later (scale up/down). It causes a brief **outage/reboot** (immediately or in the next maintenance window). With Multi-AZ, the standby is changed first, then it fails over, so downtime is short.
- **Vertical scaling** = change the class. **Horizontal read scaling** = add read replicas.
- Pricing: **On-Demand** (per hour) or **Reserved Instances** (1 or 3 years, up to ~70% savings). Reserved is for steady production workloads, with a size-flexibility discount within the same family for MySQL/MariaDB/PostgreSQL.
- **Stop/start**: A single instance can be stopped (up to 7 days). You pay for storage while stopped, not for instance hours. Multi-AZ and read-replica setups have restrictions on stopping.

## Storage

| Type | Max IOPS / throughput | Use for |
|---|---|---|
| **gp3** (General Purpose SSD) | Baseline **3,000 IOPS / 125 MiB/s**, scalable independently of size | Default for most workloads |
| **gp2** | IOPS tied to size (**3 IOPS per GiB**, burst to 3,000) | Older default |
| **io1 / io2 Block Express** | Up to **256,000 IOPS** (io2 BE), consistent low latency | Critical, I/O-intensive OLTP |
| **Magnetic** | Low | Legacy only, avoid |

- Storage size: **20 GiB to 64 TiB** (engine dependent. SQL Server is lower, and Aurora has its own **128 TiB** auto-growing volume).
- **Storage Auto Scaling**: Set a **maximum storage threshold**. RDS expands storage when free space is **under 10%**, for at least 5 minutes, and 6 hours have passed since the last change. **No downtime.** It can only grow, never shrink.
- **You cannot shrink storage**. To reduce it, migrate to a smaller new instance (dump/restore or DMS).
- Modifying storage type or size can put the instance in an **optimizing** state, but it remains available.
- Storage is **EBS-backed** (except Aurora's distributed storage), replicated within the AZ, and **encrypted with KMS** if enabled at creation.

## Backups

| | Automated backups | Manual snapshots |
|---|---|---|
| Created | Daily snapshot plus transaction logs | On demand |
| Retention | **1 to 35 days** (0 disables) | **Kept until you delete them** |
| Restore | **Point-in-time** (to within 5 minutes) | To the snapshot time |

- A restore **always creates a new DB instance** (new endpoint). It does not overwrite the old one.
- Snapshots can be **copied across Regions** and **shared across accounts**. Encrypted snapshots need KMS key sharing.
- Stopping an instance: you can **stop for up to 7 days**, then AWS starts it again automatically.
- Automated backups are taken in a **backup window**, stored in **S3** (managed by AWS, not visible in your buckets), and **deleted with the instance** unless you keep them. Take a **final snapshot** before deleting.
- **Single-AZ** can see a brief I/O pause during the snapshot. **Multi-AZ** takes backups from the **standby**, so no impact on the primary.
- **Cross-Region automated backup replication** (Oracle, SQL Server, PostgreSQL, MySQL, MariaDB) copies snapshots and logs to another Region for DR.
- **AWS Backup** centralizes schedules, retention beyond 35 days, cross-account and cross-Region copies, and **Vault Lock**.
- Aurora backups are **continuous and incremental**, with no performance impact. Aurora also offers **Backtrack** and **cloning**.

## Optimized Reads and Optimized Writes

Two RDS performance features that need **no application changes**.

| | **RDS Optimized Reads** | **RDS Optimized Writes** |
|---|---|---|
| Goal | Faster **query processing** | Higher **write throughput** |
| How | Uses the **local NVMe SSD** on the instance for temporary tables and objects (spills of sorts, joins, and so on), instead of EBS | Writes data pages to storage **once** instead of twice, by safely avoiding the **doublewrite buffer** (relies on the **Torn Write Prevention** hardware feature) |
| Gain | Up to **2x faster** queries with temp tables | Up to **2x** write throughput |
| Engines | RDS for **MySQL, PostgreSQL, MariaDB** | RDS for **MySQL** and **MariaDB** |
| Requires | **`db.m5d`, `db.r5d`, `db.m6gd`, `db.r6gd`** and similar (**`d`** classes with local NVMe) | Supported **newer instance classes** (for example Graviton `db.r6g`/`db.m6g` and `db.r7g`) |
| Cost | No extra charge | No extra charge |

- The local NVMe storage is **ephemeral**: it holds only temporary data, so durable data and backups are unaffected.
- **Aurora I/O-Optimized** is a different, Aurora-specific setting: no per-I/O charges, with higher instance cost. It suits **I/O-heavy** workloads (when I/O is more than ~25% of the bill).
- **Aurora Optimized Reads** (r6gd/r6id classes) extends the buffer cache onto local NVMe for large working sets.

## High availability vs scaling

### Multi-AZ (high availability, disaster recovery)

- **Synchronous** replication to a **standby in another AZ**.
- **Automatic failover** (DNS endpoint flips to the standby, typically 60 to 120 s).
- The standby is **not readable** and not for scaling (in the classic *Multi-AZ DB instance* deployment).
- **Multi-AZ DB cluster** (MySQL/PostgreSQL): one writer and **two readable standbys** across 3 AZs. Faster failover and the standbys serve reads.
- Applies to **one Region only**. It is not a cross-Region DR solution.
- Failover triggers: AZ outage, primary failure, instance type change, OS patching, or manual reboot with failover.
- Converting single-AZ to Multi-AZ: no downtime (a snapshot is taken, the standby is restored from it, and it is synchronized).

### Read replicas (read scaling)

- **Asynchronous** replication, so reads are **eventually consistent**.
- Up to **15** replicas (**5** for MySQL/MariaDB/PostgreSQL/Oracle, up to 15 with Aurora). Can be in the **same AZ, cross-AZ, or cross-Region**.
- Each replica has **its own endpoint**. The application must be changed to send reads there.
- Can be **promoted** to a standalone database (also a DR option).
- Replicas can themselves be Multi-AZ.
- **Network cost**: replication traffic is **free within the same Region**, but **cross-Region replication is charged**.

| | Multi-AZ | Read replica |
|---|---|---|
| Purpose | **HA / DR** | **Performance / read scaling** |
| Replication | **Sync** | **Async** |
| Readable | No (classic) | **Yes** |
| Scope | Same Region, other AZ | Same AZ, cross-AZ, **cross-Region** |
| Failover | **Automatic** | Manual promotion |
| Endpoint | One (DNS flips) | Separate endpoint each |

## DB subnet groups

A **DB subnet group** is a collection of **subnets in one VPC** that tells RDS where it may place your DB instances (and their IP addresses). It is required when you launch an RDS or Aurora database in a VPC.

- Must include subnets in **at least 2 AZs** in the Region (even for a single-AZ instance), so Multi-AZ and failover are possible.
- RDS picks a subnet from the group for the primary and, with Multi-AZ, a different AZ for the standby.
- Use **private subnets** (no route to an internet gateway) for a secure setup. Public subnets are only needed if you want a publicly accessible DB.
- A subnet group is tied to **one VPC**. Moving a DB to another VPC means creating a new group and restoring from a snapshot.
- Subnet group says **where** the DB lives. **Security groups** control **who can connect**.
- Aurora uses the same subnet groups for the cluster's writer and replicas.

## Security

- **Network**: Deploy in a **VPC**, in private subnets, with **security groups** controlling inbound access (for example, port 3306 or 5432 from the app tier only). Avoid public access.
- **Encryption at rest**: **KMS**, chosen **at creation time**. Covers storage, backups, snapshots, and replicas. To encrypt an existing unencrypted DB: **snapshot -> copy snapshot with encryption -> restore**.
- **Encryption in transit**: **SSL/TLS** (download the RDS CA bundle). Can be enforced (for example `rds.force_ssl` on PostgreSQL).
- **Authentication**: see the next section (password, IAM, Kerberos).
- **Auditing**: Engine logs to **CloudWatch Logs**, and **CloudTrail** for API calls.

### Authentication options

| Method | How it works | Engines |
|---|---|---|
| **Password** | Username and password managed by the DB. Store in **Secrets Manager** with **automatic rotation**. | All |
| **IAM database authentication** | The app calls IAM to get a short-lived **auth token** and uses it **instead of a password**. | MySQL, PostgreSQL, MariaDB (and Aurora MySQL/PostgreSQL) |
| **Kerberos / Active Directory** | Users sign in with **AD credentials**, using **AWS Managed Microsoft AD** (or a trust with on-prem AD). | MySQL, PostgreSQL, Oracle, SQL Server (MariaDB not supported) |

**IAM database authentication**
- Token is generated with the **AWS SDK/CLI** (`aws rds generate-db-auth-token`) and is valid for **15 minutes** (it is only used to open the connection; an established connection stays up).
- Requires **SSL/TLS**. Network access is still controlled by **security groups**.
- Access is governed by an **IAM policy** (`rds-db:connect` on the DB user resource) attached to the user, or to a role (for example, an EC2 instance profile or Lambda execution role).
- The DB user must be created to use IAM auth (for example `AWSAuthenticationPlugin` in MySQL, or `rds_iam` role in PostgreSQL).
- Benefits: **no passwords** in code, **centralized** access in IAM, and tokens expire on their own.
- Limit: Per-instance connection rate limit (about **200 new connections/s**), so not for very high connection churn. Use **RDS Proxy** or passwords there.

**Kerberos authentication**
- Lets users authenticate to the database with **Active Directory** credentials, giving **single sign-on** and **centralized** identity (password policies, groups) managed in AD.
- Set up by **joining the DB instance to a Directory Service domain** (AWS Managed Microsoft AD). On-prem AD works through a **forest trust**.
- The instance needs an **IAM role** (`rds-directoryservice-access`) so RDS can call Directory Service.
- It is **authentication**. Authorization (what a user may do) is still defined in the database.

### Public accessibility

The **Publicly accessible** setting decides whether the DB endpoint resolves to a **public IP**, so it can be reached from the internet.

| Setting | Endpoint resolves to | Reachable from |
|---|---|---|
| **No** (default and recommended) | **Private IP** only | Inside the VPC, peered VPCs, VPN, Direct Connect, Transit Gateway |
| **Yes** | **Public IP** (from outside the VPC) and private IP (from inside) | The internet, **if** the other conditions below are met |

Setting it to **Yes** is not enough. **All** of these must be true to connect from the internet:
1. The DB is in a **public subnet** (route table has a route to an **internet gateway**), via its DB subnet group.
2. **Publicly accessible = Yes** (the instance gets a public IP).
3. The **security group** allows inbound on the DB port (for example 3306 or 5432) from your IP. Avoid `0.0.0.0/0`.
4. Any **network ACL** allows the traffic.

Safer ways to reach a private DB:
- A **bastion host** or **SSM Session Manager** on EC2 in the VPC (SSH/port-forward tunnel).
- **Site-to-Site VPN** or **Direct Connect** from on-premises.
- **VPC peering / Transit Gateway** from other VPCs.
- **RDS Proxy** (VPC only) or **Lambda in the VPC** for apps.

Notes:
- You can change the setting later, but a change may need the DB subnet group to contain public subnets.
- Always use **SSL/TLS** for any connection that crosses a network you don't control.
- **Aurora**: the setting applies per **instance**, so the reader and writer endpoints can differ.
- **RDS Proxy** endpoints are never public.

### Master user account

The **master user** is the **administrator DB account** you define when creating the instance or cluster (master username and password). It is a **database user, not an IAM user**.

- Gets the **highest privileges RDS allows**, but **not full superuser**: RDS keeps the real superuser (`SYSTEM`/`sys`/`sa`/`postgres` superuser, `rdsadmin`) for itself. In PostgreSQL the master user is a member of the **`rds_superuser`** role.
- Typical uses: create other DB users and databases, grant privileges. Apps should use **least-privilege users**, not the master user.
- **Default names**: `admin` (MySQL, MariaDB, SQL Server, Oracle), `postgres` (PostgreSQL). You can pick another name at creation, but **cannot change the master username later**.
- You **can change the master password** at any time (console, CLI, or API) without downtime. This is also the recovery path if you lose it.
- **Managed master password (Secrets Manager)**: RDS can **generate, store, and rotate** the master password in **Secrets Manager** automatically (default rotation every 7 days, KMS-encrypted). No password is ever visible to you or in your IaC.
- **Aurora**: the master user is created at the **cluster** level and applies to all instances in it.
- **Read replicas** inherit the master user from the source, and a **restored** instance keeps the original master user (you can reset the password).
- Protect it: don't hard-code it, restrict network access with security groups, and enable **IAM authentication** or Kerberos for regular users.

### Database Activity Streams

**Database Activity Streams (DAS)** provide a **near-real-time stream of database activity** (SQL statements, logins, DDL/DML) for **auditing, compliance, and threat detection**.

- Activity is pushed to an **Amazon Kinesis Data Stream** (created and managed for you), encrypted with a **KMS key** you provide.
- Consume it with **Kinesis Data Firehose**, Lambda, or partner tools (for example **Imperva, IBM Guardium, McAfee**) to store in S3 or analyze for anomalies.
- **Two modes**:
  - **Asynchronous**: Best performance. Events are buffered, so a few might be lost if the DB fails.
  - **Synchronous**: No event loss, since a session waits for the event to be written, with a performance cost. (Aurora PostgreSQL only.)
- **Tamper-resistant**: The stream is **outside the DB's control**, so DBAs can't alter or disable it without being logged. This **separates duties** between DBAs and auditors.
- Supported on **Aurora** (MySQL and PostgreSQL), and RDS for **Oracle** and **SQL Server** (not all engines/versions).
- **No extra charge** for DAS itself, but you pay for **Kinesis** usage.
- Different from **CloudTrail** (which logs **API calls** such as CreateDBInstance), and from **engine logs/audit logs** to CloudWatch (which a DBA can change).

## Security groups, parameter groups, and option groups

### Security groups

A **VPC security group** is a **stateful firewall** attached to the DB instance's network interface. It controls **who can connect** to the DB port.

- Only **allow rules** (no deny). Everything not allowed is blocked. Responses to allowed traffic return automatically (stateful).
- Allow the DB port (**3306** MySQL/MariaDB/Aurora MySQL, **5432** PostgreSQL/Aurora PostgreSQL, **1433** SQL Server, **1521** Oracle) from the **app tier's security group** (not an open CIDR). This is the standard pattern: `app-sg` -> `db-sg`.
- Changes apply **immediately**, with no reboot.
- A DB can have several security groups (rules are combined).
- Don't confuse with the legacy **DB security groups** (EC2-Classic, retired) and with **network ACLs** (stateless, subnet level).

### Parameter groups

A **DB parameter group** is a container of **engine configuration values** (for example `max_connections`, `innodb_buffer_pool_size`, `character_set_server`, `rds.force_ssl`) applied to one or more DB instances.

- **Default parameter groups** are **read-only**. To change settings, create a **custom** parameter group and attach it to the DB.
- **Dynamic** parameters apply **immediately**. **Static** parameters need a **manual reboot** of the instance (status shows `pending-reboot`).
- **Engine/version specific**: A group is tied to a **family** (for example `mysql8.0`, `postgres16`). A major version upgrade needs a compatible group.
- **Aurora** has two levels: a **DB cluster parameter group** (applies to all instances) and a **DB parameter group** (per instance).
- Reuse the same group across instances for consistent config. Changes affect **every** instance using it.
- Common uses: enforce **SSL**, tune connections and memory, change time zone and character set, enable slow-query logs.

### Option groups

An **option group** enables **extra engine features** (add-ons). It is used by **Oracle, SQL Server, MySQL, and MariaDB**. **PostgreSQL** uses **parameters and extensions** instead.

- Examples: **Oracle** (APEX, TDE, native network encryption, S3 integration), **SQL Server** (native backup/restore, TDE), **MySQL** (MARIADB_AUDIT_PLUGIN).
- Some options need a **port**, **VPC security group**, or **IAM role**.
- Like parameter groups, default groups can't be edited. Create a custom group.

| | Security group | Parameter group | Option group |
|---|---|---|---|
| Controls | **Network access** | **Engine settings** | **Engine add-on features** |
| Scope | VPC | Region, engine family | Region, engine and version |
| Change applies | Immediately | Dynamic: now. Static: after **reboot** | Immediately or at next maintenance window |

## Blue/Green Deployments

**RDS Blue/Green Deployments** create a **staging copy (green)** of your production database (**blue**), kept in sync, so you can make changes safely and then **switch over** with minimal downtime.

```
 Blue (production)  ──replication──►  Green (staging copy)
 app traffic                           test: upgrade, schema, parameter changes
        └────────── switchover (typically < 1 minute) ──────────┘
```

- **How it works**: RDS clones blue (a snapshot/storage clone), then keeps green in sync with **logical replication** (MySQL/MariaDB binlog, PostgreSQL logical replication). Aurora green clusters are created with fast cloning.
- **Typical changes tested on green**: **major/minor engine version upgrades**, **parameter group changes**, **schema changes**, instance class or storage changes.
- **Switchover**: RDS blocks writes on blue, waits for green to catch up, then **renames endpoints** so the **same endpoint names** point at green. **No application config change.** Typically **under a minute** for RDS (often about 1 second or less for Aurora with the AWS JDBC wrapper). The old blue instance is kept (renamed) as a fallback.
- **Safe**: Switchover guardrails check health and replication lag first, and time out and roll back if they fail.
- **Green is read-only** by default. Enabling writes on green can break replication, so avoid it unless you understand the risks.
- **Cost**: You pay for the extra green instances while both exist. **Delete** the old blue environment (and the deployment) afterward.
- **Supported**: RDS for **MySQL, MariaDB, PostgreSQL**, and **Aurora MySQL/PostgreSQL** (engine and version support varies).
- It replaces the older manual approach (snapshot restore or read-replica promotion, then repointing the app) by automating sync and cutover.

## RDS Extended Support

**Amazon RDS Extended Support** keeps providing **security patches and bug fixes** for a **major engine version after its community end of standard support (EOL)**, for a **paid, limited period** (up to **3 years**). It gives you time to plan a major upgrade without running an unpatched database.

- **Engines**: RDS and Aurora for **MySQL** and **PostgreSQL** (for example MySQL 5.7, PostgreSQL 11/12, Aurora MySQL 2 and Aurora PostgreSQL 11/12).
- **How it works**: After standard support ends, instances that are still on that version are **automatically enrolled** and **billed an extra per-vCPU-hour** fee (it **increases in year 3**). Enrollment is the default, but you can **opt out** (the database is then **force-upgraded** at the end of standard support).
- **Cost**: Charged **per vCPU-hour** on top of normal instance costs, for every instance (including replicas), until you upgrade. Upgrading to a supported version stops the charge.
- **What you get**: Critical and high **CVE patches** and bug fixes. **No new features.**
- **Not a long-term solution**: It is a **temporary bridge** to upgrade. Use **Blue/Green Deployments** to do the major upgrade with minimal downtime.
- **Reminders**: AWS sends notifications ahead of EOL dates (check the **RDS console** and **Health Dashboard**).

## RDS Proxy

- A **fully managed database proxy** that **pools and shares connections**.
- Reduces load and connection storms from **Lambda** (many short-lived connections) and improves **failover time** (up to ~66% faster).
- Supports **IAM authentication** and Secrets Manager. Lives **only inside a VPC** (not publicly accessible).
- Works with RDS and Aurora (MySQL, PostgreSQL, MariaDB, SQL Server).

## Amazon Aurora

**Aurora** is AWS's cloud-native relational engine, **MySQL- and PostgreSQL-compatible**, with up to **5x the throughput of MySQL** and **3x of PostgreSQL**.

- **Storage**: A shared **cluster volume** that is **6 copies across 3 AZs**, auto-grows in **10 GB** increments **up to 128 TiB**, and is **self-healing**.
- **Replicas**: Up to **15 Aurora Replicas** sharing the same storage, so replica lag is typically **under 100 ms**. Any replica can be promoted on failure (**failover in ~30 s or less**).
- **Endpoints**:
  - **Cluster (writer) endpoint**: Always points to the current primary.
  - **Reader endpoint**: Load-balances across replicas.
  - **Custom endpoints**: A chosen subset of instances.
- **Aurora Auto Scaling**: Adds or removes read replicas based on load.
- **Backtrack** (MySQL): Rewind the database to a point in time **without restoring** from backup.
- **Aurora Serverless v2**: Capacity scales automatically in fine-grained **ACU** increments (including down to near-zero, and now pausing), good for **variable or unpredictable** workloads.
- **Aurora Global Database**: One primary Region for writes and up to **5 secondary Regions** for reads. **Replication latency under 1 second** and **RPO of about 1 s, RTO under 1 minute** for **cross-Region disaster recovery**.
- **Aurora Multi-Master**: Legacy, multiple writers (now largely superseded).
- **Aurora Machine Learning**: Call SageMaker and Comprehend from SQL.
- **Aurora Cloning**: Fast, copy-on-write clone for dev/test.
- **Backups**: Continuous, **1 to 35 days**, with no performance impact.
- **Data API** (Serverless): Run SQL through HTTPS without managing connections.

### RDS vs Aurora

| | RDS (MySQL/PostgreSQL) | Aurora |
|---|---|---|
| Storage | EBS per instance | **Shared cluster volume** (6 copies, 3 AZs) |
| Max storage | 64 TiB | **128 TiB** |
| Read replicas | Up to 5 | **Up to 15**, low lag |
| Failover | 60 to 120 s | **~30 s or less** |
| Cost | Lower | About **20% higher**, but better performance |
| Serverless option | No | **Serverless v2** |
| Cross-Region | Cross-Region read replica | **Global Database** |

## RDS Custom

- Managed RDS for **Oracle and SQL Server** where you get **OS and database customization** (SSH/RDP access, install custom patches/agents), when a regular RDS is too restrictive. Pause automation before changing things.

## Operations and cost

- **Reserved Instances** (1 or 3 years) give big discounts for steady workloads. **On-Demand** for variable ones.
- **Performance Insights**: Visual DB load analysis. **Enhanced Monitoring**: OS-level metrics.
- **RDS Event Notifications** go to SNS.
- **Snapshot export to S3** (Parquet) for analytics with Athena.
- **Migration**: **DMS** (+ SCT for heterogeneous engines) or native dump/restore. Aurora can be created from an **RDS snapshot** or an **Aurora read replica of an RDS MySQL/PostgreSQL** instance.

## Exam tips (SAA)

- **End-of-life MySQL/PostgreSQL version that can't be upgraded yet but still needs security patches** -> **RDS Extended Support** (paid, up to 3 years). The long-term fix is a **major version upgrade**.
- **Test a major version upgrade or schema change on a production copy, then switch with minimal downtime** -> **RDS Blue/Green Deployments**.
- **Allow only the app servers to reach the DB** -> security group rule referencing the **app security group**.
- **Change DB engine settings** (for example `max_connections`, force SSL) -> **custom parameter group**. **Static** parameter -> **reboot** needed.
- **Enable Oracle/SQL Server add-on features** -> **option group**.
- **Connect to RDS from the internet** needs **Publicly accessible = Yes + public subnet (IGW route) + security group rule**. Default and best practice is **private**.
- **Near-real-time, tamper-proof DB audit (SQL activity) for compliance** -> **Database Activity Streams** (to Kinesis). **API activity** -> **CloudTrail**.
- **Master user** is a **DB account** (not IAM), username fixed after creation, password changeable. **Let RDS manage it in Secrets Manager** for automatic rotation.
- **Kerberos / Active Directory login to RDS** -> enable **Kerberos auth** with **AWS Managed Microsoft AD** (SQL Server, Oracle, MySQL, PostgreSQL).
- **Faster queries with temporary tables** -> **Optimized Reads** (`d` classes). **Higher write throughput** -> **Optimized Writes**. **Aurora with heavy I/O costs** -> **Aurora I/O-Optimized**.
- **Managed relational DB, OLTP, SQL** -> **RDS** or **Aurora**. **Analytics/OLAP** -> **Redshift**. **NoSQL, single-digit ms, serverless** -> **DynamoDB**.
- **High availability / automatic failover** -> **Multi-AZ**. **Scale reads** -> **Read replicas**. They solve different problems. Replicas are **not** automatic HA.
- **Cross-Region DR for RDS** -> **cross-Region read replica** (promote on disaster). For Aurora -> **Global Database**.
- **Reduce read load on the primary (reporting)** -> **Read replica**.
- **Encrypt an existing unencrypted RDS** -> snapshot, copy as encrypted, restore.
- **Lambda exhausting DB connections** -> **RDS Proxy**.
- **No password in app code** -> **IAM database authentication** or **Secrets Manager** (rotation).
- **Unpredictable workload / dev-test, don't want to size capacity** -> **Aurora Serverless**.
- **Best performance, 15 replicas, 6-way replication, fast failover** -> **Aurora**.
- **Need OS access to Oracle or SQL Server** -> **RDS Custom**. **Need OS access in general / unsupported engine** -> install on **EC2**.
- **Point-in-time recovery** -> automated backups. The result is a **new instance**.
- **Keep backups beyond 35 days** -> **manual snapshot** (or AWS Backup).
- **Read replicas are async (eventual consistency)**. **Multi-AZ is sync.**
- Multi-AZ standby (classic) **cannot serve reads**. Multi-AZ **DB cluster** and Aurora replicas can.
- **DB subnet group** = subnets (min. 2 AZs, one VPC) where RDS can place the DB. Required for Multi-AZ.
- **Placing the DB in a private subnet** with a security group that allows only the app tier is the standard secure design.
