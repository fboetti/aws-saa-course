# Amazon MSK (Managed Streaming for Apache Kafka)

**Amazon MSK** is a **fully managed service for Apache Kafka**. It provisions and operates the **Kafka brokers and ZooKeeper / KRaft controllers**, so you build **real-time streaming applications** with **native Kafka APIs** and without managing the cluster.

> Exam shortcut: "**Apache Kafka**" / "**migrate existing Kafka apps**" / "**Kafka-compatible streaming**" -> **MSK**. "AWS-native streaming, simplest to run" -> **Kinesis Data Streams**.

## Apache Kafka in brief

**Apache Kafka** is an **open-source, distributed event streaming platform** (originally from LinkedIn). It works as a **durable, replicated, append-only log** that decouples **producers** from **consumers**, handling **high-throughput, low-latency** streams of events.

- **Publish / subscribe**: producers write **events (records)** to **topics**, consumers read them independently.
- **Durable**: events are **persisted to disk** and **replicated**, so they can be **replayed** (unlike a classic queue that deletes on read).
- **Scalable**: topics are split into **partitions** spread across **brokers**. More partitions = more parallelism.
- **Ordered**: ordering is guaranteed **within a partition**. Records with the same **key** go to the same partition.
- **Consumer groups**: each partition is read by **one consumer per group**, so groups scale reads and each group gets **every message**.
- **Offsets**: each consumer tracks its **position** (offset) in a partition.
- **Coordination**: older versions use **ZooKeeper**, newer ones use **KRaft** (built-in controllers).
- **Ecosystem**: **Kafka Connect** (data in/out), **Kafka Streams** (stream processing), **Schema Registry**.

Typical use cases: **real-time analytics**, **log and event aggregation**, **event-driven microservices**, **change data capture (CDC)**, **data pipelines**.

> **Kafka vs SQS**: Kafka keeps data and allows **replay** with **multiple independent consumer groups**. SQS **deletes messages once processed** and has no ordering across the queue (except FIFO).

## Apache ZooKeeper in brief

**Apache ZooKeeper** is an **open-source, centralized coordination service** for distributed systems. It keeps **configuration, naming and synchronization** data in a small, highly consistent, **hierarchical key-value store** (**znodes**, like a file tree).

- **Ensemble**: runs as a cluster of **an odd number of servers** (3 or 5). It needs a **quorum (majority)** to work, with one elected **leader**.
- **Strong consistency**: all clients see the **same ordered view** of data. Optimized for **reads**, small data.
- **Ephemeral znodes** and **watches**: nodes disappear when a client dies, and clients get **notified of changes**. This enables **failure detection** and **leader election**.

**Role in Kafka** (older versions):
- Tracks **live brokers** and elects the **controller** broker.
- Stores **topic and partition metadata**, **configs** and **ACLs**.
- Elects **partition leaders** (via the controller).

> Kafka is replacing ZooKeeper with **KRaft** (Kafka's own Raft-based controllers), which removes a **separate system to operate** and scales to more partitions. **MSK manages ZooKeeper (or KRaft) for you**, hidden and **at no extra charge**.

## Core concepts

| Concept | Detail |
|---|---|
| **Cluster** | A set of **Kafka brokers** spread across **2 or 3 AZs** (3 recommended) in a **VPC** |
| **Broker** | Kafka server that stores and serves data. **EBS-backed** storage |
| **Topic / Partition** | Topics are split into **partitions**, replicated across brokers (**replication factor** usually 3) |
| **Producer / Consumer** | Apps writing to and reading from topics. **Consumer groups** scale reads |
| **Retention** | Data kept for a **configurable time or size** (default 7 days, can be **unlimited** with tiered storage) |

> MSK **automatically replaces failed brokers** and **recovers** them. Data is **replicated across AZs**.

## Cluster types

| Type | Detail |
|---|---|
| **MSK Provisioned** | You choose **broker type and count** and **storage**. **Standard** brokers or **Express** brokers (faster scaling, higher throughput) |
| **MSK Serverless** | **No capacity planning**, auto-scales, pay for **data in/out** and **partitions**. Simple workloads. **IAM auth only** |

- **Tiered storage**: older data moves to **low-cost storage**, extends retention cheaply.
- **Storage auto scaling** expands EBS volumes automatically. **Brokers** can be added, but **not removed** in older setups (Express supports scaling more easily).

## Security

| Area | Options |
|---|---|
| **Network** | Cluster runs in **your VPC**. Access control with **security groups**. **Private by default** (public access optional) |
| **Encryption at rest** | **KMS** (AWS managed or customer managed key) |
| **Encryption in transit** | **TLS** between clients and brokers and **between brokers** |
| **Authentication** | **IAM access control**, **SASL/SCRAM** (credentials in **Secrets Manager**), **mutual TLS** (client certificates from **ACM Private CA**), or **unauthenticated** |
| **Authorization** | **IAM policies** or **Kafka ACLs** |

> Unlike Kinesis, MSK is **VPC-based** (no public endpoint by default), and supports **Kafka ACLs**.

## Integrations

| Service | Use |
|---|---|
| **MSK Connect** | Managed **Kafka Connect** to **stream data in and out** (S3, OpenSearch, databases) |
| **Lambda** | **Event source mapping** to consume from MSK topics |
| **Kinesis Data Analytics / Managed Service for Apache Flink** | Real-time **stream processing** |
| **Glue Schema Registry** | **Schema** validation and evolution for Kafka messages |
| **Firehose** | Deliver MSK data to **S3, Redshift, OpenSearch** |
| **CloudWatch** | **Metrics** (broker, topic, consumer lag). Broker **logs** to **CloudWatch Logs, S3, Firehose** |
| **MSK Replicator** | **Replicate** topics **across clusters and Regions** (DR) |

## Monitoring

- **CloudWatch** metrics at default, broker, topic and partition levels.
- **Open monitoring** with **Prometheus** (JMX and node exporters).
- **Consumer lag** is the key health metric.

## Pricing

- **Provisioned**: per **broker-hour**, **storage (GB-month)**, optional **provisioned throughput**, and **tiered storage**.
- **Serverless**: per **cluster-hour**, **partition-hour**, **storage** and **data in/out**.
- **Data transfer** between AZs for replication is **not charged** within the cluster. Client cross-AZ traffic is.
- No charge for **ZooKeeper / controllers**.

## CLI commands

```bash
# Create a provisioned cluster
aws kafka create-cluster-v2 --cluster-name my-cluster \
  --provisioned '{
    "BrokerNodeGroupInfo": {
      "InstanceType": "kafka.m5.large",
      "ClientSubnets": ["<subnet-a>","<subnet-b>","<subnet-c>"],
      "SecurityGroups": ["<sg-id>"]
    },
    "KafkaVersion": "3.6.0",
    "NumberOfBrokerNodes": 3
  }'

# Get bootstrap brokers (clients connect here)
aws kafka get-bootstrap-brokers --cluster-arn <cluster-arn>

# Describe and list clusters
aws kafka describe-cluster-v2 --cluster-arn <cluster-arn>
aws kafka list-clusters-v2

# Scale storage
aws kafka update-broker-storage --cluster-arn <cluster-arn> \
  --current-version <version> \
  --target-broker-ebs-volume-info '[{"KafkaBrokerNodeId":"ALL","VolumeSizeGB":2000}]'

# Delete
aws kafka delete-cluster --cluster-arn <cluster-arn>
```

> The CLI namespace is **`kafka`** (and `kafkaconnect` for MSK Connect).

## MSK vs Kinesis Data Streams

| | **MSK** | **Kinesis Data Streams** |
|---|---|---|
| **API** | **Apache Kafka** (open source) | **AWS proprietary** |
| **Unit of scale** | **Brokers / partitions** | **Shards** (or on-demand) |
| **Message size** | Default **1 MB**, **configurable** (up to ~10 MB) | **1 MB** max |
| **Retention** | **Unlimited** (tiered storage) | **24 h to 365 days** |
| **Ordering** | Per **partition** | Per **shard** |
| **Network** | **VPC** (private) | **Public** endpoint (VPC endpoint option) |
| **Auth** | **IAM, SASL/SCRAM, mTLS**, ACLs | **IAM** only |
| **Ops effort** | Higher (**cluster sizing**) | **Lower**, simpler |
| **Best for** | **Existing Kafka**, ecosystem, portability | **AWS-native**, simple streaming |

## Quick reference (exam)

- MSK = **managed Apache Kafka**. Pick it to **migrate existing Kafka** workloads or keep **Kafka API compatibility**.
- Runs in a **VPC** across **up to 3 AZs**. **Self-heals** failed brokers.
- **MSK Serverless** = no capacity management. **Provisioned** = choose brokers and storage.
- **Encryption**: **KMS** at rest, **TLS** in transit. **Auth**: **IAM, SASL/SCRAM, mTLS**.
- **MSK Connect** moves data in and out. **Lambda** can consume from MSK.
- **Larger messages** than 1 MB -> **MSK** (configurable). **Longest retention** -> **MSK** with **tiered storage**.
- **Simplest AWS-native streaming** -> **Kinesis**. **Kafka** -> **MSK**.
