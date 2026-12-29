# Upgrade Kubernetes Version

VKS hỗ trợ hai cách để cluster của bạn lên phiên bản Kubernetes mới hơn:

| Cách | Khi nào chạy | Ai quyết định | Bật/tắt được không |
|---|---|---|---|
| **Nâng cấp thủ công** | Ngay khi bạn thực hiện | Bạn | — |
| **Nâng cấp tự động theo lịch** (Regular Upgrade) | Theo ngày/giờ trong tuần bạn chọn | Hệ thống, trong khung giờ bạn chọn | Có — mặc định theo lựa chọn khi tạo cluster |

Trang này trình bày các quy tắc và lưu ý chung cho mọi cách nâng cấp. Hướng dẫn chi tiết:

* [Manually Upgrade](manually-upgrade.md) — nâng cấp thủ công Control Plane và Node Group.
* [Automatically Upgrade](automatically-upgrade.md) — nâng cấp tự động theo lịch.

***

## Phiên bản Kubernetes trên VKS

Mỗi phiên bản Kubernetes trên VKS có dạng:

```text
v1.33.13-vks.1796983200
 │ │  │       └─ mã bản build của VKS
 │ │  └─ patch
 │ └─ minor
 └─ major
```

* **Minor version** (ví dụ 1.32 → 1.33): có tính năng mới, có thể **gỡ bỏ các API cũ**. Cần kiểm tra workload trước khi nâng cấp — xem [Trước khi nâng cấp](#truoc-khi-nang-cap).
* **Patch version** (cùng minor, khác số cuối, ví dụ 1.33.x → 1.33.y): sửa lỗi và vá bảo mật, không thay đổi API.
* **Bản build VKS** (cùng `v1.33.13`, khác phần `-vks.…`): VKS phát hành lại cùng một phiên bản Kubernetes khi có bản vá riêng của VKS. Bản build có số lớn hơn là bản mới hơn.

Xem danh sách phiên bản đang hỗ trợ:

* Trên **VKS Portal**: màn hình chọn phiên bản khi tạo cluster hoặc khi nâng cấp.
* Bằng **GreenNode CLI**: `grn vks list-cluster-versions`.

{% hint style="warning" %}
Bản vá bảo mật chỉ được phát hành cho các phiên bản VKS công bố trong release note. Một phiên bản còn trong thời gian hỗ trợ **không có nghĩa là đã được vá mọi lỗ hổng** — hãy theo dõi release note và chủ động nâng cấp khi VKS khuyến nghị.
{% endhint %}

***

## Quy tắc nâng cấp

Các quy tắc sau áp dụng cho cả nâng cấp thủ công và tự động:

1. **Mỗi lần chỉ lên tối đa 1 minor version.** Ví dụ cluster 1.30 muốn lên 1.33 phải đi lần lượt 1.30 → 1.31 → 1.32 → 1.33.
2. **Nâng Control Plane trước, Node Group sau.** Node Group không thể có phiên bản mới hơn Control Plane.
3. **Node Group chỉ được chậm hơn Control Plane tối đa 1 minor version.** Vì vậy, trước khi nâng Control Plane lên minor tiếp theo, mọi Node Group phải đang ở cùng minor với Control Plane.

   Ví dụ: Control Plane 1.32, Node Group 1.31 → phải nâng Node Group lên 1.32 trước khi nâng Control Plane lên 1.33.
4. **Không hạ cấp.** Sau khi nâng cấp thành công, không thể quay về phiên bản cũ. Hãy thử trên cluster test trước khi nâng cấp cluster production.
5. Trong cùng một phiên bản Kubernetes (cùng `x.y.z`), chỉ có thể chuyển sang **bản build VKS mới hơn**.
6. **Cluster 1.34 trở xuống chưa nâng cấp được lên 1.35.12, 1.36.8, 1.37.4.** GreenNode sẽ thông báo khi có kế hoạch nâng cấp. Cluster 1.35.12 nâng được lên 1.36.8 rồi 1.37.4.

***

## Trước khi nâng cấp

* [ ] **Kiểm tra API sẽ bị gỡ** ở minor version đích. VKS liệt kê các tài nguyên trong cluster đang dùng API sắp bị gỡ, kèm API thay thế, tại chi tiết cluster → tab **Upgrade** → mục **Upgrade insight**. Hãy chuyển các tài nguyên này sang API mới trước khi nâng cấp.
* [ ] **Kiểm tra tương thích** của các thành phần bạn tự cài (ingress controller, operator, service mesh, Helm chart…) với phiên bản đích.
* [ ] **Kiểm tra PodDisruptionBudget**: PDB không cho phép gián đoạn pod nào (ví dụ `maxUnavailable: 0`, hoặc `minAvailable` bằng số replicas) sẽ chặn drain. VKS chỉ chờ drain tối đa 10 phút, sau đó vẫn xóa node — các pod chưa evict được sẽ bị dừng đột ngột.
* [ ] **Kiểm tra quota và số dư**: nâng cấp Node Group tạo thêm node tạm thời — xem [Chi phí và quota](#chi-phi-va-quota).
* [ ] **Sao lưu** dữ liệu quan trọng.

***

## Điều gì xảy ra khi nâng cấp

### Control Plane

Control Plane (kube-apiserver, kube-controller-manager, kube-scheduler…) do VKS quản lý và được thay bằng phiên bản mới. Trong lúc thay, **Kubernetes API có thể gián đoạn ngắn**: `kubectl`, CI/CD hoặc controller gọi API có thể gặp lỗi tạm thời. **Workload đang chạy trên node không bị ảnh hưởng.**

Bạn không cần thao tác gì trên node hay workload khi nâng cấp Control Plane.

### Node Group

Node Group được nâng cấp theo cơ chế **surge** — tạo node mới trước, rồi mới xóa node cũ:

1. Tạo node mới với phiên bản đích và join vào cluster.
2. Drain một node cũ: cordon node, evict các pod sang node khác (tuân theo PodDisruptionBudget). VKS chờ drain **tối đa 10 phút**.
3. Chờ các volume gỡ khỏi node cũ (**tối đa 10 phút**), rồi xóa node cũ. Nếu hết thời gian chờ ở bước 2 hoặc 3, node cũ vẫn bị xóa.
4. Lặp lại cho đến khi mọi node trong Node Group đã ở phiên bản mới.

Tốc độ và mức tài nguyên dự phòng được điều khiển bởi cấu hình nâng cấp của từng Node Group:

| Tham số | Ý nghĩa | Mặc định | Giới hạn |
|---|---|---|---|
| `maxSurge` | Số node mới tối đa được tạo thêm cùng lúc | 1 | 1 – 100 |
| `maxUnavailable` | Số node tối đa được phép không sẵn sàng cùng lúc | 0 | 0 – 100 |

Với mặc định (`maxSurge=1`, `maxUnavailable=0`), mỗi lần VKS thay một node và số node sẵn sàng không giảm. Tăng `maxSurge` giúp nâng cấp nhanh hơn nhưng cần nhiều quota và chi phí tạm thời hơn.

#### Khi node mới không sẵn sàng

* **Auto Healing bật** (mặc định): node mới không join vào cluster sau 30 phút, hoặc ở trạng thái NotReady/Unknown quá thời gian cấu hình trong Auto Healing (mặc định 10 phút), sẽ được tự động thay bằng node khác và quá trình nâng cấp tiếp tục. Xem [Auto Healing](https://docs.greennode.ai/vn/vks/clusters/cau-hinh-auto-healing).
* **Auto Healing tắt**: node mới giữ nguyên trạng thái lỗi, quá trình nâng cấp dừng lại và Node Group ở trạng thái **Updating**. Với `maxUnavailable=0`, các node cũ chưa bị xóa nên workload không bị ảnh hưởng. Hãy liên hệ bộ phận hỗ trợ kèm ID cluster.

***

## Giảm downtime khi nâng cấp

| Nguyên nhân | Hậu quả | Cách xử lý |
|---|---|---|
| Pod chỉ có 1 replica, hoặc pod tạo trực tiếp không qua Deployment/StatefulSet | Dịch vụ ngừng khi node chứa pod bị drain; pod tạo trực tiếp sẽ không được tạo lại | Dùng Deployment/StatefulSet, ứng dụng quan trọng chạy ≥ 2 replicas, phân bố trên nhiều node (`topologySpreadConstraints` hoặc pod anti-affinity) |
| PodDisruptionBudget quá chặt (`maxUnavailable: 0` hoặc `minAvailable` = số replicas) | Drain không evict được pod; sau 10 phút node vẫn bị xóa và pod bị dừng đột ngột — PDB không bảo vệ được ứng dụng | Cho phép gián đoạn ít nhất 1 pod, ví dụ `maxUnavailable: 1`, để pod được evict có kiểm soát |
| Pod dùng Persistent Volume chế độ `ReadWriteOnce` (Block Storage) | Volume phải gỡ khỏi node cũ và gắn sang node mới — pod gián đoạn trong lúc chuyển | Chạy ứng dụng có nhiều replica tự đồng bộ dữ liệu (StatefulSet), hoặc chấp nhận và lên lịch nâng cấp vào giờ thấp điểm. Chỉ dùng storage chia sẻ (`ReadWriteMany`, ví dụ File Storage) khi ứng dụng thật sự cần nhiều node cùng ghi |
| Thiếu readiness probe / liveness probe | Traffic được chuyển tới pod chưa sẵn sàng, hoặc pod lỗi không được khởi động lại | Cấu hình readiness probe để chỉ nhận traffic khi sẵn sàng, liveness probe để tự phục hồi |
| Affinity / anti-affinity quá chặt | Pod không tìm được node để chạy lại, ở trạng thái Pending | Nới lỏng quy tắc, hoặc tăng `maxSurge` để có thêm node trong lúc nâng cấp |

### Chi phí và quota

* **Chi phí:** node mới được tạo trước khi node cũ bị xóa, nên chi phí cluster **tạm thời tăng** trong lúc nâng cấp. Nếu số dư không đủ, node mới không tạo được và nâng cấp bị gián đoạn.
* **Quota:** số node tạo thêm (tối đa `maxSurge` cho mỗi Node Group) cần nằm trong quota của bạn. Nếu thiếu, hãy yêu cầu tăng quota trước khi nâng cấp.

***

## Xử lý lỗi thường gặp

| Thông báo lỗi | Nguyên nhân | Cách xử lý |
|---|---|---|
| `Version is not compatible.` | Phiên bản đích của Control Plane cũ hơn phiên bản hiện tại hoặc vượt quá 1 minor | Chọn phiên bản trong minor hiện tại hoặc minor kế tiếp |
| `Version is not compatible with node group.` | Có Node Group sẽ chậm hơn Control Plane quá 1 minor sau khi nâng cấp | Nâng các Node Group lên cùng minor với Control Plane trước |
| `A node group is updating. The node group minor version must be the same as the cluster.` | Có Node Group đang cập nhật ở minor khác | Đợi Node Group cập nhật xong rồi thử lại |
| `Target version must be strictly newer than current version.` | Phiên bản đích của Node Group không mới hơn phiên bản hiện tại | Chọn phiên bản mới hơn |
| `Target version must not be more than 1 minor version ahead of current version.` | Node Group nhảy quá 1 minor | Nâng từng minor một |
| `Target version is not compatible with cluster version.` | Phiên bản đích của Node Group mới hơn Control Plane, hoặc chậm hơn Control Plane quá 1 minor | Nâng Control Plane trước, hoặc chọn phiên bản cùng minor với Control Plane |

Nếu gặp lỗi khác hoặc nâng cấp bị treo lâu, liên hệ bộ phận hỗ trợ kèm ID cluster.

***

Xem tiếp: [Manually Upgrade](manually-upgrade.md) · [Automatically Upgrade](automatically-upgrade.md)
