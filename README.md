<p align="center">
  <img src="./assets/banner.svg" alt="Awesome Enterprise Database Infrastructure Banner" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <img src="https://img.shields.io/badge/Category-Enterprise%20Database%20Infrastructure-0ea5e9?style=flat-square" alt="Category" />
  <img src="https://img.shields.io/badge/Updated-December%202026-10b981?style=flat-square" alt="Last Updated" />
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🗄️ Awesome Enterprise Database Infrastructure

> **Curated Directory of Enterprise Database Infrastructure, Cloud DBaaS Platforms, Distributed SQL Engines, MPP Analytical Warehouses & Kubernetes Database Operators**

This repository tracks notable **SaaS/commercial cloud database platforms** and **open-source database infrastructure projects** for **Enterprise Database Infrastructure**. These engines, clusters, and DBaaS control planes power mission-critical OLTP transactions, petabyte-scale OLAP data warehouses, globally distributed active-active SQL clusters, high-availability failover topologies, and automated cloud-native database lifecycle management.

Whether you are a **DBA, database architect, SRE, or platform engineer** evaluating managed cloud databases (Amazon Aurora, Google AlloyDB, Azure SQL, Oracle Autonomous Database, Snowflake, MongoDB Atlas) or self-hosted open-source engines (PostgreSQL, ClickHouse, TiDB, CockroachDB, Supabase, Valkey, CloudNativePG), this guide provides transparent pricing, free-tier limits, and community traction at a glance.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

---

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#-saashosted-platforms)
- [🛠️ Open-Source GitHub Projects](#-open-source-github-projects)
- [⭐ Star History](#-star-history)
- [🤝 How to Contribute](#-how-to-contribute)
- [⚠️ Disclaimer](#-disclaimer)

---

## 📊 Sector Overview & Market Dynamics

The global **Enterprise Database Management System (DBMS)** and **Database-as-a-Service (dbPaaS)** market is valued at approximately **$132 billion to $161 billion** in 2025–2026 (with broader enterprise data management reaching up to $395 billion), growing at a **10%–18% CAGR** driven by cloud migrations, real-time analytics, and AI/vector workloads.

The sector exhibits a **concentrated, oligopolistic core** dominated by cloud hyperscalers and legacy software titans (Amazon Web Services, Google Cloud, Microsoft, Oracle, IBM, and SAP), while remaining **moderately fragmented at the specialized workload layer** where independent cloud-native platforms (Snowflake, MongoDB, Cockroach Labs) and open-source engines thrive.

---

## ☁️ SaaS/Hosted Platforms

*Sorted by company size (annual revenue / market valuation, descending).*

| Product | Company Size (Revenue / Valuation) | Description | Pricing | Free Tier Limits |
| :--- | :--- | :--- | :--- | :--- |
| **[Amazon RDS & Amazon Aurora](https://amazon.com)** | **~$638B+ revenue** (~$2.3T+ market cap) | Industry-standard managed relational database cloud supporting PostgreSQL, MySQL, MariaDB, Oracle, SQL Server, and cloud-native Aurora with distributed storage and Multi-AZ failover. | **Aurora Serverless v2:** starts at **$0.06/hour** (0.5 ACU min at $0.12/ACU-hour) + **$0.10/GB-month** storage; **Provisioned:** starts around **$0.26/hour** | **RDS Free Tier (12 months):** 750 hours/month of `db.t3.micro`/`db.t4g.micro`; **Aurora:** **$100–$200 in AWS credits** for up to 12 months; **Aurora DSQL:** 100,000 DPUs & 1 GB storage/month (Always Free) |
| **[Google Cloud SQL & AlloyDB for PostgreSQL](https://google.com)** | **~$350B+ revenue** (~$2.2T+ market cap) | Managed enterprise database infrastructure combining Cloud SQL with AlloyDB's disaggregated storage-compute architecture, columnar engine acceleration, and Vertex AI integration. | **AlloyDB:** starts at **$0.066/vCPU-hour** + **$0.0112/GB-hour** RAM + **$0.30/GB-month** storage; **AlloyDB Express:** ~$0.115/CU-hour | **AlloyDB Express (12 months):** 50 Compute Units & 2 GB storage/month; **30-day free trial cluster**; plus **$300 GCP credits for 90 days** |
| **[Azure SQL Managed Instance & Azure Cosmos DB](https://microsoft.com)** | **~$261B+ revenue** (~$3.1T+ market cap) | Fully managed, evergreen SQL Server and globally distributed multi-model database services offering automated patching, instance pools, and 99.999% multi-region availability. | **SQL Managed Instance:** starts around **$1,000/month** (General Purpose); **Cosmos DB:** starts at **$24–$25/month** (1,000 RU/s) | **SQL MI (12 months):** 720 vCore hours/month & 64 GB storage (1 instance/subscription); **Cosmos DB (Lifetime Free Tier):** 1,000 RU/s & 25 GB storage/account |
| **[IBM Db2 on Cloud](https://ibm.com)** | **~$62.8B revenue** (~$200B+ market cap) | Enterprise-grade managed relational database delivering BLU Acceleration in-memory columnar processing, high-availability disaster recovery (HADR), and independent compute/storage scaling. | **Standard Plan:** starts at **$99/month** (billed hourly); **Enterprise Plan:** starts at **$946–$969/month** | **Lite Plan (Always Free):** 200 MB storage, max 15 simultaneous connections, 1 schema (requires manual reactivation every 30 days) |
| **[Oracle Exadata Database Service & Autonomous Database](https://oracle.com)** | **~$53B+ revenue** (~$450B+ market cap) | Engineered cloud database infrastructure uniting Smart Scan storage servers, RDMA over Converged Ethernet (RoCE), Real Application Clusters (RAC), and self-tuning Autonomous Database automation. | Starts at **$0.336/ECPU-hour** (License Included) or **$0.0807/ECPU-hour** (BYOL) + **$0.0299/GB/month** storage; Developer instance at **$0.0391/hour** | **Always Free:** 2 Autonomous Database instances, 20 GB storage per instance, max 30 simultaneous sessions; plus **$300 in free credits for 30 days** |
| **[SAP HANA Cloud](https://sap.com)** | **~$36B+ revenue** (~$280B+ market cap) | In-memory multi-model cloud database unifying HTAP transactional and analytical processing, spatial/graph engines, and native integration across SAP enterprise applications. | Starts at **€0.75–$1.00/Capacity Unit/month** (billed via Capacity Units based on T-shirt sizing) | **30-day free trial:** shared-tenant environment with sample data & limited features; **SAP BTP `hana-free`:** permanent free tier with restricted storage/memory for non-production |
| **[Snowflake AI Data Cloud](https://snowflake.com)** | **~$4.68B revenue** (~$100B+ market cap) | Cloud data warehouse and enterprise database platform separating compute and storage for elastic multi-cluster concurrency, Hybrid Tables (Unistore OLTP), and cross-cloud data sharing. | **Standard Edition:** starts at **$2.00/credit** (on-demand) + **$23/TB/month** storage | **30-day free trial:** **$400 in free usage credits** (no credit card required) |
| **[MongoDB Atlas](https://mongodb.com)** | **~$2.46B revenue** (~$22B–$27B market cap) | Global multi-cloud document database platform providing automated sharded clusters, multi-region replica sets, Atlas Vector Search, and enterprise security controls. | **Flex Tier:** starts at **$8/month** ($0.011/hour, capped at $30/month); **Dedicated (M10):** starts at **$57–$60/month** (~$0.08/hour, 10 GB storage) | **M0 Free Cluster (Always Free):** 512 MB storage, shared RAM/vCPU, max 100 ops/sec & 500 connections (auto-pauses after 30 days idle) |
| **[Teradata VantageCloud](https://teradata.com)** | **~$1.66B revenue** (~$3B+ market cap) | Hybrid and multi-cloud enterprise data warehouse infrastructure built for high-concurrency MPP SQL workloads, workload management (TASM), and ClearScape in-database analytics. | Starts at **$4.80–$6.00+/hour** (cloud instances) or **~$9,000/month** (Enterprise, billed annually) + **$23/TB/month** storage | **30-day cloud trial** (via invitation/marketplace); **ClearScape Analytics Experience:** free ephemeral sandbox with JupyterLab & restricted Vantage instance for demos/testing |
| **[CockroachDB Cloud](https://cockroachlabs.com)** | **~$100M–$160M+ est. ARR** ($5B private valuation) | Distributed SQL database infrastructure engineered for geo-partitioned data residency, active-active multi-region writes, serializable ACID transactions, and zero-downtime upgrades. | **Basic (Serverless):** starts at **$0/month** (pay-as-you-go above free limits, scales to zero) | **Always Free (Basic):** 50 million Request Units (RUs) & 10 GiB storage per month |

---

## 🛠️ Open-Source GitHub Projects

*Sorted by GitHub Stars_Count (descending).*

- **[Supabase (`supabase/supabase`)](https://github.com/supabase/supabase)** [![GitHub_Stars](https://img.shields.io/github/stars/supabase/supabase?style=social&color=white)](https://github.com/supabase/supabase/stargazers)  
  Open-source Postgres development platform providing a full-featured PostgreSQL database, authentication, instant APIs, edge functions, realtime subscriptions, and pgvector AI storage.

- **[ClickHouse (`ClickHouse/ClickHouse`)](https://github.com/ClickHouse/ClickHouse)** [![GitHub_Stars](https://img.shields.io/github/stars/ClickHouse/ClickHouse?style=social&color=white)](https://github.com/ClickHouse/ClickHouse/stargazers)  
  Blazing-fast open-source column-oriented OLAP database utilizing SIMD vectorized execution and aggressive columnar compression to query petabytes in milliseconds.

- **[TiDB (`pingcap/tidb`)](https://github.com/pingcap/tidb)** [![GitHub_Stars](https://img.shields.io/github/stars/pingcap/tidb?style=social&color=white)](https://github.com/pingcap/tidb/stargazers)  
  Cloud-native, MySQL-compatible open-source distributed HTAP database separating stateless SQL compute from TiKV row storage and TiFlash columnar storage for elastic horizontal scale.

- **[CockroachDB (`cockroachdb/cockroach`)](https://github.com/cockroachdb/cockroach)** [![GitHub_Stars](https://img.shields.io/github/stars/cockroachdb/cockroach?style=social&color=white)](https://github.com/cockroachdb/cockroach/stargazers)  
  Resilient distributed SQL database engineered for horizontal scalability, automated range splitting/rebalancing, and multi-datacenter survivability.

- **[Valkey (`valkey-io/valkey`)](https://github.com/valkey-io/valkey)** [![GitHub_Stars](https://img.shields.io/github/stars/valkey-io/valkey?style=social&color=white)](https://github.com/valkey-io/valkey/stargazers)  
  Linux Foundation-backed, open-source high-performance in-memory key-value and data structure store serving as the community-driven successor to Redis.

- **[TimescaleDB (`timescale/timescaledb`)](https://github.com/timescale/timescaledb)** [![GitHub_Stars](https://img.shields.io/github/stars/timescale/timescaledb?style=social&color=white)](https://github.com/timescale/timescaledb/stargazers)  
  Open-source time-series and real-time analytics database engineered as a PostgreSQL extension with automatic hypertable partitioning, columnar compression, and continuous aggregates.

- **[PostgreSQL (`postgres/postgres`)](https://github.com/postgres/postgres)** [![GitHub_Stars](https://img.shields.io/github/stars/postgres/postgres?style=social&color=white)](https://github.com/postgres/postgres/stargazers)  
  Flagship open-source object-relational database renowned for reliability, strict ACID compliance, MVCC concurrency, extensible indexing (GIN, GiST, BRIN, HNSW), and logical/physical replication.

- **[Vitess (`vitessio/vitess`)](https://github.com/vitessio/vitess)** [![GitHub_Stars](https://img.shields.io/github/stars/vitessio/vitess?style=social&color=white)](https://github.com/vitessio/vitess/stargazers)  
  CNCF graduated open-source database clustering system for horizontally sharding MySQL across Kubernetes and cloud regions with VTGate connection pooling and online resharding.

- **[QuestDB (`questdb/questdb`)](https://github.com/questdb/questdb)** [![GitHub_Stars](https://img.shields.io/github/stars/questdb/questdb?style=social&color=white)](https://github.com/questdb/questdb/stargazers)  
  High-throughput open-source time-series database built in Java and C++ with zero-GC vectorized SQL execution, InfluxDB Line Protocol ingestion, and out-of-order writes.

- **[Apache Doris (`apache/doris`)](https://github.com/apache/doris)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/doris?style=social&color=white)](https://github.com/apache/doris/stargazers)  
  High-performance, real-time MPP analytical database based on a vectorized execution engine delivering sub-second multi-table joins and federated lakehouse queries.

- **[ScyllaDB (`scylladb/scylladb`)](https://github.com/scylladb/scylladb)** [![GitHub_Stars](https://img.shields.io/github/stars/scylladb/scylladb?style=social&color=white)](https://github.com/scylladb/scylladb/stargazers)  
  Monstrously fast, low-latency C++ wide-column NoSQL database engineered with a shard-per-core Seastar architecture, drop-in compatible with Apache Cassandra and DynamoDB.

- **[StarRocks (`StarRocks/starrocks`)](https://github.com/StarRocks/starrocks)** [![GitHub_Stars](https://img.shields.io/github/stars/StarRocks/starrocks?style=social&color=white)](https://github.com/StarRocks/starrocks/stargazers)  
  Next-generation open-source vectorized MPP analytical database delivering sub-second multi-table joins, real-time upserts, and federated Apache Iceberg/Hive lakehouse queries.

- **[FerretDB (`FerretDB/FerretDB`)](https://github.com/FerretDB/FerretDB)** [![GitHub_Stars](https://img.shields.io/github/stars/FerretDB/FerretDB?style=social&color=white)](https://github.com/FerretDB/FerretDB/stargazers)  
  Truly open-source (Apache 2.0) MongoDB-compatible document database engine built on top of PostgreSQL, combining document APIs with enterprise relational reliability.

- **[YugabyteDB (`yugabyte/yugabyte-db`)](https://github.com/yugabyte/yugabyte-db)** [![GitHub_Stars](https://img.shields.io/github/stars/yugabyte/yugabyte-db?style=social&color=white)](https://github.com/yugabyte/yugabyte-db/stargazers)  
  High-performance, Apache 2.0-licensed distributed SQL database reusing PostgreSQL's query layer atop a Raft-replicated DocDB storage engine for active-active multi-region resilience.

- **[CloudNativePG (`cloudnative-pg/cloudnative-pg`)](https://github.com/cloudnative-pg/cloudnative-pg)** [![GitHub_Stars](https://img.shields.io/github/stars/cloudnative-pg/cloudnative-pg?style=social&color=white)](https://github.com/cloudnative-pg/cloudnative-pg/stargazers)  
  CNCF open-source Kubernetes operator managing the full lifecycle of highly available PostgreSQL clusters with automated failover, rolling updates, PgBouncer pooling, and S3 WAL PITR.

- **[Patroni (`patroni/patroni`)](https://github.com/patroni/patroni)** [![GitHub_Stars](https://img.shields.io/github/stars/patroni/patroni?style=social&color=white)](https://github.com/patroni/patroni/stargazers)  
  Industry-standard open-source template for high-availability PostgreSQL clustering using etcd, Consul, or Kubernetes DCS for automated leader election and zero-data-loss failover.

- **[MariaDB Server (`MariaDB/server`)](https://github.com/MariaDB/server)** [![GitHub_Stars](https://img.shields.io/github/stars/MariaDB/server?style=social&color=white)](https://github.com/MariaDB/server/stargazers)  
  High-performance open-source relational database featuring Galera Cluster multi-master synchronous replication, ColumnStore analytical engine, and temporal tables.

- **[Zalando Postgres Operator (`zalando/postgres-operator`)](https://github.com/zalando/postgres-operator)** [![GitHub_Stars](https://img.shields.io/github/stars/zalando/postgres-operator?style=social&color=white)](https://github.com/zalando/postgres-operator/stargazers)  
  Battle-tested open-source Kubernetes operator automating Patroni-backed PostgreSQL clusters with self-healing failover, automated backups, and connection pooling.

- **[Microsoft DocumentDB (`microsoft/documentdb`)](https://github.com/microsoft/documentdb)** [![GitHub_Stars](https://img.shields.io/github/stars/microsoft/documentdb?style=social&color=white)](https://github.com/microsoft/documentdb/stargazers)  
  Open-source (MIT) MongoDB-compatible document database engine built on PostgreSQL, delivering native BSON storage and vector search capabilities.

- **[KubeBlocks (`apecloud/kubeblocks`)](https://github.com/apecloud/kubeblocks)** [![GitHub_Stars](https://img.shields.io/github/stars/apecloud/kubeblocks?style=social&color=white)](https://github.com/apecloud/kubeblocks/stargazers)  
  Unified open-source Kubernetes DBaaS control plane managing production clusters across PostgreSQL, MySQL, MongoDB, Redis/Valkey, Kafka, ClickHouse, and Qdrant.

- **[Apache Cloudberry (`apache/cloudberry`)](https://github.com/apache/cloudberry)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/cloudberry?style=social&color=white)](https://github.com/apache/cloudberry/stargazers)  
  Open-source Massively Parallel Processing (MPP) analytical data warehouse derived from PostgreSQL and Greenplum for enterprise petabyte-scale BI and SQL analytics.

- **[Percona XtraDB Cluster (`percona/percona-xtradb-cluster`)](https://github.com/percona/percona-xtradb-cluster)** [![GitHub_Stars](https://img.shields.io/github/stars/percona/percona-xtradb-cluster?style=social&color=white)](https://github.com/percona/percona-xtradb-cluster/stargazers)  
  Enterprise-grade open-source drop-in replacement for MySQL featuring synchronous multi-master Galera replication, thread pooling, and enterprise observability/security enhancements.

---

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Enterprise-Database-Infrastructure&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Enterprise-Database-Infrastructure&type=date&legend=top-left)

---

## 🤝 How to Contribute

Contributions are welcome! Please open a Pull Request or Issue to:
- Add new enterprise SaaS/hosted database platforms or open-source database infrastructure projects.
- Update pricing, free-tier limits, or architectural descriptions.
- Keep descriptions factual and link directly to official documentation or GitHub repositories.

---

## 💖 Support

Thank you for checking out **Awesome Enterprise Database Infrastructure**! If you found this directory helpful, please consider:
- ⭐ **Starring** the repository
- 🍴 **Forking** it to customize or contribute
- 📢 **Sharing** it with your team, fellow DBAs, SREs, and platform engineers

If you'd like to support ongoing curation and maintenance, you can also buy me a coffee via the **[GitHub Sponsor Dashboard](https://github.com/sponsors/ishandutta2007)**.

---

## ⚠️ Disclaimer

Pricing, free-tier limits, and company revenue/valuation figures are compiled from publicly available sources as of late 2026 and are subject to change. Always verify current rates on the respective vendor's official pricing page.
