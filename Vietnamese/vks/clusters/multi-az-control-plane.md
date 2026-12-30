# Multi-AZ Control Plane

## Tổng quan

**Multi-AZ Control Plane** là tính năng cho phép triển khai Kubernetes Cluster với Control Plane được phân bổ trên nhiều Availability Zones (AZ) khác nhau, đảm bảo **High Availability** (HA) cho cluster của bạn.

### Multi-AZ Control Plane là gì?

Trong mô hình Multi-AZ, các thành phần của Control Plane (API Server, Controller Manager, Scheduler, etcd) được triển khai trên nhiều AZ. Điều này đảm bảo rằng:

* Nếu một AZ gặp sự cố, Control Plane tiếp tục hoạt động từ các AZ còn lại
* Hệ thống tự động failover, bạn không cần can thiệp thủ công. Kết nối tới kube-api có thể gián đoạn ngắn trong lúc chuyển hướng

Multi-AZ là tùy chọn về độ sẵn sàng của Control Plane, dùng được với cả **Public Cluster** và **Private Cluster**. Xem [Multi-AZ với Public Cluster và Private Cluster](#multi-az-voi-public-cluster-va-private-cluster).

Để khởi tạo một Multi-AZ Cluster, vui lòng tham khảo hướng dẫn tại [đây](../getting-started/khoi-tao-mot-multi-az-cluster.md).

### Vì sao nên dùng Multi-AZ?

Control Plane của Single-AZ Cluster cũng có nhiều replica, nhưng tất cả nằm trong cùng một AZ. Cluster chịu được lỗi một máy chủ, nhưng không chịu được lỗi cả AZ.

| Khi AZ chứa Control Plane gặp sự cố | Single-AZ | Multi-AZ |
| --- | --- | --- |
| **kubectl, CI/CD, deploy** | Không dùng được đến khi AZ phục hồi | Tiếp tục hoạt động, có thể gián đoạn ngắn |
| **Tự tạo lại pod, autoscaling, thay node lỗi** | Ngừng hoạt động | Tiếp tục hoạt động |
| **Pod trên node ở AZ khác** | Vẫn chạy, nhưng không được tạo lại nếu gặp lỗi | Vẫn chạy và được Kubernetes quản lý |
| **Pod trên node ở AZ gặp sự cố** | Dừng, không được tạo lại ở AZ khác | Được tạo lại ở AZ khác nếu có node đủ tài nguyên và pod không gắn với volume của AZ lỗi |

{% hint style="warning" %}
Bạn cần chọn Multi-AZ **ngay khi tạo cluster**, vì không thể chuyển đổi về sau. Tính năng hiện được cung cấp **miễn phí**.
{% endhint %}

### Để ứng dụng cũng chịu được lỗi một AZ

Multi-AZ Control Plane chỉ bảo vệ Control Plane. Để ứng dụng tiếp tục phục vụ khi một AZ gặp sự cố, bạn cần:

1. **Tạo nhiều Node Group, đặt ở ít nhất 2 AZ khác nhau.** Mỗi Node Group chỉ nằm trong 1 AZ, nên một Node Group là chưa đủ
2. **Chạy từ 2 replica trở lên** và phân bổ các replica theo AZ bằng `topologySpreadConstraints`
3. **Dự phòng đủ tài nguyên** để node ở các AZ còn lại nhận thêm pod
4. **Đồng bộ dữ liệu ở tầng ứng dụng** nếu dùng Persistent Volume, vì mỗi volume chỉ thuộc một AZ

Ví dụ một Deployment có các replica được phân bổ theo AZ:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
spec:
  replicas: 4
  selector:
    matchLabels:
      app: web
  template:
    metadata:
      labels:
        app: web
    spec:
      topologySpreadConstraints:
        - maxSkew: 1
          topologyKey: topology.bs.csi.vngcloud.vn/zone
          whenUnsatisfiable: ScheduleAnyway
          labelSelector:
            matchLabels:
              app: web
      containers:
        - name: web
          image: nginx:1.27
```

* `topology.bs.csi.vngcloud.vn/zone` là label cho biết AZ của node trên VKS. Để xem AZ của từng node, chạy `kubectl get nodes -L topology.bs.csi.vngcloud.vn/zone`
* `ScheduleAnyway` cho phép pod chạy dồn về các AZ còn lại khi một AZ gặp sự cố. Nếu dùng `DoNotSchedule`, pod có thể bị kẹt ở trạng thái `Pending` trong tình huống này

### So sánh Single-AZ và Multi-AZ Cluster

| Đặc điểm | Single-AZ | Multi-AZ |
| --- | --- | --- |
| **Control Plane Availability** | Nhiều replica trong cùng 1 AZ | Nhiều replica trên nhiều AZ |
| **Khả năng chịu lỗi** | Chịu được lỗi một máy chủ, không chịu được lỗi cả AZ | Chịu được lỗi một AZ |
| **Chi phí Control Plane** | Miễn phí | Miễn phí trong giai đoạn đầu release |
| **Độ trễ (Latency)** | Thấp (cùng AZ) | Cao hơn một chút (cross-AZ cho Control Plane) |
| **DNS của VPC (vDNS)** | Tùy chọn | Bắt buộc |
| **Platform Service Subnet** | Chỉ bắt buộc với Private Cluster | Bắt buộc |
| **Use Case** | Development, Testing | Production, Mission-critical |
| **Yêu cầu Subnet** | 1 subnet | Tối thiểu 2 subnets từ 2 AZ khác nhau |
| **Node Group** | 1 AZ (1 subnet) | 1 AZ cho mỗi Node Group (chọn 1 subnet từ danh sách subnets của cluster) |

### Khi nào nên sử dụng Multi-AZ Cluster?

* **Production workloads**: Các ứng dụng yêu cầu uptime cao, cần giảm tối đa downtime
* **Mission-critical applications**: Hệ thống thanh toán, giao dịch, dữ liệu quan trọng
* **High Availability**: Khi cần đảm bảo cluster vẫn hoạt động ngay cả khi một AZ gặp sự cố

{% hint style="info" %}
**Lưu ý:**

* **Multi-AZ Cluster** được khuyến nghị cho môi trường **production**
* **Single-AZ Cluster** phù hợp cho môi trường **development** và **testing**
* Trên hạ tầng VKS mới tại region HCM, mọi cluster tạo mới đều là Multi-AZ, không có tùy chọn Single-AZ. Xem [Release notes](../announcements/release-notes.md)
* Multi-AZ bảo vệ cluster khi một AZ trong region gặp sự cố, không thay thế cho việc sao lưu dữ liệu
{% endhint %}

***

## Multi-AZ với Public Cluster và Private Cluster

Khi tạo Multi-AZ Cluster, bạn chọn thêm chế độ truy cập Public hoặc Private. Hai chế độ khác nhau như sau:

| | Public Cluster + Multi-AZ | Private Cluster + Multi-AZ |
| --- | --- | --- |
| **Truy cập kube-api** | Từ internet, có thể giới hạn bằng [Whitelist](whitelist.md) | Chỉ từ trong VPC của cluster |
| **Private Service Endpoint** | Không tạo | Hệ thống tự động tạo 4 endpoint (IAM, vCR, vServer, vStorage), có tính phí |
| **Node truy cập internet** | Public Node Group: truy cập trực tiếp. Private Node Group: cần [NAT Gateway](../getting-started/create-a-public-cluster/create-a-public-cluster-with-private-node-group/pfsense-as-a-nat-gateway.md) | Public Node Group: truy cập trực tiếp. Private Node Group: cần [NAT Gateway](../getting-started/create-a-public-cluster/create-a-public-cluster-with-private-node-group/pfsense-as-a-nat-gateway.md) |

Cả hai chế độ đều yêu cầu VPC đã bật DNS và có Platform Service Subnet.

***

## Kiến trúc Multi-AZ Control Plane

Sơ đồ dưới đây minh họa kiến trúc của Multi-AZ Cluster:

<figure><img src="../../.gitbook/assets/VKS_HA&#x26;Multi AZ.png" alt=""><figcaption></figcaption></figure>

**Các thành phần chính:**

* **Control Plane**: Được phân bổ trên nhiều AZ, bao gồm API Server, Controller Manager, Scheduler, etcd
* **etcd cluster**: Được replicate across AZs để đảm bảo data consistency
* **vLB Multi-AZ**: Load Balancer phân phối traffic đến Control Plane trên các AZ

***

## Quản lý Multi-AZ Cluster

### Xem thông tin Cluster trên trang danh sách

Tại trang danh sách Kubernetes Cluster, bạn có thể nhận biết Multi-AZ Cluster thông qua cột **Control Plane Availability**:

<figure><img src="../../.gitbook/assets/vks-multi-az-cluster-list-page.png" alt=""><figcaption></figcaption></figure>

| Giá trị | Ý nghĩa |
| --- | --- |
| **Single-AZ** | Control Plane nằm trong 1 AZ |
| **Multi-AZ** | Control Plane phân bổ trên nhiều AZ |

### Xem chi tiết Cluster

Khi truy cập vào trang chi tiết của Multi-AZ Cluster:

**1. General Information**

Hiển thị thêm trường **Control Plane Availability** với giá trị **Multi-AZ**.

<figure><img src="../../.gitbook/assets/vks-multi-az-cluster-detail-general-info.png" alt=""><figcaption></figcaption></figure>

**2. Subnet**

Trường **Subnet** hiển thị subnet đầu tiên của cluster. Chọn **View all** để xem toàn bộ subnets, gồm Subnet ID, tên, CIDR và AZ của từng subnet. Để sao chép Subnet ID, chọn icon **copy** bên cạnh ID.

<figure><img src="../../.gitbook/assets/vks-multi-az-cluster-detail-network.png" alt=""><figcaption></figcaption></figure>

**3. Node Group Tab**

Thông tin chi tiết Node Group hiển thị **Subnet** kèm theo **AZ** tương ứng, giúp bạn xác định Node Group đang triển khai ở AZ nào.

### Upgrade Control Plane

Quy trình upgrade Control Plane cho Multi-AZ Cluster **không khác biệt** so với Single-AZ Cluster:

1. Truy cập vào trang chi tiết cluster
2. Thực hiện upgrade Control Plane lên version mới theo hướng dẫn tại [đây](../upgrade-kubernetes-version/manually-upgrade.md#nang-cap-control-plane)

{% hint style="info" %}
**Đặc điểm upgrade Multi-AZ Cluster:**

* Hệ thống thực hiện **rolling upgrade** trên tất cả các AZ
* Cluster vẫn **available** trong quá trình upgrade
* Các workload đang chạy **không bị gián đoạn**
{% endhint %}

### Xóa Cluster

Quy trình xóa Multi-AZ Cluster **tương tự** như Single-AZ Cluster:

1. Truy cập vào [https://vks.console.greennode.ai/k8s-cluster](https://vks.console.greennode.ai/k8s-cluster)
2. Chọn cluster muốn xóa và chọn **Delete**
3. Xác nhận xóa

{% hint style="warning" %}
**Lưu ý khi xóa Multi-AZ Cluster:**

Khi xóa cluster, hệ thống sẽ:

* Xóa tất cả **Control Plane components** trên **mọi AZ**
* Xóa tất cả **Node Groups** và **Worker Nodes**
* Giải phóng **network resources** (subnets vẫn còn trong VPC)
* Xóa **Security Group** mặc định của cluster
* Xóa **Load Balancer** mặc định của cluster

Các tài nguyên sau **có thể không bị xóa tự động**:

* Load Balancer được integrate vào cluster bởi bạn
* Persistent Volume được integrate vào cluster bởi bạn
{% endhint %}

***

## Giới hạn và Lưu ý

### Giới hạn hiện tại

| Giới hạn | Mô tả |
| --- | --- |
| **Không thể chuyển đổi** | Không thể chuyển đổi cluster từ Single-AZ sang Multi-AZ (hoặc ngược lại) sau khi đã tạo |
| **Không thể thay đổi subnets** | Không thể thêm/bớt subnet sau khi đã tạo Multi-AZ Cluster |
| **Node Group vẫn Single-AZ** | Mỗi Node Group chỉ hỗ trợ triển khai trong 1 subnet (1 AZ) |
| **VPC DNS bắt buộc** | VPC phải bật DNS để tạo Multi-AZ Cluster |
| **Platform Service Subnet bắt buộc** | VPC phải có Platform Service Subnet để tạo Multi-AZ Cluster. Hiện chỉ VPC có CIDR `/16` hỗ trợ subnet này. Xem [cách kích hoạt](../../vserver/compute/network/virtual-private-cloud-vpc/README.md#kich-hoat-platform-service-subnet) |

### Lưu ý quan trọng

{% hint style="success" %}
**Về chi phí:**

Hiện tại, tính năng Multi-AZ Control Plane được cung cấp **miễn phí** cho cả Public Cluster và Private Cluster. Khi có chi phí chính thức, GreenNode sẽ cập nhật tại trang [Thông báo và Cập nhật](../announcements/README.md).

Riêng **Private Cluster** phát sinh thêm chi phí cho **4 Private Service Endpoints** (IAM, vCR, vServer, vStorage). Public Cluster không phát sinh chi phí này.
{% endhint %}

{% hint style="warning" %}
**Về Private Service Endpoint (chỉ áp dụng cho Private Cluster):**

Private Cluster Multi-AZ sử dụng **Private Service Endpoint (PSE) Multi AZ**, hoạt động ở **cấp độ VPC**, khác với PSE của Private Cluster Single-AZ. Bạn cần lưu ý:

* **Ảnh hưởng toàn bộ VPC**: Khi gọi đến các dịch vụ vCR, IAM, vServer, vStorage, **tất cả resources trong VPC** (kể cả các resources không thuộc cluster) **đều đi qua PSE**.
* **Không xóa PSE**: Việc xóa PSE sẽ ảnh hưởng không chỉ cluster mà còn toàn bộ các resources khác trong VPC đang sử dụng các dịch vụ này.
* **Operators và dịch vụ nội bộ**: Các operators trên cluster truy cập **vServer**, **IAM**, **vStorage** thông qua PSE để hoạt động.
* **Truy cập internet**: Các nodes thuộc **Private Node Group** mặc định không kết nối được ra internet. Nếu cần, bạn sử dụng [NAT Gateway](../getting-started/create-a-public-cluster/create-a-public-cluster-with-private-node-group/pfsense-as-a-nat-gateway.md).
* **Pull image**: Các nodes pull image từ **vContainer Registry (vCR)** thông qua PSE. Các nodes thuộc Private Node Group không có NAT Gateway sẽ không pull được image từ registry bên ngoài (Docker Hub, ghcr.io, quay.io...).
* **Truy cập kube-api**: Bạn cần **đứng trong VPC** mà cluster sử dụng.

Chi tiết tham khảo tại [Khởi tạo một Private Cluster](../getting-started/khoi-tao-mot-private-cluster.md) và [Khởi tạo một Multi-AZ Cluster](../getting-started/khoi-tao-mot-multi-az-cluster.md).
{% endhint %}

{% hint style="info" %}
**Về Node Group:**

* Khi tạo cluster, Node Group đầu tiên chỉ có thể chọn 1 subnet từ danh sách subnets đã cấu hình cho cluster
* Để đảm bảo HA cho workloads, bạn nên tạo thêm Node Group ở các AZ khác sau khi cluster được tạo. Xem [Để ứng dụng cũng chịu được lỗi một AZ](#de-ung-dung-cung-chiu-duoc-loi-mot-az)
{% endhint %}

{% hint style="info" %}
**Về cross-AZ latency:**

Traffic giữa các AZ có thể có độ trễ cao hơn một chút so với traffic trong cùng AZ. Đây là đánh đổi để có High Availability.
{% endhint %}

***

## FAQ

### 1. Tôi có thể chuyển cluster từ Single-AZ sang Multi-AZ không?

**Không.** Hiện tại VKS không hỗ trợ chuyển đổi Control Plane Availability sau khi cluster đã được tạo. Bạn cần tạo mới cluster với cấu hình Multi-AZ, sau đó chuyển workloads sang theo hướng dẫn [Migrate Cluster từ VKS tới VKS](../migration/migrate-cluster-from-vks-to-vks.md).

### 2. Node Group của tôi có tự động phân bổ trên nhiều AZ không?

**Không.** Mỗi Node Group chỉ triển khai trong 1 AZ (1 subnet). Để phân bổ workloads trên nhiều AZ, bạn cần tạo nhiều Node Group ở các AZ khác nhau. Xem [Để ứng dụng cũng chịu được lỗi một AZ](#de-ung-dung-cung-chiu-duoc-loi-mot-az).

### 3. Điều gì xảy ra khi một AZ gặp sự cố?

Khi 1 AZ gặp sự cố:

* **Control Plane** tiếp tục hoạt động từ các AZ còn lại. Kết nối tới kube-api có thể gián đoạn ngắn trong lúc hệ thống chuyển hướng
* **Node Groups** ở AZ đó sẽ không available
* Kubernetes tự động tạo lại các pods trên nodes ở AZ khác, nếu bạn có Node Group ở AZ khác và các nodes đó còn đủ tài nguyên
* Các pods sử dụng Persistent Volume (Block Storage) không chuyển sang AZ khác được, vì volume chỉ thuộc một AZ. Với các ứng dụng này, bạn nên chạy nhiều replica ở nhiều AZ và đồng bộ dữ liệu ở tầng ứng dụng

### 4. Tại sao tôi không chọn được VPC hoặc Subnet khi tạo Multi-AZ Cluster?

* **VPC không hiển thị trong danh sách**: VPC chưa bật **DNS**. Vui lòng [bật DNS cho VPC](../../vdns/tinh-nang.md) trước khi tạo Multi-AZ Cluster.
* **Portal báo lỗi dưới trường Subnet**: VPC chưa có **Platform Service Subnet**. Chọn **Create one for the VPC** để tạo, hoặc xem [cách kích hoạt Platform Service Subnet](../../vserver/compute/network/virtual-private-cloud-vpc/README.md#kich-hoat-platform-service-subnet).

### 5. Tôi có thể chọn nhiều subnet cùng AZ cho Multi-AZ Cluster không?

Bạn có thể chọn nhiều subnet, nhưng phải đảm bảo các subnet thuộc **ít nhất 2 AZ khác nhau**. Nếu tất cả subnet đều thuộc cùng 1 AZ, hệ thống sẽ báo lỗi validation.

### 6. Node trong Multi-AZ Cluster có truy cập được internet không?

Tùy vào loại Node Group. Node thuộc **Public Node Group** truy cập internet trực tiếp, node thuộc **Private Node Group** cần NAT Gateway. Xem bảng tại [Multi-AZ với Public Cluster và Private Cluster](#multi-az-voi-public-cluster-va-private-cluster).
