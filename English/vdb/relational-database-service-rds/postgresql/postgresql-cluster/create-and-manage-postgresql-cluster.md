# Create and Manage PostgreSQL Cluster

PostgreSQL Cluster enables deploying a database with a **1 Writer + N Readers** architecture, ensuring **High Availability** and the ability to **scale read** operations for your application. When the Writer encounters an issue, the system automatically fails over to a Reader without manual intervention.

For more information about concepts, architecture, and the comparison between Single Node and Cluster, please refer to [PostgreSQL Cluster](./).

***

## Create a PostgreSQL Cluster

### Access the vDB Portal

You can access the vDB service interface in 2 ways:

* **Option 1**: Go to the GreenNode homepage at [https://dashboard.console.greennode.ai/](https://dashboard.console.greennode.ai/). On the main interface, navigate to **vServer** and select **vDB Relational** from the list of vServer products/services.
* **Option 2**: Go directly to the vDB Relational homepage at [https://vdb.console.greennode.ai/relational/database](https://vdb.console.greennode.ai/relational/database)

### Create a PostgreSQL Cluster

On the Database management interface, click **Create Database**. The creation process goes through the following steps:

#### Step 1: Basic Configuration

* **Cluster Name**: Enter a name for the cluster (6-20 characters, must start with a letter).
* **Database Engine**: Select **PostgreSQL**.
* **Deployment Type**: Select **Cluster** (this option only appears when the Engine is PostgreSQL).
* **Availability & Durability**: Select **Single-AZ** or **Multi-AZ**. For Multi-AZ, see the dedicated guide at [Create a Multi-AZ PostgreSQL Cluster](create-multi-az-postgresql-cluster.md).

{% hint style="info" %}
When selecting **Cluster** as the Deployment Type, the label changes from "Database Instance Name" to "Cluster Name".
{% endhint %}

**Restore from Backup (optional):**

When selecting **Cluster** as the Deployment Type, the system also displays a **Backup Image** section that allows you to restore the cluster from an existing backup:

* Expand a backup item to view **restore points**.
* Select a restore point if you want to create a cluster with data from that backup.
* If no restore point is selected, the cluster will be created with an empty database.

{% hint style="warning" %}
**Note:** When restoring from a backup, the **Storage Size** of the new cluster must be greater than or equal to the **Backup Size** of the selected backup.
{% endhint %}

#### Step 2: Specifications

* **Engine Version**: Select the PostgreSQL version (e.g., 18, 17, 16...).
* **Flavor**: Select the instance configuration (vCPU, RAM). This configuration applies to **all nodes** in the cluster.
* **Storage Type**: Select the storage disk type.
* **Storage Size**: Select the storage capacity (includes data and logs).
* **Number of Nodes**: Select the number of nodes for the cluster (from 2 to 10). The system will display the corresponding **Role Distribution**:

| Number of Nodes | Role Distribution    |
| --------------- | -------------------- |
| 2               | 1 Writer + 1 Reader  |
| 3               | 1 Writer + 2 Readers |
| 5               | 1 Writer + 4 Readers |
| 10              | 1 Writer + 9 Readers |

#### Step 3: DB Settings

* **Master Username**: Username for managing the database cluster.

{% hint style="warning" %}
**Reserved Usernames:** You must not use the following usernames: `postgres`, `admin`, `cron_admin`, `robot_zmon`, `vngpooler`, `vngpam`, `vngrep`, `vngsuperrole`.
{% endhint %}

* **Master Password**: Password for the master user. The password must meet the following requirements:
  * Length of 8-32 characters.
  * Allowed characters: A-Z, a-z, 0-9, and special characters ($, ^, \_, <, >).
  * Must start with a letter (A-Z or a-z).
  * Must not start or end with a special character.

#### Step 4: Network & Security

* **Cloud Network (VPC & Subnet)**: Select the VPC and Subnet for the cluster. If you don't have one yet, you can create a new one following the guide [here](../../../../vserver/compute/vpc/virtual-private-cloud-vpc.md).
* **Public Accessibility**: Enable if you want the cluster to have a Public IP and be accessible from the Internet; disable if you only want access via Private IP.
* **Multi-AZ**: if you selected **Multi-AZ** in Step 1, this step requires a VPC with DNS enabled and shows a **Subnets** table for zone selection instead of a single Subnet — see [Create a Multi-AZ PostgreSQL Cluster](create-multi-az-postgresql-cluster.md).

{% hint style="warning" %}
**Note:** The Public Accessibility setting can only be selected **once** at the time of creation and cannot be changed afterwards.
{% endhint %}

#### Step 5: DB Options

* **Database Name**: Name of the database that will be automatically initialized.
* **DB Configuration Group** (optional): Select a Configuration Group to apply to the cluster.

#### Step 6: Backup Settings

{% hint style="info" %}
Backup Settings are **mandatory** when creating a PostgreSQL Cluster. You must select both a Backup Policy and a Backup Location.
{% endhint %}

* **Backup Policy**: Select the policy that defines the backup schedule and retention period from Backup Center.
* **Backup Location**: Select the backup storage location from Backup Center. The dropdown only shows locations with **status = Available** and **Product = vDB**, sorted in **newest first** order.

{% hint style="warning" %}
**If no Backup Location is available:**

If your account has no Backup Location in Available status, the Backup Location dropdown will appear with a red border and an error message. You need to click the link in the message to open Backup Center and create a new location before continuing to create the cluster.
{% endhint %}

If you don't have a Backup Policy yet, you can click the link to open Backup Center and create a new one.

{% hint style="info" %}
**Note:** The Backup Location **cannot be changed** after the cluster has been created. Each cluster is permanently bound to a single Backup Location, so choose the appropriate location from the start.
{% endhint %}

#### Completion

In the **Summary** section on the right, review all configuration information. When everything is correct, click **Create Database** to complete. During initialization, the cluster will have **Building** status. When initialization is successful, the cluster will transition to **Active** status.

***

## Manage PostgreSQL Cluster

### View Database List

On the Database List page, you can quickly filter databases by deployment type:

| Tab               | Description                      |
| ----------------- | -------------------------------- |
| **All Databases** | Shows all databases              |
| **Single Node**   | Shows only Single Node databases |
| **Clusters**      | Shows only Cluster databases     |

### View Cluster Details

When clicking on a cluster in the list, the detail page shows the following information:

**General Information:**

| Information         | Description                                    | Example                                     |
| ------------------- | ---------------------------------------------- | ------------------------------------------- |
| ID                  | Cluster identifier                             | pg-1dfa6aaf-20c9-44a1-...                   |
| Zone                | Availability Zone                              | HCM03-1A                                    |
| Role                | Instance role                                  | Primary Writer / Replica Reader             |
| Replica Source      | Replica source (if any)                        | N/A                                         |
| Instance Type       | Instance configuration                         | db-postgre.s-general-2x4-n10 (2 Core, 4 GB) |
| Engine              | Engine and deployment type                     | PostgreSQL 18 (Cluster, 3 Node)             |
| Storage             | Storage capacity and type                      | 20 GB (GEN2-NVME-IOPS5000)                  |
| Free GB             | Free backup capacity included with the package | 20 GB                                       |
| Configuration Group | Applied configuration group                    | default-group                               |
| Network             | VPC network                                    | vpc-10-10-0-0                               |

**Detail tabs:**

| Tab                         | Content                                                                                            |
| --------------------------- | -------------------------------------------------------------------------------------------------- |
| **Configuration**           | Flavor information (vCPU, RAM) and storage (type, size, disk usage)                                |
| **Connectivity & Security** | Connection endpoints and security settings                                                         |
| **Backup**                  | Backup history, create manual backup, view backup information                                      |
| **History**                 | Activity logs                                                                                      |
| **Monitor**                 | Metric charts and cluster logs, see the **Monitor a PostgreSQL Cluster (Monitoring)** and **View cluster logs** sections below |

***

### Back Up Now

The **Back up now** button is displayed directly on the action bar of the cluster detail page (alongside Reboot, Edit Number of Nodes, Resize IOPS, Resize Storage Size), not inside the More Actions (⋮) menu.

1. On the cluster detail page, click **Back up now** on the action bar.
2. The system displays a confirmation dialog.
3. Click **Confirm** to start creating the backup.

After confirmation, the system triggers the creation of a Full Snapshot and displays a toast notification. The new backup appears in the **Backup** tab with **In Progress** status, transitioning to **Completed** when done.

{% hint style="warning" %}
**Note:**

* The **Back up now** button will be **disabled** when a backup job (Auto or Manual) is currently running. Hovering over the button will show a tooltip.
* If the account runs out of quota or is locked, the system returns an error and does not automatically retry.
{% endhint %}

### Edit Number of Nodes

You can change the number of nodes in the cluster (from 2 to 10):

1. On the cluster detail page, click **Edit Number of Nodes** on the action bar.
2. Enter the desired number of nodes.
3. Confirm the change.

The system will automatically add or remove Reader nodes. The Writer node is not affected.

### Resize IOPS

1. On the cluster detail page, click **Resize IOPS** on the action bar.
2. Select the new IOPS value.
3. Confirm the change.

### Resize Storage Size

1. On the cluster detail page, click **Resize Storage Size** on the action bar.
2. Enter the new storage capacity (only increasing is supported, decreasing is not).
3. Confirm the change.

### Resize Instance Type

You can increase or decrease the instance type (CPU/RAM) of a cluster directly on the portal, without creating a new cluster, moving data, or changing the connection string in your application.

* Resizing applies to the **whole cluster**: all nodes switch to the same instance type. You cannot resize individual nodes.
* Both directions are supported: scale up to a larger package or scale down to a smaller one.
* A cluster can be resized only while it is in **ACTIVE** status.

**To change the Instance Type:**

1. Open the **Resize instance type** dialog in one of two ways:
   * On the Database list page, click the **Action (⋮)** icon of the cluster, then select **Resize Instance Type**.
   * On the cluster detail page, click **Resize Instance Type** on the action bar.
2. In the dialog, select the **Instance family** and **CPU Platform**, then select a new package in the table. The package in use is greyed out and cannot be selected.
3. Review the cost:
   * **CURRENT INSTANCE TYPE:** package and price of the instance type in use.
   * **NEW INSTANCE TYPE:** package and price of the selected package.
   * **Total:** the price of the new package plus the current storage fee of the cluster.

   Prices shown are the monthly price of one node multiplied by the number of nodes in the cluster.
4. Click **RESIZE** to apply, or **CANCEL** to close the dialog without changes.

When increasing the instance type, the system checks your quota for the additional CPU/RAM multiplied by the number of nodes. If the quota is insufficient, the request is rejected with a message and the cluster keeps its current configuration. When decreasing the instance type, quota is not checked.

**During and after resizing:**

* The cluster switches to **BUILDING** status. During this time, all actions in the Action menu (including Resize Instance Type and Delete) are greyed out and unavailable.
* The system switches the Writer to a new node exactly once, so write operations to the database may fail for a short moment. The connection string stays the same.
* When the resize completes, the cluster returns to **ACTIVE** and the Instance type field shows the new package. All data, together with any `max_connections` and `shared_buffers` values you have set, is preserved.
* The new package's price applies from the moment the resize succeeds. The Free Backup size also changes with the new package. Temporary nodes created during the resize are not charged and do not count toward your quota.
* The **History** tab records the operation with Action **Resize** and Description "Change instance type from" followed by the old and new package names. The status changes from **IN PROGRESS** to **FINISHED**.

If the resize fails, the system automatically reverts the cluster to the previous instance type and **ACTIVE** status; data is not affected and the price does not change. The Resize row in the History tab changes to **FAILED**, with the error shown in the **Message** column.

### Edit Configuration Group

1. On the cluster detail page, click **More Actions (⋮)** > **Edit Configuration Group**.
2. Select the new Configuration Group.
3. Confirm the change.

### Reboot Cluster

1. On the cluster detail page, click **Reboot** on the action bar.
2. Confirm the restart.

### Monitor a PostgreSQL Cluster (Monitoring)

When you create a PostgreSQL Cluster, the system automatically collects the cluster's metrics through vMonitor Platform and displays them in the **Monitor** tab of the cluster detail page. Some metrics are enabled by default, with no extra configuration needed.

To view metrics:

1. Go to the PostgreSQL Cluster detail page.
2. Select the **Monitor** tab.
3. Select **Cluster metric** to view metrics for the whole cluster, or **Node metric** to view metrics for each node.
4. Select the time range in the top-right corner, from 15 minutes to 1 day.

<figure><img src="../../../../.gitbook/assets/vdb-postgresql-cluster-monitor-cluster-metric.png" alt="Monitor tab of a PostgreSQL Cluster, Cluster metric view"><figcaption><p>Monitor tab of a PostgreSQL Cluster, Cluster metric view</p></figcaption></figure>

Main charts available in the Monitor tab:

| View           | Group            | Charts                                                 |
| -------------- | ---------------- | ------------------------------------------------------ |
| Cluster metric | Connections      | Max Connections, Connection Usage Per Node             |
| Cluster metric | Memory and cache | Shared Buffers, Cache Hit Rate                         |
| Cluster metric | Replication      | Replication Lag                                        |
| Node metric    | Node status      | Online Nodes                                           |
| Node metric    | Resources        | CPU Usage, Mem Usage (Percent), Volume Usage (Percent) |

To view more metrics beyond the default set, build your own dashboards, or create alarms, select **Monitored by vMonitor Platform** to go to vMonitor Platform and enable Detailed Monitoring. See also:

* [Monitoring vDB with vMonitor Platform](../../working-with-rds/giam-sat-hoat-dong-vdb-bang-vmonitor-platform.md)
* [List vDB's metrics](../../../../vmonitor-platform/cach-tinh-nang-cua-vmonitor-platform/metrics/danh-sach-metrics-ho-tro/danh-sach-metrics-cua-vdb.md#postgresql-cluster)

### View cluster logs

Logs of a PostgreSQL Cluster are stored in a **log project** on vMonitor Platform. Logs are not enabled by default; you need to assign the cluster to a log project before you can view them.

To enable logs:

1. Go to [vMonitor Platform](https://vmonitor.console.greennode.ai/infrastructure/vdb-log) and select **Infrastructure list** > **vDB - Log**.
2. Find the cluster in the list and turn on the toggle in the **Detailed monitoring** column.
3. In the **Enable vDB monitoring** dialog, select the log project that stores the cluster's logs. If you don't have one, select **Create a log project**.
4. Select **Enable**. The cluster's **Monitoring status** changes to **ACTIVE**.

To quickly view logs on vDB:

1. Go to the PostgreSQL Cluster detail page and select the **Monitor** tab.
2. Select **Log** > **Access log**.
3. Select the time range in the upper-right corner. To find specific logs, enter a keyword in the **Filter by text** field.

The list loads 500 log lines at a time. Scroll to the end of the list to load more.

To view and search all logs on vMonitor Platform:

1. On vMonitor Platform, select **Log** > **Log search**.
2. In the **Project** field, select the log project assigned to the cluster, then select the time range.
3. To filter by log type, add a condition on the `log_type.keyword` field:

| Value | Content |
| --- | --- |
| `error` | Errors at the ERROR, FATAL, or PANIC level, such as constraint violations and deadlocks |
| `security` | Failed logins or denied access |

See also:

* [Working with Log Project](../../../../vmonitor-platform/cach-tinh-nang-cua-vmonitor-platform/logs/lam-viec-voi-log-project/README.md)
* [Search logs](../../../../vmonitor-platform/cach-tinh-nang-cua-vmonitor-platform/logs/lam-viec-voi-log-search/search-logs.md)

***

## Manage Backup

### View Backup Information

On the cluster detail page, select the **Backup** tab to view:

* **Backup Information**: Overview including Description, Created Date, Latest Record, Backup Size, Backup Policy, Backup Location.
* **Backup List**: List of backups with Backup DB Point ID, Min.Restore Size (GB), Backup Type, Schedule Type, Backup Location, Backup Point, Status, Action (Restore / Delete).

At the top of the Backup tab there is a **"View full backup details →"** link that goes directly to the detailed backup page for the current cluster in Backup Center (opens in a new tab).

### Create Manual Backup

There are 2 ways to create a Manual Backup:

* **Option 1 (recommended):** Click the **Back up now** button directly on the action bar of the cluster detail page (see guide at [Back Up Now](create-and-manage-postgresql-cluster.md#back-up-now)).
* **Option 2:** In the **Backup** tab, click **Create Manual Backup**, then confirm.

The system will create a **Full Snapshot** of the database. The new backup appears in the list with **In Progress** status, transitioning to **Completed** when done.

{% hint style="warning" %}
**Note:**

* Manual Backup only supports creating a **Full Snapshot**.
* Only **1 job** backup/restore is allowed to run at a time. If Auto Backup is running, Manual Backup will be rejected.
* If the account runs out of quota or is locked, the system will return an error and will not automatically retry.
{% endhint %}

### Restore from Backup

Restoring from a backup will **create a new cluster** (it does not restore over the existing cluster):

1. In the **Backup** tab, click **Restore** on the backup you want to restore.
2. Or when creating a new cluster, select the restore point in the **Backup Image** section in Step 1.
3. Configure the parameters for the new cluster (Storage Size must be >= Backup Size).
4. Complete the cluster creation.

### vDB Backup Page

Go to **Menu: Relational > Backup** to view an overview of backups:

* When no backups exist: Displays a message and a **Create a Backup** button to go to Backup Center.
* When backups exist: Displays a list of backups and a **Go to Backup Center** button for full management (Download, Restore, Delete, Policy).

{% hint style="info" %}
The vDB Backup page only allows **viewing** the backup list. To perform full management operations (Download, Restore, Delete), please go to **Backup Center**.
{% endhint %}

***

## Delete PostgreSQL Cluster

1. On the cluster detail page, click **More Actions (⋮)** > **Delete**.
2. The system displays a confirmation dialog with the following components:
   * **"Create final backup?" checkbox** (optional): Check this if you want to create a final backup before deletion.
   * **Confirmation field:** Enter **`delete`** to activate the Delete button.
3. Click **Delete** (red) to complete.

{% hint style="info" %}
**If the cluster no longer has a Backup Database in Backup Center:**

* The "Create final backup?" checkbox will be **disabled** and cannot be selected.
* The system displays a notification.
* You still need to enter **`delete`** to confirm.
{% endhint %}

{% hint style="warning" %}
**Note when deleting a Cluster:**

* **Auto Backup** will be automatically deleted along with the cluster.
* **Manual Backup** will be retained. You need to manually delete it in Backup Center if no longer needed.
* The deletion action **cannot be undone**. Make sure you have backed up any necessary data before deleting.
{% endhint %}
