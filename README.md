# Awesome-Zero-Downtime-Database-Migration

# Top Zero-Downtime Database Migration Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Live Data Replication, Change Data Capture & Schema Migration*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Zero-Downtime Database Migration**. These tools move data between databases—homogeneous or heterogeneous—while keeping source systems live, using initial snapshots followed by continuous change data capture (CDC) to synchronize changes until a brief cutover window.

**Examples** include MongoDB Atlas Live Migration, AWS DMS, Google Database Migration Service, Azure Database Migration Service, Striim, Arcion, Qlik Replicate, Fivetran, Airbyte, Estuary Flow, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosted CDC pipelines, transparent replication engines, and schema migration tooling—ideal for platform teams, data engineers, and developers building vendor-neutral migration workflows without per-GB or per-row SaaS pricing.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[MongoDB Atlas Live Migration Service](https://www.mongodb.com/docs/atlas/)**  
  Built-in service for migrating self-managed MongoDB clusters to Atlas with minimal downtime; supports push and pull migrations for MongoDB 6.0.8+, tracks replication lag, and signals `readyForCutover` when source and destination are nearly synchronized .

- **[AWS Database Migration Service (DMS)](https://aws.amazon.com/dms/)**  
  Managed migration service supporting homogeneous and heterogeneous migrations across MySQL, MariaDB, PostgreSQL, and more; offers Full Load, Full Load + CDC, or CDC-only modes, with the CDC-only path keeping the target available throughout migration .

- **[Google Database Migration Service](https://cloud.google.com/database-migration)**  
  Managed service for migrating to Cloud SQL and AlloyDB with minimal downtime; handles initial snapshots and continuous replication, supporting both same-engine (homogeneous) and different-engine (heterogeneous) migrations .

- **[Azure Database Migration Service](https://azure.microsoft.com/en-us/products/database-migration)**  
  Azure-native migration service supporting online (minimal downtime) and offline modes; can migrate at scale from SQL Server, MySQL, and PostgreSQL sources to Azure data platforms with automated cutover workflows .

- **[Striim](https://www.striim.com/)**  
  Real-time data integration platform with CDC-based pipelines for database-to-database and database-to-warehouse migration; supports exactly-once processing for database targets and automated initial load followed by continuous replication .

- **[Arcion](https://arcion.io/)**  
  Real-time enterprise database replication platform with a distributed in-memory architecture; supports OLTP and OLAP sources/targets via YAML-driven CLI, workflow UI, or API, available as self-managed or Arcion Cloud .

- **[Qlik Replicate](https://www.qlik.com/us/products/qlik-replicate)**  
  High-performance CDC platform for heterogeneous database, warehouse, and big data replication; remotely scans transaction logs and delivers real-time updates with a graphical interface for configuring and monitoring tasks .

- **[Fivetran](https://www.fivetran.com/)**  
  Fully managed data pipeline platform focused on extracting from SaaS sources and databases into warehouses; less suited for database-to-database live migration than CDC specialists, but relevant for ongoing replication into analytics targets .

- **[Airbyte](https://airbyte.com/)**  
  Open-source data replication platform with 600+ connectors; positioned as a data integration and context layer for AI agents, moving data from sources into warehouses, lakes, and databases .

- **[Estuary Flow](https://estuary.dev/)**  
  Real-time data pipeline platform with CDC capture and materialization; provides native dashboards and an OpenMetrics API for monitoring freshness, throughput, backlog, and errors via Prometheus .

## Open-Source GitHub Projects

- **[Debezium](https://github.com/debezium/debezium)**  
  The de facto open-source CDC platform (Apache 2.0) with 18 source and 25 sink connectors; captures row-level changes from databases and streams them to Kafka, Kinesis, Pub/Sub, Pulsar, and more, with durable offset tracking that resumes exactly where it left off after outages .

- **[OLake](https://github.com/datazip-inc/olake)**  
  High-performance open-source data ingestion engine for replicating databases (PostgreSQL, MySQL, MongoDB, Oracle, MSSQL, DB2), Kafka, and S3 into Apache Iceberg or Parquet; includes full load + CDC with automatic schema discovery, a self-serve UI, and benchmarks claiming 12.5× faster full load than Fivetran for Postgres→Iceberg .

- **[PeerDB](https://github.com/PeerDB-io/peerdb)**  
  PostgreSQL-focused CDC and query replication tool; uses logical replication to read WAL changes, supports initial load followed by continuous sync to warehouses like Snowflake, BigQuery, and ClickHouse, with configurable sync intervals and batch sizes .

- **[pgroll](https://github.com/xataio/pgroll)**  
  Zero-downtime, reversible schema migration tool for PostgreSQL; creates virtual schemas using views over physical tables, allowing old and new schema versions to coexist during client rollout, with automatic backfilling and instant rollback .

- **[Airbyte OSS](https://github.com/airbytehq/airbyte)**  
  Open-source version of Airbyte's data replication platform; self-hostable with connectors for databases, APIs, and files, suitable for teams that want managed-pipeline functionality without SaaS dependency .

### Additional Strong Open-Source Options

- **Kafka Connect** — The runtime that hosts Debezium connectors; provides distributed, scalable CDC pipeline infrastructure with offset management.
- **Apache NiFi** — Flow-based data integration tool with processors for database CDC and migration workflows, though heavier than Debezium for pure CDC.
- **pg_dump / pg_restore with logical replication** — Native PostgreSQL tooling for initial snapshot combined with logical replication slots for custom CDC pipelines.
- **gh-ost / pt-online-schema-change** — Online schema change tools for MySQL that avoid locking during table alterations, complementary to data migration tooling.

**Frameworks for building custom systems**: Combine **Debezium** as the CDC engine with **Kafka Connect** for distributed pipeline orchestration, **OLake** for direct database-to-Iceberg replication with high throughput, **PeerDB** for PostgreSQL-centric warehouse sync, and **pgroll** for zero-downtime schema changes alongside data migration. For a managed alternative without infrastructure overhead, **AWS DMS** or **Google DMS** provide CDC-only modes that keep targets available.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- "Zero downtime" in practice requires careful planning: initial snapshots still consume source resources, CDC lag must be monitored, and cutover windows may still be needed for final synchronization and DNS/connection string changes.
- Open-source CDC tools require database-level configuration (logical replication slots, binlog retention, WAL settings) and ongoing operational ownership; misconfigured replication slots can cause disk exhaustion on source databases.
- Benchmark claims from project maintainers (e.g., OLake vs. Fivetran) are self-reported and may not reflect your specific workload, schema complexity, or network conditions.

---

**Made for data engineers, platform teams, DBA teams, and developers building transparent, vendor-neutral database migration pipelines.**  
Let's make zero-downtime migration more open, observable, and self-hostable.
