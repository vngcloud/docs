# Giám sát OpenSearch Cluster

Khi bạn tạo OpenSearch Cluster, hệ thống tự động thu thập metric của cluster qua vMonitor Platform và hiển thị ở tab **Monitor** trong trang chi tiết. Một số metric được bật sẵn, bạn không cần cấu hình thêm.

Để xem metric:

1. Truy cập trang chi tiết OpenSearch Cluster.
2. Chọn tab **Monitor**.
3. Chọn **Cluster metric** để xem metric của cả cluster, hoặc **Node metric** để xem metric của từng node.
4. Chọn khoảng thời gian cần xem ở góc phải, từ 15 phút đến 1 ngày.

Các biểu đồ chính có sẵn ở tab Monitor:

| Chế độ xem | Nhóm | Biểu đồ |
| --- | --- | --- |
| Cluster metric | Trạng thái cluster và shard | Cluster Status, Active Shards (Percent), Shards By State |
| Cluster metric | JVM | JVM Heap Usage (Percent), Circuit Breaker Trips (Cumulative) |
| Cluster metric | Dữ liệu | Documents per Node And Cluster Total |

Biểu đồ **Cluster Status** hiển thị trạng thái cluster dưới dạng số: `0` là Green, `1` là Yellow, `2` là Red.

Để xem thêm metric ngoài tập bật sẵn, tự vẽ dashboard hoặc tạo cảnh báo (alarm), chọn **Monitored by vMonitor Platform** để chuyển sang vMonitor Platform và bật Detailed Monitoring. Tham khảo:

* [Giám sát hoạt động vDB bằng vMonitor Platform](../../relational-database-service-rds/working-with-rds/giam-sat-hoat-dong-vdb-bang-vmonitor-platform.md)
* [Danh sách metrics của vDB](../../../vmonitor-platform/cach-tinh-nang-cua-vmonitor-platform/metrics/danh-sach-metrics-ho-tro/danh-sach-metrics-cua-vdb.md)
