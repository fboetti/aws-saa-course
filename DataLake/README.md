# AWS Data Lake (Lake Formation)

A **data lake** is a central repository that stores **all your data (structured, semi-structured, unstructured) in its raw form at any scale**, so you can analyze it later without defining a schema up front (**schema-on-read**). On AWS the data lake lives in **S3**, and **AWS Lake Formation** is the service that builds, secures, and manages it.

> The SAA exam covers this only at a high level. Know what Lake Formation is for and which services plug into it.

## Lake Formation

**AWS Lake Formation** is a fully managed service that makes it easy to **set up a secure data lake in days instead of months**. It sits on top of **S3** and **Glue** and adds centralized governance.

- **Ingest and move data**: Blueprints load data from S3, relational databases (RDS, on-prem JDBC), and logs (CloudTrail, ELB) into the lake.
- **Clean and transform**: Uses **Glue** crawlers and ETL jobs under the hood, including **ML Transforms** such as **FindMatches** for deduplication and record matching.
- **Catalog**: Uses the **Glue Data Catalog** as the metadata layer.
- **Centralized security**: Defines permissions **once** (database, table, column, row, and cell level) instead of juggling S3 bucket policies and IAM policies for every service.
- **Governance**: Tag-based access control (LF-Tags), cross-account sharing, and auditing through CloudTrail.

## Typical architecture

```
 Sources ──► S3 (raw) ──► Glue crawler/ETL ──► S3 (curated, Parquet) ──► Data Catalog
 (RDS, logs,                                                               │
  Kinesis, on-prem)              Lake Formation: permissions on top ───────┤
                                                                           ▼
                                              Athena · Redshift Spectrum · EMR · QuickSight · SageMaker
```

Common pieces:

| Layer | Service |
|---|---|
| Storage | **S3** (cheap, durable, any format) |
| Ingestion | Kinesis Data Firehose / Streams, DMS, DataSync, Snowball, Glue |
| Catalog and ETL | **Glue** (Data Catalog, crawlers, jobs) |
| Governance and security | **Lake Formation** (+ IAM, KMS) |
| Query and analytics | **Athena**, **Redshift Spectrum**, **EMR**, **QuickSight**, SageMaker |

## Data lake vs data warehouse

| | Data lake | Data warehouse (Redshift) |
|---|---|---|
| Data | Raw, any format | Cleaned, structured |
| Schema | **On read** | **On write** |
| Users | Data scientists, engineers, analysts | Business analysts |
| Cost | Low (S3) | Higher (compute plus storage) |

A **lakehouse** combines both: Redshift Spectrum or Athena query the S3 lake directly while Redshift holds the hot, curated data.

## Exam tips (SAA)

- Question mentions a **data lake with centralized, fine-grained permissions** (column, row, cell level) -> **Lake Formation**.
- **Data lake storage** -> **S3**. **Metadata/catalog** -> **Glue Data Catalog**. **Serverless query** -> **Athena**.
- Lake Formation is built **on top of Glue**. It is not a separate catalog or ETL engine.
- Need to **share data across accounts** with governance -> Lake Formation cross-account sharing.
- Lake Formation **FindMatches** ML transform -> deduplicate or link records without writing code.
- Raw data in the lake -> convert to **Parquet or ORC** and **partition** it to cut Athena cost.
- Don't confuse with **Redshift** (warehouse, schema-on-write) or **EMR** (cluster-based big data processing).
