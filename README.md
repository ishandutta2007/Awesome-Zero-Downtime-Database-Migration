# Awesome-Zero-Downtime-Database-Migration

## Top Zero-Downtime Database Migration Ecosystem



**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on Live Data Replication, Change Data Capture & Schema Migration*  

**Last updated: March 2026**



This repository tracks notable **SaaS platforms** and **open-source projects** for **Zero-Downtime Database Migration**. These tools move data between databases—homogeneous or heterogeneous—while keeping source systems live, using initial snapshots followed by continuous change data capture (CDC) to synchronize changes until a brief cutover window.



**Examples** include MongoDB Atlas Live Migration, AWS DMS, Google Database Migration Service, Azure Database Migration Service, Striim, Arcion, Qlik Replicate, Fivetran, Airbyte, Estuary Flow, and their open-source equivalents (the category leaders and notable projects).



**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosted CDC pipelines, transparent replication engines, and schema migration tooling—ideal for platform teams, data engineers, and developers building vendor-neutral migration workflows without per-GB or per-row SaaS pricing.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [Sector Overview & Market Dynamics](#sector-overview--market-dynamics)

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## Sector Overview & Market Dynamics

The global data and database migration market (spanning live replication and change data capture) is estimated at **$10.6B–$19.0B in 2025** and projected to reach **$12.8B–$24.0B in 2026** (growing at ~12%–17% CAGR), driven by cloud modernization, real-time analytics, and AI readiness. Structurally, the sector is **moderately concentrated at the hyperscaler layer but fragmented across independent specialists**—cloud giants (AWS, Google Cloud, Microsoft) capture the bulk of native cloud-onboarding migrations, while multi-cloud and heterogeneous CDC workloads remain highly competitive among independent SaaS vendors and open-source ecosystems rather than winner-take-all.



## SaaS/Hosted Platforms

| Platform | Company Size (Revenue / Valuation) | Overview & Capabilities | Starting Paid Price | Free Tier / Trial Limit |
| :--- | :--- | :--- | :--- | :--- |
| **[AWS Database Migration Service (DMS)](https://aws.amazon.com/dms/)** | **~$717B** FY25 revenue (~$2.7T market cap) | Managed homogeneous & heterogeneous migration across MySQL, MariaDB, PostgreSQL, Oracle, and SQL Server; supports Full Load, Full Load + CDC, or CDC-only modes. | **$0.0186/hr** (~**$13.58/mo**) Single-AZ `dms.t3.micro` (US East) or **$0.0819/DCU-hr** DMS Serverless (+ **$0.115/GB-mo** extra SSD >50 GB) | **750 hrs/mo** Single-AZ `dms.t3.micro` + **50 GB** SSD for **12 months** (pre-July 2025 accounts) or **$100** promotional credits |
| **[Google Database Migration Service](https://cloud.google.com/database-migration)** | **~$402.8B** FY25 revenue (~$3.5T market cap) | Managed serverless migration to Cloud SQL and AlloyDB with initial snapshots and continuous replication for homogeneous & heterogeneous engines. | **$0** for homogeneous migrations; heterogeneous starts at **$0.40/GiB** backfill + **$2.00/GiB** CDC (0–2,500 GiB/mo) | **Unlimited free forever** for homogeneous MySQL/PostgreSQL migrations; first **500 GiB/mo** heterogeneous backfill free forever |
| **[Azure Database Migration Service](https://azure.microsoft.com/en-us/products/database-migration)** | **$331.8B** FY26 revenue (~$3.6T market cap) | Azure-native migration service supporting online (minimal downtime) and offline migrations from SQL Server, MySQL, and PostgreSQL to Azure data platforms. | **$0.37/hr** (~**$270/mo**) for 4-vCore Premium tier (online/continuous CDC); Standard tier (offline) is **$0/hr** | Standard tier **free forever** (1-, 2-, 4-vCore offline); Premium 4-vCore tier **free for first 183 days** (6 months) |
| **[Arcion (Databricks Lakeflow Connect)](https://arcion.io/)** | **$7B+ ARR** / **$190B** valuation (Databricks; Arcion acq. $100M+) | Distributed in-memory enterprise CDC replication engine (acquired by Databricks) supporting 20+ OLTP/OLAP sources with zero-impact log capture. | **$0.35/DBU** for Lakeflow Connect serverless ingest (**$0.15/DBU** classic Lakeflow Jobs compute on AWS/GCP) | **100 DBUs/workspace/day** free allowance on Lakeflow Connect + **14-day free trial** with **$400** credits (cloud VMs billed separately) |
| **[MongoDB Atlas Live Migration Service](https://www.mongodb.com/docs/atlas/)** | **$2.46B** FY26 revenue (~$25B market cap) | Built-in push/pull live migration for MongoDB 6.0.8+ clusters to Atlas; tracks replication lag and signals `readyForCutover` for minimal-downtime switchover. | **$0.011/hr** (Flex tier, **$8–$30/mo** cap, up to 5 GB) or **$0.08/hr** (~**$57/mo**) for M10 dedicated cluster ($0 migration tool fee) | **M0 Free Tier forever** (**512 MB** storage, shared RAM/vCPU); Flex/Dedicated cluster usage billed separately |
| **[Qlik Replicate](https://www.qlik.com/us/products/qlik-replicate)** | **~$750M** est. revenue / **~$10B** valuation | High-performance enterprise CDC platform for heterogeneous database, warehouse, and lake replication via remote transaction-log scanning and graphical UI. | **~$10,000/yr** starting entry package (AWS Marketplace / single-core source-to-target annual license) | **No free tier or self-serve trial** for client-managed Replicate; **14-day free trial** on Qlik Talend Cloud (sales-led PoC for Replicate) |
| **[Fivetran](https://www.fivetran.com/)** | **$300M+ ARR** ($600M+ w/ dbt Labs) / **$5.6B** valuation | Fully managed ELT & database replication platform with automated schema drift handling for syncing operational databases into cloud warehouses. | **$500 per 1M MAR** (Monthly Active Rows) on Standard tier, with a **$5/mo minimum** per active connection | **Free Plan forever** up to **500,000 MAR/month** and **5,000** transformation runs/month; **14-day free trial** on paid tiers |
| **[Striim](https://www.striim.com/)** | **~$44.7M** est. revenue ($108.5M+ funding raised) | Real-time data integration & CDC streaming platform for database-to-database/warehouse migration with exactly-once delivery and in-flight SQL transforms. | **$0.50–$0.68/vCPU-hr** (Striim Cloud PAYG) + data transfer/event fees | **Striim Developer free forever** up to **25M events/month** (sandbox, no SLA); **14-day free trial** on cloud marketplace |
| **[Airbyte](https://airbyte.com/)** | **~$18M–$20M** est. ARR / **$1.5B** valuation | Cloud & hybrid data replication platform with 600+ connectors supporting CDC from databases into warehouses, lakes, and AI data pipelines. | **$20/mo** Standard Plan (includes 5 credits; extra **$5/credit**; Plus starts at **$189/mo** for 40 credits) | **14-day free trial** with **400 credits** (~100 GB syncs, no card required); **Airbyte Core OSS** is **free forever** (self-hosted) |
| **[Estuary Flow](https://estuary.dev/)** | **~$1M–$10M** est. ARR / **~$100M–$250M** est. valuation ($24M raised) | Sub-second real-time CDC & streaming ETL platform with native Prometheus/OpenMetrics monitoring for continuous database migration and materialization. | **$0.50/GB** of CDC data moved + **$100/mo per connector instance** (or **~$750/mo** per 1 TB block on AWS Marketplace) | **Free Tier forever** up to **10 GB/month** CDC data and **2 active connector instances** (plus **30-day** full Cloud trial on upgrade) |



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
