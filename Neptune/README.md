# Amazon Neptune

**Amazon Neptune** is a **fully managed graph database** service built for highly connected data. It supports the popular graph models and query languages: **Property Graph** (**Gremlin**, **openCypher**) and **RDF** (**SPARQL**).

> Exam shortcut: "**graph**" / "**relationships**" / "**social network**" / "**fraud detection**" / "**knowledge graph**" / "**Gremlin**" / "**SPARQL**" -> **Neptune**. For key-value see [DynamoDB](../DynamoDB/README.md), for wide-column see [Keyspaces](../Keyspaces/README.md), for documents see [DocumentDB](../DocumentDB/README.md).

## Graph database basics

- A **graph database** stores data as **nodes** (entities) and **edges** (relationships between nodes), and both can carry **properties**.
- **Relationships are first-class** and stored directly, so traversing them is fast. No expensive **joins** like in a relational DB.
- Ideal when the **connections** matter as much as the data, and when queries are like "friends of friends who like X".
- Query time depends on the part of the graph you **traverse**, not on the total size of the dataset.

| Concept | Meaning | Example |
|---|---|---|
| **Node / vertex** | An entity | Person, product, account |
| **Edge** | A relationship between two nodes (directed, labeled) | `FOLLOWS`, `BOUGHT`, `KNOWS` |
| **Property** | Key-value attached to a node or edge | `name`, `since`, `price` |

```text
(Alice)-[:FRIEND]->(Bob)-[:FRIEND]->(Carol)
(Alice)-[:BOUGHT]->(Laptop)
```

### Graph models and query languages

| Model | Language | Notes |
|---|---|---|
| **Property Graph** | **Apache TinkerPop Gremlin** | Traversal language, step by step |
| **Property Graph** | **openCypher** | Declarative, SQL-like pattern matching |
| **RDF** (Resource Description Framework) | **SPARQL** | W3C standard, triples (subject-predicate-object), linked data |

```groovy
// Gremlin: friends of friends of Alice
g.V().has('name','Alice').out('FRIEND').out('FRIEND').dedup().values('name')
```

```cypher
// openCypher
MATCH (a:Person {name:'Alice'})-[:FRIEND*2]->(fof) RETURN DISTINCT fof.name
```

### Use cases

- **Social networking**: Friends, followers, recommendations.
- **Fraud detection**: Spot rings of accounts, shared devices/cards/addresses.
- **Recommendation engines**: "People who bought this also bought".
- **Knowledge graphs**: Link entities and concepts, semantic search, life sciences, **ontologies** (RDF/SPARQL).
- **Network and IT operations**: Dependencies and impact analysis.
- **Identity graphs**, supply chain, access/permission modeling.

## Amazon Neptune

### What it is

- **Fully managed**: Provisioning, patching, backup, recovery, failure detection and repair handled by AWS.
- Optimized for **billions of relationships** with **millisecond** query latency.
- Same **storage architecture as [Aurora](../Aurora/README.md)**: a shared **cluster volume**, auto-growing up to **128 TiB**, data replicated **6 times across 3 AZs**.
- **Self-healing** storage, continuous backup to **S3**.
- Supports **ACID** transactions with strong consistency on the writer.

### Architecture

- A **DB cluster** has **1 writer (primary) instance** and up to **15 read replicas**.
- All instances share the **same cluster volume**, so replicas have very **low replica lag** (typically under 100 ms).
- **Endpoints**:
  - **Cluster endpoint**: Always points to the **writer**.
  - **Reader endpoint**: Load balances across **read replicas**.
  - **Instance endpoints**: Connect to a specific instance.
- **Automatic failover**: A replica is promoted to writer (typically under 30 s, faster with a replica present).

### Neptune Serverless

- Instances **scale automatically** in **NCUs** (Neptune capacity units) based on load, within a min/max you set.
- Good for **variable or unpredictable** workloads, you pay per NCU-second.
- Alternative: **Provisioned** instances (db.r*, db.x2g, ...) for steady load.

### Features

| Feature | Detail |
|---|---|
| **High availability** | **Multi-AZ** with read replicas as failover targets |
| **Backups** | **Continuous backup** to S3, **PITR** within retention (1-35 days), manual **snapshots** |
| **Cloning** | Fast, copy-on-write **DB cluster clones** |
| **Global Database** | **Cross-Region** read replicas (one primary Region, up to 5 secondary Regions), typical lag under 1 s, **DR** with fast promotion |
| **Encryption** | At rest with **KMS** (must be chosen at creation), **TLS** in transit |
| **Auth** | **IAM database authentication** (SigV4) |
| **Network** | Runs **only inside a VPC** (no public endpoint by default), use **VPC endpoints / bastion / VPN** for access |
| **Streams** | **Neptune Streams** capture changes to the graph (feed **Lambda**, **OpenSearch**, etc.) |
| **Full-text search** | Integration with **OpenSearch** |
| **Bulk load** | Load from **S3** with the Neptune **bulk loader** (CSV, RDF formats), needs an **IAM role** and an **S3 VPC endpoint** |
| **Monitoring** | **CloudWatch** metrics, audit logs, **CloudTrail** |
| **Neptune ML** | Use **GNNs** (graph neural networks) with **SageMaker** for predictions (node classification, link prediction) |
| **Neptune Analytics** | Separate engine for **in-memory analytics** on large graphs, graph algorithms and **vector search** (GraphRAG for GenAI) |

### Neptune Analytics (newer)

- Analytic graph engine that loads data from **S3** or a Neptune cluster to run **graph algorithms** (PageRank, community detection, shortest path) quickly.
- Supports **vector similarity search**, useful with **Bedrock** for **GraphRAG**.

## Neptune vs other databases

| | **Neptune** | **Aurora / RDS** | **DynamoDB** | **DocumentDB** |
|---|---|---|---|---|
| Model | **Graph** | Relational | Key-value / document | Document (MongoDB) |
| Queries | Gremlin, openCypher, SPARQL | SQL | DynamoDB API / PartiQL | MongoDB API |
| Strength | **Deep relationship traversals** | Joins, transactions | Massive scale, simple access | JSON docs |
| Weak at | Simple key lookups | Many-hop joins get slow | Relationship queries | Relationship queries |

- Deep **many-hop** relationship queries -> **Neptune** (SQL would need many self-joins).

## Pricing

- **Instances**: Per hour (provisioned) or per **NCU-second** (Serverless).
- **Storage**: Per GB-month used, plus **I/O** requests (or the **I/O-Optimized** option with no per-I/O charge).
- **Backup storage** beyond the DB size, **Global Database** replicated writes, **data transfer**.

## Exam tips

- Keywords **graph**, **highly connected data**, **relationships**, **social network**, **fraud detection**, **recommendations**, **knowledge graph** -> **Neptune**.
- **Gremlin** / **openCypher** (property graph) and **SPARQL** (RDF) are the supported languages.
- Storage like Aurora: **6 copies across 3 AZs**, up to **15 read replicas**, **128 TiB**, **Multi-AZ** HA.
- **Cross-Region DR / low-latency global reads** -> **Neptune Global Database**.
- **Bulk import** -> load from **S3**. **Change capture** -> **Neptune Streams**.
- Runs **inside a VPC**, **IAM auth**, **KMS** encryption at rest (set at creation), **TLS** in transit.
- **Unpredictable load** -> **Neptune Serverless**. **ML on graphs** -> **Neptune ML**.
- Need **joins / SQL** -> RDS/Aurora, **MongoDB** -> DocumentDB, **key-value** -> DynamoDB.
