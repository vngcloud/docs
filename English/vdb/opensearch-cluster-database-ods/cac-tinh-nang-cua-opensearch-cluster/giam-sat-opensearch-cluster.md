# Monitor OpenSearch Cluster

When you create an OpenSearch Cluster, the system automatically collects the cluster's metrics through vMonitor Platform and displays them in the **Monitor** tab of the cluster detail page. Some metrics are enabled by default, with no extra configuration needed.

To view metrics:

1. Go to the OpenSearch Cluster detail page.
2. Select the **Monitor** tab.
3. Select **Cluster metric** to view metrics for the whole cluster, or **Node metric** to view metrics for each node.
4. Select the time range in the top-right corner, from 15 minutes to 1 day.

Main charts available in the Monitor tab:

| View | Group | Charts |
| --- | --- | --- |
| Cluster metric | Cluster and shard status | Cluster Status, Active Shards (Percent), Shards By State |
| Cluster metric | JVM | JVM Heap Usage (Percent), Circuit Breaker Trips (Cumulative) |
| Cluster metric | Data | Documents per Node And Cluster Total |

The **Cluster Status** chart shows the cluster status as a number: `0` is Green, `1` is Yellow, `2` is Red.

To view more metrics beyond the default set, build your own dashboards, or create alarms, select **Monitored by vMonitor Platform** to go to vMonitor Platform and enable Detailed Monitoring. See also:

* [Monitoring vDB with vMonitor Platform](../../relational-database-service-rds/working-with-rds/giam-sat-hoat-dong-vdb-bang-vmonitor-platform.md)
* [List vDB's metrics](../../../vmonitor-platform/cach-tinh-nang-cua-vmonitor-platform/metrics/danh-sach-metrics-ho-tro/danh-sach-metrics-cua-vdb.md)
