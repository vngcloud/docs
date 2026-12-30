# Release Notes

Tổng hợp các bản cập nhật và tính năng mới của tất cả các engine trong dịch vụ vDB.

***

## Tháng 12, 2026 - vDB PostgreSQL Cluster (RDS) — PostgreSQL 18, giám sát metric và log

GreenNode bổ sung **PostgreSQL 18** cho PostgreSQL Cluster (RDS), đồng thời cho phép xem metric và log của cluster qua vMonitor Platform. Các tính năng khả dụng tại cả hai region **HCM** và **HAN**.

* **PostgreSQL 18:** chọn PostgreSQL 18 tại trường **Engine Version** khi khởi tạo cluster. Các cluster đang chạy version cũ vẫn hoạt động như trước.
* **Metric:** tab **Monitor** trong trang chi tiết cluster có sẵn biểu đồ về kết nối, bộ nhớ, cache, replication và tài nguyên của từng node. Bạn có thể tự vẽ dashboard và tạo cảnh báo trên vMonitor Platform.
* **Log:** gắn cluster với một log project trên vMonitor Platform để xem log của cluster, gồm log lỗi và log đăng nhập thất bại. Bạn có thể xem nhanh log ở tab **Monitor**, hoặc xem đầy đủ và tìm kiếm trên vMonitor Platform.
* **pg_cron tại HAN:** extension pg_cron khả dụng tại cả region HCM và HAN.
* Tìm hiểu thêm tại [Khởi tạo và Quản lý PostgreSQL Cluster](../relational-database-service-rds/postgresql/postgresql-cluster/khoi-tao-va-quan-ly-postgresql-cluster.md) và [PostgreSQL Cluster Extensions](../relational-database-service-rds/postgresql/postgresql-cluster/cac-extension-duoc-ho-tro-cho-cluster.md).

---

## Tháng 12, 2026 - vDB Redis Cluster (MDS) — giám sát metric và log

GreenNode cho phép xem metric và log của Redis Cluster (MDS) qua vMonitor Platform.

* **Metric tại HCM:** tab **Monitor** trong trang chi tiết cluster có sẵn biểu đồ về kết nối, lệnh, CPU, bộ nhớ, replication và trạng thái node. Bạn có thể tự vẽ dashboard và tạo cảnh báo trên vMonitor Platform. Metric hiện chỉ khả dụng tại region HCM.
* **Log tại HCM và HAN:** gắn cluster với một log project trên vMonitor Platform để xem log của cluster. Bạn có thể xem nhanh log ở tab **Monitor**, hoặc xem đầy đủ và tìm kiếm trên vMonitor Platform.
* Tìm hiểu thêm tại [Quản lý Redis Cluster](../memorystore-database-service-mds/redis-cluster/quan-ly-redis-cluster.md).

---

## Tháng 11, 2026 - vDB PostgreSQL Cluster (RDS) — Resize Instance Type và Multi-AZ tại HAN

GreenNode bổ sung tính năng **Resize Instance Type** cho PostgreSQL Cluster (RDS) và mở chế độ **Multi-AZ** tại region HAN.

* **Resize Instance Type:** đổi instance type (CPU/RAM) cho cả cluster theo cả hai chiều tăng và giảm, không phải tạo cluster mới, không phải chuyển dữ liệu và giữ nguyên connection string. Tính năng khả dụng tại cả HCM và HAN.
* Trong lúc resize, Writer chuyển sang node mới đúng một lần nên thao tác ghi có thể lỗi trong một khoảng ngắn. Nếu resize gặp lỗi, hệ thống tự đưa cluster về cấu hình cũ, dữ liệu không bị ảnh hưởng.
* **Multi-AZ tại HAN:** chế độ Multi-AZ khả dụng tại region HAN với hai availability zone HAN01-1A và HAN01-1B.
* Tìm hiểu thêm tại [Khởi tạo và Quản lý PostgreSQL Cluster](../relational-database-service-rds/postgresql/postgresql-cluster/khoi-tao-va-quan-ly-postgresql-cluster.md) và [Khởi tạo PostgreSQL Cluster Multi-AZ](../relational-database-service-rds/postgresql/postgresql-cluster/khoi-tao-postgresql-cluster-multi-az.md).

---

## Tháng 11, 2026 - vDB Redis Cluster (MDS) — Resize Instance Type tại HCM và kiểm tra instance type khi restore

GreenNode mở **Resize Instance Type** của Redis Cluster (MDS) tại region **HCM** và bổ sung bước kiểm tra instance type khi restore từ backup.

* **Resize Instance Type tại HCM:** tính năng trước đây chỉ có ở HAN nay khả dụng ở cả HCM và HAN.
* **Kiểm tra instance type khi restore:** khi tạo cluster từ backup, hệ thống kiểm tra instance type mới có đủ bộ nhớ chứa dữ liệu của backup hay không, dựa trên dung lượng bộ nhớ Redis đang dùng (`used_memory`) lúc tạo backup. Không đủ thì hệ thống báo lỗi ngay và không tạo cluster.
* Tìm hiểu thêm tại [Khởi tạo Redis Cluster](../memorystore-database-service-mds/redis-cluster/khoi-tao-redis-cluster.md) và [Quản lý Redis Cluster](../memorystore-database-service-mds/redis-cluster/quan-ly-redis-cluster.md).

---

## Tháng 11, 2026 - vDB OpenSearch Cluster (ODS) — version 2.8 và 2.12

GreenNode hỗ trợ thêm **OpenSearch 2.8** và **2.12** cho OpenSearch Cluster (ODS).

* **Version mới:** OpenSearch Cluster hỗ trợ 4 version 2.8, 2.12, 2.15 và 2.17. Mỗi version có một Configuration Group mặc định riêng.
* Tìm hiểu thêm tại [Khởi tạo OpenSearch Cluster](../opensearch-cluster-database-ods/cac-tinh-nang-cua-opensearch-cluster/khoi-tao-opensearch-cluster.md) và [Làm việc với Configuration Group](../opensearch-cluster-database-ods/cac-tinh-nang-cua-opensearch-cluster/lam-viec-voi-configuration-group.md).

---

## Tháng 10, 2026 - vDB Redis Cluster (MDS) — region HAN và Resize Instance Type

GreenNode mở rộng Redis Cluster (MDS) sang region **HAN**, đồng thời bổ sung tính năng **Resize Instance Type** để tăng hoặc giảm CPU/RAM của cluster ngay trên portal.

* **Region mới HAN:** triển khai Redis Cluster tại Hà Nội với các availability zone **HAN01-1A** và **HAN01-1B**, song song với region HCM hiện có.
* **Resize Instance Type:** đổi instance type cho cả cluster theo cả hai chiều tăng và giảm, không phải tạo cluster mới, không phải chuyển dữ liệu và giữ nguyên endpoint.
* Hệ thống tự đưa cluster về cấu hình cũ nếu resize gặp lỗi, dữ liệu không bị ảnh hưởng.
* Resize Instance Type hiện chỉ khả dụng tại region HAN.
* Tìm hiểu thêm tại [Quản lý Redis Cluster](../memorystore-database-service-mds/redis-cluster/quan-ly-redis-cluster.md).

---

## Tháng 10, 2026 - vDB PostgreSQL Cluster (RDS) — extension pg_cron

GreenNode bổ sung extension **pg_cron** cho PostgreSQL Cluster (RDS), cho phép lên lịch chạy câu lệnh SQL định kỳ theo cú pháp cron ngay trong database.

* **pg_cron 1.6** có trong danh sách extension được hỗ trợ của PostgreSQL Cluster.
* pg_cron chạy job trên database được chỉ định ở tham số `cron.database_name`, mặc định là database đầu tiên bạn tạo khi khởi tạo Cluster. Extension chỉ tạo và dùng được trong database này.
* Tìm hiểu thêm tại [PostgreSQL Cluster Extensions](../relational-database-service-rds/postgresql/postgresql-cluster/cac-extension-duoc-ho-tro-cho-cluster.md) và [PostgreSQL Parameters cho Cluster](../relational-database-service-rds/postgresql/postgresql-cluster/cau-hinh-tham-so-cho-cluster.md).

---

## Tháng 9, 2026 - vDB PostgreSQL Cluster (RDS) — chế độ Multi-AZ

GreenNode bổ sung chế độ **Multi-AZ** cho PostgreSQL Cluster (RDS) tại region HCM, cho phép trải các Node của cluster trên từ hai availability zone trở lên để cluster vẫn phục vụ được khi một zone gặp sự cố.

* **Chọn chế độ ngay từ đầu:** trường **Availability & Durability** ở bước Basic configuration, chọn Single-AZ hoặc Multi-AZ kèm mô tả từng chế độ.
* **Tối thiểu 2 availability zone:** chọn zone và Subnet trong cùng một bảng ở bước Network & Security, mỗi zone một Subnet.
* Giữ nguyên kiến trúc 1 Primary (Writer) + N Replicas (Reader), 2–10 node, automatic failover sang zone còn lại.
* Yêu cầu VPC đã bật **DNS**; hiện chỉ khả dụng tại region HCM.
* Tìm hiểu thêm tại [Khởi tạo PostgreSQL Cluster Multi-AZ](../relational-database-service-rds/postgresql/postgresql-cluster/khoi-tao-postgresql-cluster-multi-az.md).

---

## Tháng 8, 2026 - vDB PostgreSQL Cluster (RDS) — region HAN

GreenNode mở rộng PostgreSQL Cluster (RDS) sang region **HAN-01**, cho phép triển khai cluster PostgreSQL High Availability tại Hà Nội với các availability zone **HAN01-1A** và **HAN01-1B**, song song với region HCM hiện có.

* **Region mới HAN-01:** triển khai PostgreSQL Cluster tại Hà Nội bên cạnh HCM.
* **Hai availability zone:** HAN01-1A và HAN01-1B, hỗ trợ High Availability multi-AZ và automatic failover.
* Cùng kiến trúc 1 Writer + N Readers, 2–10 node, tích hợp vBackup và các extension được hỗ trợ (pgvector, timescaledb, postgis...).
* Tìm hiểu thêm tại [PostgreSQL Cluster](../relational-database-service-rds/postgresql/postgresql-cluster/).

---

## June 2026 - vDB Redis Cluster (MDS)

GreenNode ra mắt **Redis Cluster (Non-sharding)** cho dịch vụ vDB MemoryStore (MDS), mang kiến trúc High Availability và bảo vệ dữ liệu toàn diện cho workload Redis ở môi trường production.

* **Kiến trúc 1 Master – tối đa 9 Replica:** đồng bộ liên tục, phục vụ read scaling và sẵn sàng failover.
* **Automatic Failover:** tự động promote Replica thành Master mới khi Master lỗi.
* **Scale Replica không downtime:** tăng/giảm từng node một, đảm bảo sync hoàn tất trước mỗi bước.
* **Tích hợp vBackup:** dễ dàng cấu hình Auto/Manual backup, restore từ Backup Center.
* **Hỗ trợ Redis version 7.x.**
* Tìm hiểu thêm tại [Redis Cluster](../memorystore-database-service-mds/redis-cluster/README.md).

***

## March 2026 - vDB PostgreSQL Cluster (RDS) <a href="#april_03_2026_postgresql_cluster" id="april_03_2026_postgresql_cluster"></a>

GreenNode ra mắt dịch vụ mới PostgreSQL Cluster cho dịch vụ vDB Relational, cho phép triển khai PostgreSQL với kiến trúc Multi-Node High Availability, tự động Failover và khả năng scale linh hoạt cho môi trường production.

* Kiến trúcMulti-node High Availability: tự động failover khi Writer gặp sự cố.
* Hai Endpoint RW & RO riêng biệt: dễ dàng scale out các heavy-read workload.
* Tích hợp sẵn với vBackup: dễ dàng thiết lập các Backup Policy, Vault Lock tại Backup Center, hỗ trợ nhiều vùng lưu trữ backup (HCM & HAN).
* Hỗ trợ các extension phổ biến: pgvector, timescaledb, postgis, pg\_stat\_statements,... phù hợp với nhiều usecase như VectorDB for AI, high-performance real-time analytics, OLTP, ...
* Hỗ trợ IAM, ví POC.

Ngoài ra, GreenNode dừng hỗ trợ tạo mới các Version sau: MySQL 5.5, MariaDB 10.1, Redis 3.2, PostgreSQL 10. Các vDB đang chạy version này sẽ không bị ảnh hưởng.

***

## April 08, 2025 - vDB OpenSearch Cluster (ODS)

GreenNode vừa ra phiên bản đầu tiên cho dịch vụ vDB OpenSearch, mang đến cho bạn trải nghiệm quản lý logs và tìm kiếm dữ liệu mạnh mẽ và hiệu quả hơn bao giờ hết!

**Điểm nổi bật:**

* **Triển khai dễ dàng:** Dễ dàng khởi tạo và quản lý các OpenSearch Cluster chỉ với vài bước đơn giản trên giao diện vDB.
* **Dễ dàng tiếp nhận log từ nhiều nguồn:** OpenSearch có thể dễ dàng tiếp nhận log từ các nguồn khác trong hoặc ngoài hệ sinh thái GreenNode như: Database (PostgreSQL, MySQL, Redis, Kafka, MongoDB), VKS,...
* **Mở rộng dễ dàng:** Cho phép scale up OpenSearch Cluster một cách linh hoạt để đáp ứng nhu cầu ngày càng tăng về hiệu suất và dung lượng lưu trữ.
* **Phân tích dữ liệu theo thời gian thực:** Khả năng phân tích log, ứng dụng, chỉ số hiệu năng và bảo mật trong thời gian thực, với giao diện trực quan, tương tác cao.
* **Bảo mật:** OpenSearch tăng cường bảo mật bởi các tính năng như Encryption sử dụng VNG Managed Keys, Encryption in transit, Encryption within Cluster. Ngoài ra, bạn có thể chủ động tạo và quản lý Master User Password để truy cập trực tiếp vào OpenSearch Dashboard, phục vụ nhu cầu quan sát và phân tích dữ liệu theo thời gian thực.
* **Dễ dàng mở rộng với đa dạng plugin:** Bạn có thể sử dụng các plugin để hỗ trợ bạn mở rộng sử dụng OpenSearch Cluster cho nhiều usecase khác nhau, ví dụ plugin kNN có thể được sử dụng để ứng dụng trong tìm kiếm vector và machine learning,...
* **Tối ưu chi phí:** Trả phí minh bạch, rõ ràng, giúp bạn kiểm soát ngân sách hiệu quả.

Hãy liên hệ với chúng tôi để được tư vấn và hỗ trợ thêm!

***

## Oct 02, 2024 - vDB Kafka Cluster (KDS)

vDB Kafka Cluster chính thức ra mắt, đánh dấu một bước tiến quan trọng trong việc tối ưu hóa quy trình xử lý dữ liệu. vDB Kafka Cluster giúp bạn phân tích dữ liệu và đưa ra quyết định kinh doanh một cách nhanh chóng và chính xác hơn. Bên cạnh đó, giao diện người dùng trực quan và dễ sử dụng sẽ giúp bạn làm quen với công cụ một cách nhanh chóng.

<table data-full-width="true"><thead><tr><th width="169.5">Tính năng</th><th width="522">Mô tả</th><th width="135">Region</th><th>Tài liệu</th></tr></thead><tbody><tr><td><strong>Quản lý DB Kafka Cluster</strong></td><td><p>Việc quản lý DB Kafka Cluster trở nên dễ dàng hơn bao giờ hết thông qua việc tương tác với portal, website hỗ trợ đầy đủ các tính năng như:</p><ul><li><strong>Tạo cụm:</strong> Dễ dàng khởi tạo cụm Kafka với các tùy chọn cấu hình linh hoạt.</li><li><strong>Điều chỉnh số lượng broker:</strong> Tăng hoặc giảm số lượng broker để đáp ứng nhu cầu xử lý dữ liệu.</li><li><strong>Mở rộng lưu trữ:</strong> Tăng dung lượng lưu trữ cho các broker khi cần thiết.</li><li><strong>Chỉnh sửa cấu hình:</strong> Tùy chỉnh các tham số Kafka để tối ưu hóa hiệu suất và độ tin cậy.</li><li><strong>Version</strong>: Hỗ trợ các version 3.6, 3.6.1, 3.7</li></ul></td><td>HCM03</td><td><a href="../kafka-cluster-kds/bat-dau-voi-kafka-cluster.md">Bắt đầu với DB Kafka Cluster.</a><br><a href="../kafka-cluster-kds/quan-ly-kafka-cluster/">Quản lý DB Kafka Cluster.</a></td></tr><tr><td><strong>Bảo mật và kiểm soát truy cập</strong></td><td><p>Cơ chế bảo mật và kiểm soát truy cập linh hoạt với các tính năng như:</p><ul><li><strong>Phương thức truy cập đa dạng:</strong> Hỗ trợ mTLS, SASL và Public Accessibility.</li><li><strong>Quản lý người dùng:</strong> Tạo, phân quyền và xóa người dùng Kafka.</li><li><strong>Quản lý topic:</strong> Tạo, xóa, sửa đổi cấu hình topic.</li><li><strong>Cập nhật certificate:</strong> Tạo mới chứng chỉ trong trường hợp chứng chỉ cũ hết hạn hoặc không thể truy cập.</li><li><strong>Hỗ trợ các tính năng encrypt dữ liệu</strong>: Encryption at rest (volume), Encryption within the cluster (brokers to brokers), Encryption in transit (clients to brokers)</li></ul></td><td>HCM03</td><td><a href="../kafka-cluster-kds/quan-ly-kafka-cluster/chinh-sua-phuong-thuc-truy-cap.md">Chỉnh sửa phương thức truy cập</a></td></tr></tbody></table>
