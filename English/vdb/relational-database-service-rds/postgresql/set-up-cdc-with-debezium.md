# Set Up CDC with Debezium

> This guide helps you configure **Change Data Capture (CDC)** from a vDB PostgreSQL Cluster to external systems — Kafka, data pipelines, search indexes — using the **Debezium PostgreSQL Connector**.

***

## Prerequisites

* A PostgreSQL Cluster on vDB (**version 16, 17, or 18**).
* The user creating the Publication must be the owner of the tables, or contact GreenNode Support to create a `FOR ALL TABLES` Publication.

***

## What is CDC and How Does it Differ from Logical Replication?

CDC captures all data changes (INSERT, UPDATE, DELETE) from PostgreSQL and streams them to external systems in real time.

![CDC architecture with Debezium](../../../.gitbook/assets/vdb-cdc-debezium-architecture.png)

|                               | Logical Replication        | CDC (Debezium)             |
| ----------------------------- | -------------------------- | -------------------------- |
| Data destination              | Another PostgreSQL Cluster | Kafka, data pipeline, etc. |
| Who creates Replication Slot? | PostgreSQL automatically   | Debezium on startup        |
| Slot cleanup on stop          | PostgreSQL automatically   | **Must clean up manually** |

***

## Step 1: Request CDC Activation

CDC relies on Logical Replication, so you need to enable Logical Replication on your cluster. This takes two steps: GreenNode Support grants permission to your account, then you enable the feature yourself on the portal.

1. Contact **GreenNode Support** to be granted permission to enable Logical Replication on your cluster. GreenNode Support will grant the `REPLICATION` privilege, along with any other privileges needed, directly to your cluster's existing admin account.
2. On the portal, select **Request Logical Replication** from either location:
   * **Database** list: click the **⋮** icon in the cluster's **Action** column.
   * Cluster detail page: click the **⋮** icon in the top-right corner.

![Select Request Logical Replication from the Database list](../../../.gitbook/assets/vdb-pg-logical-replication-menu-list.png)

![Select Request Logical Replication from the cluster detail page](../../../.gitbook/assets/vdb-pg-logical-replication-menu-detail.png)

3. In the **Request Logical Replication** dialog, check **Enable Logical Replication**, then click **Save**.

![Request Logical Replication dialog](../../../.gitbook/assets/vdb-pg-logical-replication-dialog.png)

4. Verify that the **Logical Replication** field under **General information** shows **Enabled**. Once enabled, **Request Logical Replication** no longer appears in the menu.

![Logical Replication shown as Enabled under General information](../../../.gitbook/assets/vdb-pg-logical-replication-enabled.png)

{% hint style="danger" %}
Once enabled, Logical Replication **cannot be turned off** on the cluster.
{% endhint %}

If your account has not been granted permission by GreenNode Support, clicking **Save** shows a **You don't have permission** message and Logical Replication stays **Disabled**. Contact GreenNode Support to be granted permission, then try again.

![Message shown when the account has not been granted permission](../../../.gitbook/assets/vdb-pg-logical-replication-no-permission.png)

{% hint style="warning" %}
When managing replication slots, do not delete or modify replication slots that do not belong to you. These slots may belong to the system or other Subscriptions — accidentally dropping one may impact the system.
{% endhint %}

***

## Step 2: Check and Configure PostgreSQL Parameters

CDC requires three PostgreSQL parameters to be correctly configured on the source cluster. If not configured, Debezium will fail to connect and adding new replicas from the portal may also fail.

| Parameter               | Required value         | Description                                                                 |
| ----------------------- | ---------------------- | --------------------------------------------------------------------------- |
| `wal_level`             | `logical`              | Required — default is `replica`, which is not sufficient for CDC            |
| `max_replication_slots` | ≥ total slots needed   | Total replication slots for all replicas, subscriptions, and CDC connectors |
| `max_wal_senders`       | ≥ total senders needed | Total WAL sender processes (typically equals `max_replication_slots`)       |

**How to calculate `max_replication_slots` and `max_wal_senders`:**

| Component                               | Slots + senders needed |
| --------------------------------------- | ---------------------- |
| Each replica node in the cluster        | 1 + 1                  |
| Each Subscription (logical replication) | 1 + 1                  |
| Each CDC connector (Debezium)           | 1 + 1                  |

**Example:** 3-node cluster (2 replicas) + 1 CDC connector → `max_replication_slots = 3`, `max_wal_senders = 3`.

{% hint style="warning" %}
Changing `wal_level`, `max_replication_slots`, and `max_wal_senders` requires a **cluster restart**. See [PostgreSQL Cluster Parameters](https://github.com/vngcloud/docs/blob/main/English/vdb/relational-database-service-rds/postgresql/postgresql-cluster-parameters.md) for instructions.
{% endhint %}

***

## Step 3: Create a Publication

A **Publication** defines the set of tables that Debezium will monitor. You must create it before configuring the connector.

1. Connect to the PostgreSQL Cluster using an account with owner rights on the tables to capture.
2. Create a Publication for the tables to capture:

```sql
CREATE PUBLICATION my_cdc_pub FOR TABLE public.orders, public.products;
```

{% hint style="info" %}
To use `FOR ALL TABLES`, contact **GreenNode Support** — this requires superuser privileges on the cluster.
{% endhint %}

3. Verify the Publication:

```sql
SELECT pubname, puballtables, pubinsert, pubupdate, pubdelete
FROM pg_publication;
```

***

## Step 4: Configure the Debezium Connector

**Kafka Connect** is the framework (bundled with Kafka) for running _connectors_ — processes that move data between Kafka and external systems. Connectors are loaded into Kafka Connect as JSON configuration and managed via **REST API**.

The **Debezium PostgreSQL Connector** runs as a _source connector_ inside Kafka Connect: it maintains a connection to the source cluster, watches for data changes in the database, and pushes each change as an event to the corresponding Kafka topic.

Use the **username and password of your admin account** (already granted `REPLICATION` in Step 1) to configure the Debezium PostgreSQL Connector:

```json
{
  "name": "<connector_name>",
  "config": {
    "connector.class": "io.debezium.connector.postgresql.PostgresConnector",
    "database.hostname": "<cluster_hostname>",
    "database.port": "5432",
    "database.user": "<username>",
    "database.password": "<password>",
    "database.dbname": "<database_name>",
    "topic.prefix": "<kafka_topic_prefix>",
    "plugin.name": "pgoutput",
    "publication.name": "my_cdc_pub",
    "slot.name": "<meaningful_slot_name>",
    "table.include.list": "public.orders,public.products",
    "snapshot.mode": "initial"
  }
}
```

| Parameter            | Description                                                                                                                                                             |
| -------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `database.hostname`  | Hostname provided by GreenNode                                                                                                                                          |
| `database.port`      | PostgreSQL connection port                                                                                                                                              |
| `database.user`      | Username of your admin account                                                                                                                                          |
| `database.password`  | Password of your admin account                                                                                                                                          |
| `database.dbname`    | Source database name                                                                                                                                                    |
| `topic.prefix`       | Prefix for Kafka topic names. Each table is published to `<prefix>.<schema>.<table>` — for example: prefix `pg-cdc` → topic `pg-cdc.public.orders`                      |
| `plugin.name`        | Logical decoding plugin (built-in since PG 10, no extension needed)                                                                                                     |
| `publication.name`   | Name of the Publication created in Step 3                                                                                                                               |
| `slot.name`          | Replication slot name — use a meaningful name for easier management                                                                                                     |
| `table.include.list` | List of tables to capture (format: `schema.table`)                                                                                                                      |
| `snapshot.mode`      | Controls whether the connector reads existing table data on startup. In the example, `initial` reads all existing data on first startup, then only records new changes. |

**`snapshot.mode` values:**

| Value               | Meaning                                                                                  |
| ------------------- | ---------------------------------------------------------------------------------------- |
| `initial` (default) | Reads all existing data on first startup, then only records new changes                  |
| `always`            | Re-reads all existing data on every startup                                              |
| `no_data`           | Does not read existing data — only records changes that occur after the connector starts |
| `initial_only`      | Reads existing data once, then stops                                                     |
| `when_needed`       | Reads existing data only when the connector determines it's necessary                    |

See all options at [Debezium PostgreSQL Connector — Snapshot properties](https://debezium.io/documentation/reference/stable/connectors/postgresql.html#postgresql-connector-snapshot-properties).

{% hint style="info" %}
`plugin.name: pgoutput` is built into PostgreSQL since version 10. No additional extension installation is required.
{% endhint %}

Once configuration is complete, save it as `connector-config.json`.

***

## Step 5: Register the Connector via Kafka Connect REST API

Register the connector with:

```bash
curl -X POST http://<kafka-connect-host>:8083/connectors \
  -H "Content-Type: application/json" \
  -d @connector-config.json
```

Check the connector status:

```bash
curl -s http://<kafka-connect-host>:8083/connectors/<connector_name>/status
```

The connector is running normally when both the connector and task `state` are `RUNNING`.

***

## Step 6: Monitor the Replication Slot

{% hint style="warning" %}
Unlike Logical Replication, **Debezium does not delete the Replication Slot when it stops**. If the connector crashes or is removed without cleaning up the slot, the slot continues holding WAL indefinitely → disk full → cluster crash.
{% endhint %}

Periodically check the Replication Slot status by connecting to the PostgreSQL Cluster and running:

```sql
SELECT
    slot_name,
    active,
    pg_size_pretty(pg_wal_lsn_diff(pg_current_wal_lsn(), restart_lsn)) AS wal_lag
FROM pg_replication_slots;
```

When you no longer need the connector, **stop or delete the connector first** (so the slot becomes inactive), **then drop the slot** — a slot that is still active cannot be dropped:

```sql
SELECT pg_drop_replication_slot('<slot_name>');
```

***

## Actions to Avoid

{% hint style="warning" %}
The following actions may cause data loss or disrupt the CDC pipeline.
{% endhint %}

| Action                                                           | Risk                                                        |
| ---------------------------------------------------------------- | ----------------------------------------------------------- |
| Delete the connector without dropping the Replication Slot first | Inactive slot → WAL accumulates → disk full → cluster crash |
| Run `pg_drop_replication_slot()` on a slot that is not yours     | May drop a system slot → replication lost                   |

***

## Result

Once complete, Debezium captures all changes from tables in your Publication and pushes them to Kafka topics in the following format:

```
<topic.prefix>.<schema>.<table>
```

Example: `my-cdc.public.orders`

Check messages on Kafka using `kafka-console-consumer`:

```bash
kafka-console-consumer \
  --bootstrap-server <kafka-host>:9092 \
  --topic my-cdc.public.orders \
  --from-beginning
```

| I want to...                                       | Go to                                                                                                                                                               |
| -------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Configure Logical Replication between two Clusters | [Configure Logical Replication](configure-logical-replication.md)                                                                                                   |
| View cluster configuration parameters              | [PostgreSQL Cluster Parameters](https://github.com/vngcloud/docs/blob/main/English/vdb/relational-database-service-rds/postgresql/postgresql-cluster-parameters.md) |
