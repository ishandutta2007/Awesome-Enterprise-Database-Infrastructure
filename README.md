# Awesome-Enterprise-Database-Infrastructure

# Awesome-Enterprise-Database-Infrastructure

## Top Enterprise Database Infrastructure Ecosystem



**Curated List of SaaS/Commercial Products & Open-Source GitHub Projects**  

*Focused on Mission-Critical Relational & Distributed SQL Databases, High-Availability Clustering, MPP Analytical Warehouses, Multi-Model NoSQL Engines, DBaaS Control Planes & Kubernetes Database Operators*  

**Last updated: December 2026**



This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Enterprise Database Infrastructure**. These engines, clusters, and DBaaS control planes power mission-critical OLTP transactions, petabyte-scale OLAP data warehouses, globally distributed active-active SQL clusters, high-availability failover topologies, and automated cloud-native database lifecycle management.



**Examples** include Oracle Exadata Database Service, Amazon RDS & Aurora, Azure SQL Managed Instance, Google Cloud SQL & AlloyDB, Snowflake, MongoDB Atlas, CockroachDB, IBM Db2 on Cloud, SAP HANA Cloud, and Teradata VantageCloud (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, flagship relational and distributed SQL engines (PostgreSQL, YugabyteDB, TiDB, Vitess, CockroachDB, MariaDB/Percona), high-speed MPP analytical databases (ClickHouse, StarRocks, Apache Cloudberry), open-source NoSQL/document engines (FerretDB, DocumentDB, ScyllaDB, Valkey), and self-healing Kubernetes DBaaS operators (CloudNativePG, KubeBlocks, Zalando Postgres Operator, Percona Operators) — ideal for DBAs, database architects, SREs, and platform engineers.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## SaaS/Hosted Platforms

| Product | Description | Pricing | Free Tier Limits |
| :--- | :--- | :--- | :--- |
| **[Oracle Exadata Database Service & Autonomous Database](https://oracle.com)** | Engineered cloud database infrastructure uniting Smart Scan storage servers, RDMA over Converged Ethernet (RoCE), Real Application Clusters (RAC), and self-tuning Autonomous Database automation. | Starts at **$0.336/ECPU-hour** (License Included) or **$0.0807/ECPU-hour** (BYOL) + **$0.0299/GB/month** storage; Developer instance at **$0.0391/hour** | **Always Free:** 2 Autonomous Database instances, 20 GB storage per instance, max 30 simultaneous sessions; plus **$300 in free credits for 30 days** |
| **[Amazon RDS & Amazon Aurora](https://amazon.com)** | Industry-standard managed relational database cloud supporting PostgreSQL, MySQL, MariaDB, Oracle, SQL Server, and cloud-native Aurora with distributed storage and Multi-AZ failover. | **Aurora Serverless v2:** starts at **$0.06/hour** (0.5 ACU min at $0.12/ACU-hour) + **$0.10/GB-month** storage; **Provisioned:** starts around **$0.26/hour** | **RDS Free Tier (12 months):** 750 hours/month of `db.t3.micro`/`db.t4g.micro`; **Aurora:** **$100–$200 in AWS credits** for up to 12 months; **Aurora DSQL:** 100,000 DPUs & 1 GB storage/month (Always Free) |
| **[Azure SQL Managed Instance & Azure Cosmos DB](https://microsoft.com)** | Fully managed, evergreen SQL Server and globally distributed multi-model database services offering automated patching, instance pools, and 99.999% multi-region availability. | **SQL Managed Instance:** starts around **$1,000/month** (General Purpose); **Cosmos DB:** starts at **$24–$25/month** (1,000 RU/s) | **SQL MI (12 months):** 720 vCore hours/month & 64 GB storage (1 instance/subscription); **Cosmos DB (Lifetime Free Tier):** 1,000 RU/s & 25 GB storage/account |
| **[Google Cloud SQL & AlloyDB for PostgreSQL](https://google.com)** | Managed enterprise database infrastructure combining Cloud SQL with AlloyDB's disaggregated storage-compute architecture, columnar engine acceleration, and Vertex AI integration. | **AlloyDB:** starts at **$0.066/vCPU-hour** + **$0.0112/GB-hour** RAM + **$0.30/GB-month** storage; **AlloyDB Express:** ~$0.115/CU-hour | **AlloyDB Express (12 months):** 50 Compute Units & 2 GB storage/month; **30-day free trial cluster**; plus **$300 GCP credits for 90 days** |
| **[Snowflake AI Data Cloud](https://snowflake.com)** | Cloud data warehouse and enterprise database platform separating compute and storage for elastic multi-cluster concurrency, Hybrid Tables (Unistore OLTP), and cross-cloud data sharing. | **Standard Edition:** starts at **$2.00/credit** (on-demand) + **$23/TB/month** storage | **30-day free trial:** **$400 in free usage credits** (no credit card required) |
| **[MongoDB Atlas](https://mongodb.com)** | Global multi-cloud document database platform providing automated sharded clusters, multi-region replica sets, Atlas Vector Search, and enterprise security controls. | **Flex Tier:** starts at **$8/month** ($0.011/hour, capped at $30/month); **Dedicated (M10):** starts at **$57–$60/month** (~$0.08/hour, 10 GB storage) | **M0 Free Cluster (Always Free):** 512 MB storage, shared RAM/vCPU, max 100 ops/sec & 500 connections (auto-pauses after 30 days idle) |
| **[CockroachDB Cloud](https://cockroachlabs.com)** | Distributed SQL database infrastructure engineered for geo-partitioned data residency, active-active multi-region writes, serializable ACID transactions, and zero-downtime upgrades. | **Basic (Serverless):** starts at **$0/month** (pay-as-you-go above free limits, scales to zero) | **Always Free (Basic):** 50 million Request Units (RUs) & 10 GiB storage per month |
| **[IBM Db2 on Cloud](https://ibm.com)** | Enterprise-grade managed relational database delivering BLU Acceleration in-memory columnar processing, high-availability disaster recovery (HADR), and independent compute/storage scaling. | **Standard Plan:** starts at **$99/month** (billed hourly); **Enterprise Plan:** starts at **$946–$969/month** | **Lite Plan (Always Free):** 200 MB storage, max 15 simultaneous connections, 1 schema (requires manual reactivation every 30 days) |
| **[SAP HANA Cloud](https://sap.com)** | In-memory multi-model cloud database unifying HTAP transactional and analytical processing, spatial/graph engines, and native integration across SAP enterprise applications. | Starts at **€0.75–$1.00/Capacity Unit/month** (billed via Capacity Units based on T-shirt sizing) | **30-day free trial:** shared-tenant environment with sample data & limited features; **SAP BTP `hana-free`:** permanent free tier with restricted storage/memory for non-production |
| **[Teradata VantageCloud](https://teradata.com)** | Hybrid and multi-cloud enterprise data warehouse infrastructure built for high-concurrency MPP SQL workloads, workload management (TASM), and ClearScape in-database analytics. | Starts at **$4.80–$6.00+/hour** (cloud instances) or **~$9,000/month** (Enterprise, billed annually) + **$23/TB/month** storage | **30-day cloud trial** (via invitation/marketplace); **ClearScape Analytics Experience:** free ephemeral sandbox with JupyterLab & restricted Vantage instance for demos/testing |



## Open-Source GitHub Projects



- **[PostgreSQL (`postgres/postgres`)](https://github.com)**  

  Flagship open-source object-relational database renowned for reliability, strict ACID compliance, MVCC concurrency, extensible indexing (GIN, GiST, BRIN, HNSW), and logical/physical replication.



- **[YugabyteDB (`yugabyte/yugabytedb`)](https://github.com)**  

  High-performance, Apache 2.0-licensed distributed SQL database reusing PostgreSQL's query layer atop a Raft-replicated DocDB storage engine for active-active multi-region resilience.



- **[TiDB (`pingcap/tidb`)](https://github.com)**  

  Cloud-native, MySQL-compatible open-source distributed HTAP database separating stateless SQL compute from TiKV row storage and TiFlash columnar storage for elastic horizontal scale.



- **[Vitess (`vitessio/vitess`)](https://github.com)**  

  CNCF graduated open-source database clustering system for horizontally sharding MySQL across Kubernetes and cloud regions with VTGate connection pooling and online resharding.



- **[CockroachDB (`cockroachdb/cockroach`)](https://github.com)**  

  Resilient distributed SQL database engineered for horizontal scalability, automated range splitting/rebalancing, and multi-datacenter survivability.



- **[Percona Server for MySQL & Percona XtraDB Cluster (`percona/percona-xtradb-cluster`)](https://github.com)**  

  Enterprise-grade open-source drop-in replacement for MySQL featuring synchronous multi-master Galera replication, thread pooling, and enterprise observability/security enhancements.



- **[MariaDB Enterprise / Community Server (`MariaDB/server`)](https://github.com)**  

  High-performance open-source relational database featuring Galera Cluster multi-master synchronous replication, ColumnStore analytical engine, and temporal tables.



- **[ClickHouse (`ClickHouse/ClickHouse`)](https://github.com)**  

  Blazing-fast open-source column-oriented OLAP database utilizing SIMD vectorized execution and aggressive columnar compression to query petabytes in milliseconds.



- **[StarRocks (`StarRocks/starrocks`) & Apache Doris (`apache/doris`)](https://github.com)**  

  Next-generation open-source vectorized MPP analytical databases delivering sub-second multi-table joins, real-time upserts, and federated Apache Iceberg/Hive lakehouse queries.



- **[Apache Cloudberry (`apache/cloudberry` - MPP Postgres / Greenplum Successor)](https://github.com)**  

  Open-source Massively Parallel Processing (MPP) analytical data warehouse derived from PostgreSQL and Greenplum for enterprise petabyte-scale BI and SQL analytics.



- **[CloudNativePG (`cloudnative-pg/cloudnative-pg`)](https://github.com)**  

  CNCF open-source Kubernetes operator managing the full lifecycle of highly available PostgreSQL clusters with automated failover, rolling updates, PgBouncer pooling, and S3 WAL PITR.



- **[KubeBlocks (`apecloud/kubeblocks`)](https://github.com)**  

  Unified open-source Kubernetes DBaaS control plane managing production clusters across PostgreSQL, MySQL, MongoDB, Redis/Valkey, Kafka, ClickHouse, and Qdrant.



- **[Zalando Postgres Operator (`zalando/postgres-operator`) & Percona Operators](https://github.com)**  

  Battle-tested open-source Kubernetes operators automating Patroni-backed PostgreSQL, sharded MongoDB, and MySQL XtraDB clusters with self-healing failover and automated backups.



- **[Patroni (`patroni/patroni`)](https://github.com)**  

  Industry-standard open-source template for high-availability PostgreSQL clustering using etcd, Consul, or Kubernetes DCS for automated leader election and zero-data-loss failover.



- **[FerretDB (`FerretDB/FerretDB`) & Microsoft DocumentDB (`microsoft/documentdb`)](https://github.com)**  

  Truly open-source (Apache 2.0 / MIT) MongoDB-compatible document database engines built on top of PostgreSQL, combining document APIs with enterprise relational reliability.



- **[ScyllaDB (`scylladb/scylladb`) & Apache Cassandra (`apache/cassandra`)](https://github.com)**  

  Ultra-high-throughput open-source wide-column NoSQL databases offering linear horizontal scalability, masterless multi-datacenter replication, and DynamoDB API compatibility (`Alternator`).



- **[Valkey (`valkey-io/valkey`) & Dragonfly (`dragonflydb/dragonfly`)](https://github.com)**  

  High-performance open-source in-memory key-value and caching datastores delivering multi-threaded throughput, cluster sharding, and sub-millisecond latency.



- **[PgBouncer (`pgbouncer/pgbouncer`), Supavisor & ProxySQL (`sysown/proxysql`)](https://github.com)**  

  Essential open-source database connection poolers and protocol-aware proxies handling transaction multiplexing, read/write splitting, and zero-downtime primary switchovers.



- **[pgBackRest (`pgbackrest/pgbackrest`) & WAL-G (`wal-g/wal-g`)](https://github.com)**  

  Enterprise open-source database backup and continuous WAL/binlog archiving engines delivering sub-second Point-in-Time Recovery (PITR) to S3/MinIO object storage.



- **[Pigsty (`Vonng/pigsty`)](https://github.com)**
