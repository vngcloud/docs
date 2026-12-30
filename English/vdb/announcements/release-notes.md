# Release Notes

Summary of updates and new features across all engines in the vDB service.

***

## December 2026 - vDB PostgreSQL Cluster (RDS) — PostgreSQL 18, metric and log monitoring

GreenNode adds **PostgreSQL 18** to PostgreSQL Cluster (RDS) and lets you view cluster metrics and logs through vMonitor Platform. These features are available in both the **HCM** and **HAN** regions.

* **PostgreSQL 18:** select PostgreSQL 18 in the **Engine Version** field when creating a cluster. Clusters already running an older version keep running as before.
* **Metrics:** the **Monitor** tab of the cluster detail page includes charts for connections, memory, cache, replication, and the resources of each node. You can build your own dashboards and create alarms on vMonitor Platform.
* **Logs:** assign the cluster to a log project on vMonitor Platform to view its logs, including error logs and failed logins. You can quickly view logs in the **Monitor** tab, or view and search all logs on vMonitor Platform.
* **pg_cron in HAN:** the pg_cron extension is available in both the HCM and HAN regions.
* Learn more at [Create and Manage PostgreSQL Cluster](../relational-database-service-rds/postgresql/postgresql-cluster/create-and-manage-postgresql-cluster.md) and [PostgreSQL Cluster Extensions](../relational-database-service-rds/postgresql/postgresql-cluster/vdb-postgresql-cluster-extensions.md).

---

## December 2026 - vDB Redis Cluster (MDS) — metric and log monitoring

GreenNode lets you view the metrics and logs of Redis Cluster (MDS) through vMonitor Platform.

* **Metrics in HCM:** the **Monitor** tab of the cluster detail page includes charts for connections, commands, CPU, memory, replication, and node status. You can build your own dashboards and create alarms on vMonitor Platform. Metrics are currently available in the HCM region only.
* **Logs in HCM and HAN:** assign the cluster to a log project on vMonitor Platform to view its logs. You can quickly view logs in the **Monitor** tab, or view and search all logs on vMonitor Platform.
* Learn more at [Manage a Redis Cluster](../memorystore-database-service-mds/redis-cluster/manage-redis-cluster.md).

---

## November 2026 - vDB PostgreSQL Cluster (RDS) — Resize Instance Type and Multi-AZ in HAN

GreenNode adds **Resize Instance Type** to PostgreSQL Cluster (RDS) and makes the **Multi-AZ** mode available in the HAN region.

* **Resize Instance Type:** change the instance type (CPU/RAM) of the whole cluster up or down, without creating a new cluster, moving data, or changing the connection string. Available in both HCM and HAN.
* During a resize, the Writer switches to a new node exactly once, so writes may fail for a short moment. If a resize fails, the system automatically reverts the cluster to its previous configuration; data is not affected.
* **Multi-AZ in HAN:** the Multi-AZ mode is available in the HAN region with two availability zones, HAN01-1A and HAN01-1B.
* Learn more at [Create and Manage PostgreSQL Cluster](../relational-database-service-rds/postgresql/postgresql-cluster/create-and-manage-postgresql-cluster.md) and [Create a Multi-AZ PostgreSQL Cluster](../relational-database-service-rds/postgresql/postgresql-cluster/create-multi-az-postgresql-cluster.md).

---

## November 2026 - vDB Redis Cluster (MDS) — Resize Instance Type in HCM and instance type check on restore

GreenNode makes **Resize Instance Type** for Redis Cluster (MDS) available in the **HCM** region and adds an instance type check when restoring from a backup.

* **Resize Instance Type in HCM:** previously available in HAN only, the feature is now available in both HCM and HAN.
* **Instance type check on restore:** when you create a cluster from a backup, the system checks whether the new instance type has enough memory to hold the backup's data, based on the Redis memory in use (`used_memory`) recorded when the backup was created. If it does not, the system returns an error right away and does not create the cluster.
* Learn more at [Create a Redis Cluster](../memorystore-database-service-mds/redis-cluster/create-redis-cluster.md) and [Manage a Redis Cluster](../memorystore-database-service-mds/redis-cluster/manage-redis-cluster.md).

---

## November 2026 - vDB OpenSearch Cluster (ODS) — versions 2.8 and 2.12

GreenNode adds **OpenSearch 2.8** and **2.12** to OpenSearch Cluster (ODS).

* **New versions:** OpenSearch Cluster supports 4 versions: 2.8, 2.12, 2.15, and 2.17. Each version has its own default Configuration Group.
* Learn more at [Create an OpenSearch Cluster](../opensearch-cluster-database-ods/cac-tinh-nang-cua-opensearch-cluster/khoi-tao-opensearch-cluster.md) and [Work with Configuration Group](../opensearch-cluster-database-ods/cac-tinh-nang-cua-opensearch-cluster/lam-viec-voi-configuration-group.md).

---

## October 2026 - vDB Redis Cluster (MDS) — HAN region and Resize Instance Type

GreenNode extends Redis Cluster (MDS) to the **HAN** region and adds **Resize Instance Type**, letting you increase or decrease a cluster's CPU/RAM directly on the portal.

* **New region HAN:** deploy Redis Clusters in Hanoi with availability zones **HAN01-1A** and **HAN01-1B**, alongside the existing HCM region.
* **Resize Instance Type:** change the instance type of the whole cluster up or down, without creating a new cluster, moving data, or changing the endpoint.
* If a resize fails, the system automatically reverts the cluster to its previous configuration; data is not affected.
* Resize Instance Type is currently available in the HAN region only.
* Learn more at [Manage a Redis Cluster](../memorystore-database-service-mds/redis-cluster/manage-redis-cluster.md).

---

## October 2026 - vDB PostgreSQL Cluster (RDS) — pg_cron extension

GreenNode adds the **pg_cron** extension to PostgreSQL Cluster (RDS), letting you schedule recurring SQL statements with cron syntax directly in the database.

* **pg_cron 1.6** is now in the list of supported extensions for PostgreSQL Cluster.
* pg_cron runs jobs in the database set by the `cron.database_name` parameter, which defaults to the first database you create when creating the Cluster. The extension can only be created and used in this database.
* Learn more at [PostgreSQL Cluster Extensions](../relational-database-service-rds/postgresql/postgresql-cluster/vdb-postgresql-cluster-extensions.md) and [PostgreSQL Parameters for Cluster](../relational-database-service-rds/postgresql/postgresql-cluster/postgresql-cluster-parameters.md).

---

## September 2026 - vDB PostgreSQL Cluster (RDS) — Multi-AZ mode

GreenNode adds the **Multi-AZ** mode to PostgreSQL Cluster (RDS) in the HCM region, letting you spread a cluster's Nodes across two or more availability zones so the cluster keeps serving traffic when one zone fails.

* **Choose the mode up front:** the **Availability & Durability** field in the Basic configuration step, offering Single-AZ or Multi-AZ with a description of each.
* **At least 2 availability zones:** pick zones and Subnets in one table in the Network & Security step, one Subnet per zone.
* Keeps the same 1 Primary (Writer) + N Replicas (Reader) architecture, 2–10 nodes, with automatic failover to a remaining zone.
* Requires a VPC with **DNS** enabled; currently available in the HCM region only.
* Learn more at [Create a Multi-AZ PostgreSQL Cluster](../relational-database-service-rds/postgresql/postgresql-cluster/create-multi-az-postgresql-cluster.md).

---

## August 2026 - vDB PostgreSQL Cluster (RDS) — HAN region

GreenNode extends PostgreSQL Cluster (RDS) to the **HAN-01** region, so you can now deploy High Availability PostgreSQL clusters in Hanoi with availability zones **HAN01-1A** and **HAN01-1B**, alongside the existing HCM region.

* **New region HAN-01:** deploy PostgreSQL Clusters in Hanoi in addition to HCM.
* **Two availability zones:** HAN01-1A and HAN01-1B, supporting multi-AZ High Availability and automatic failover.
* Same 1 Writer + N Readers architecture, 2–10 nodes, vBackup integration, and supported extensions (pgvector, timescaledb, postgis...).
* Learn more at [PostgreSQL Cluster](../relational-database-service-rds/postgresql/postgresql-cluster/).

---

## June 2026 - vDB Redis Cluster (MDS)

GreenNode introduces **Redis Cluster (Non-sharding)** for the vDB MemoryStore (MDS) service, bringing a High Availability architecture and comprehensive data protection for Redis workloads in production.

* **1 Master – up to 9 Replicas:** continuous replication, serving read scaling and ready for failover.
* **Automatic Failover:** automatically promotes a Replica to the new Master when the Master fails.
* **Zero-downtime replica scaling:** add/remove one node at a time, ensuring sync completes before each step.
* **vBackup integration:** easily configure Auto/Manual backups and restore from the Backup Center.
* **Supports Redis version 7.x.**
* Learn more at [Redis Cluster](../memorystore-database-service-mds/redis-cluster/README.md).

---

## April 03, 2026 - vDB PostgreSQL Cluster (RDS) <a href="#april_03_2026_postgresql_cluster" id="april_03_2026_postgresql_cluster"></a>

GreenNode has released the PostgreSQL Cluster feature for the vDB Relational service, enabling PostgreSQL deployment with a High Availability architecture, automatic Failover, and flexible scaling for production workloads.

* High Availability architecture: Supports 2 to 10 nodes with automatic failover when the Writer encounters an issue.
* Two separate RW & RO Endpoints: easily scale out heavy-read workloads.
* Built-in vBackup integration: easily configure Backup Policies and Vault Lock in Backup Center.
* Popular extensions supported: pgvector, timescaledb, postgis, pg\_stat\_statements,... suitable for use cases like VectorDB for AI, high-performance real-time analytics, ...
* Learn more at [PostgreSQL Cluster](../relational-database-service-rds/postgresql/postgresql-cluster/).

***

## April 08, 2025 - vDB OpenSearch Cluster (ODS) <a href="#april_08_2025_ods" id="april_08_2025_ods"></a>

GreenNode has released the first version of the vDB OpenSearch service, bringing you a more powerful and efficient log management and data search experience than ever before!

**Highlights:**

* **Easy deployment:** Easily initialize and manage OpenSearch Clusters with just a few simple steps on the vDB interface.
* **Easy log ingestion from multiple sources:** OpenSearch can easily receive logs from various sources within or outside the GreenNode ecosystem such as: Database (PostgreSQL, MySQL, Redis, Kafka, MongoDB), VKS,...
* **Easy scaling:** Flexibly scale up OpenSearch Clusters to meet growing performance and storage demands.
* **Real-time data analysis:** Ability to analyze logs, applications, performance metrics, and security in real-time, with an intuitive and highly interactive interface.
* **Security:** OpenSearch enhances security with features such as Encryption using VNG Managed Keys, Encryption in transit, and Encryption within Cluster. Additionally, you can proactively create and manage Master User Passwords to directly access the OpenSearch Dashboard for real-time data observation and analysis.
* **Easily extensible with diverse plugins:** You can use plugins to extend OpenSearch Cluster usage for various use cases, for example, the kNN plugin can be used for vector search and machine learning applications,...
* **Cost optimization:** Transparent and clear pricing helps you effectively control your budget.

Contact us for further consultation and support!

***

## Oct 02, 2024 - vDB Kafka Cluster (KDS) <a href="#oct_02_2024_kds" id="oct_02_2024_kds"></a>

vDB Kafka Cluster is officially launched, marking an important step in optimizing data processing workflows. vDB Kafka Cluster helps you analyze data and make business decisions quickly and accurately. In addition, the intuitive and easy-to-use user interface will help you get familiar with the tool quickly.

<table data-full-width="true"><thead><tr><th width="169.5">Feature</th><th width="522">Description</th><th width="135">Region</th><th>Documentation</th></tr></thead><tbody><tr><td><strong>Kafka Cluster Management</strong></td><td><p>Managing DB Kafka Cluster is easier than ever through portal interaction, with full feature support including:</p><ul><li><strong>Create cluster:</strong> Easily initialize Kafka clusters with flexible configuration options.</li><li><strong>Adjust broker count:</strong> Increase or decrease the number of brokers to meet data processing demands.</li><li><strong>Expand storage:</strong> Increase storage capacity for brokers when needed.</li><li><strong>Edit configuration:</strong> Customize Kafka parameters to optimize performance and reliability.</li><li><strong>Version</strong>: Supported versions 3.6, 3.6.1, 3.7</li></ul></td><td>HCM03</td><td><a href="../kafka-cluster-kds/bat-dau-voi-kafka-cluster.md">Getting started with DB Kafka Cluster.</a><br><a href="../kafka-cluster-kds/quan-ly-kafka-cluster/">Manage DB Kafka Cluster.</a></td></tr><tr><td><strong>Security and access control</strong></td><td><p>Flexible security and access control mechanisms with features such as:</p><ul><li><strong>Diverse access methods:</strong> Supports mTLS, SASL and Public Accessibility.</li><li><strong>User management:</strong> Create, authorize and delete Kafka users.</li><li><strong>Topic management:</strong> Create, delete, modify topic configuration.</li><li><strong>Certificate update:</strong> Generate new certificates when old certificates expire or are inaccessible.</li><li><strong>Data encryption features</strong>: Encryption at rest (volume), Encryption within the cluster (brokers to brokers), Encryption in transit (clients to brokers)</li></ul></td><td>HCM03</td><td><a href="../kafka-cluster-kds/quan-ly-kafka-cluster/chinh-sua-phuong-thuc-truy-cap.md">Edit access methods</a></td></tr></tbody></table>
