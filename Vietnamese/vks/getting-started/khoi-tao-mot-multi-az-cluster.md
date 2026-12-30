# Khởi tạo một Multi-AZ Cluster

Multi-AZ Cluster cho phép triển khai Control Plane trên nhiều Availability Zones, đảm bảo **High Availability** cho cluster của bạn. Khi một AZ gặp sự cố, Control Plane tiếp tục hoạt động từ các AZ còn lại và bạn không cần can thiệp thủ công.

Bạn có thể tạo Multi-AZ Cluster ở chế độ **Public** hoặc **Private**.

Để tìm hiểu thêm về khái niệm, kiến trúc và so sánh giữa Single-AZ và Multi-AZ, vui lòng tham khảo tại [Multi-AZ Control Plane](../clusters/multi-az-control-plane.md).

Ngoài việc tạo qua Portal, bạn cũng có thể tạo Multi-AZ Cluster qua [VKS API](https://docs.api.greennode.ai/service-docs/vks-api.html) hoặc [VKS Terraform](https://registry.terraform.io/providers/vngcloud/vngcloud/latest/docs/resources/vks_cluster).

***

## Điều kiện cần

Để khởi tạo một Multi-AZ Cluster, bạn cần đảm bảo các điều kiện sau:

### 1. VPC phải bật DNS

{% hint style="warning" %}
**Quan trọng:**

Multi-AZ Control Plane **chỉ hỗ trợ VPC đã bật DNS (vDNS)**. Nếu VPC chưa bật DNS, VPC đó sẽ **không hiển thị** trong dropdown khi tạo Multi-AZ Cluster.
{% endhint %}

Để bật DNS cho VPC, xem [Kích hoạt máy chủ DNS](../../vdns/tinh-nang.md). Nếu VPC đang có VM, bạn cần cập nhật DHCP trên các VM đó sau khi bật DNS để VM nhận cấu hình DNS mới.

### 2. Chuẩn bị Subnets

* **Tối thiểu 2 subnets** từ **2 Availability Zone khác nhau**
* Tất cả subnets phải thuộc **cùng một VPC**
* Các subnets phải ở trạng thái **ACTIVE**
* Nếu dùng **Private Node Group**, subnet của Node Group phải có kích thước từ `/27` trở lên (ví dụ `/24`, `/26`, `/27`)
* Nếu dùng **Cilium VPC Native Routing**, subnet đầu tiên bạn chọn cho cluster và subnet của mỗi Node Group phải có **Secondary IP range** chưa được cluster khác sử dụng. Xem [Cilium VPC Native Routing](../network/cni/su-dung-cni-cilium-vpc-native-routing.md)

Ví dụ cấu hình subnets hợp lệ:

| Subnet Name | AZ     | CIDR         | Hợp lệ? |
| ----------- | ------ | ------------ | ------- |
| sub-1A      | HCM-1A | 10.60.0.0/24 | ✅       |
| sub-1B      | HCM-1B | 10.60.1.0/24 | ✅       |

Ví dụ cấu hình subnets **không** hợp lệ:

| Subnet Name | AZ     | CIDR         | Lý do không hợp lệ |
| ----------- | ------ | ------------ | ------------------ |
| sub-1A      | HCM-1A | 10.60.0.0/24 | ❌ Cùng AZ          |
| sub-2A      | HCM-1A | 10.60.3.0/24 | ❌ Cùng AZ          |

### 3. VPC phải có Platform Service Subnet

VPC cần có **Platform Service Subnet** (subnet mặc định, là tính năng phía VPC). Yêu cầu này áp dụng cho mọi Multi-AZ Cluster, cả Public và Private. Subnet này dành riêng cho hệ thống, bạn không dùng được cho Node Group. Nếu VPC của bạn chưa có, xem [cách kích hoạt Platform Service Subnet](../../vserver/compute/network/virtual-private-cloud-vpc/README.md#kich-hoat-platform-service-subnet).

### 4. Các điều kiện khác

* Có ít nhất 1 **SSH key** đang ở trạng thái **ACTIVE**. Nếu bạn chưa có SSH key, vui lòng khởi tạo theo hướng dẫn tại [đây.](../../vserver/compute/security/ssh-key-bo-khoa.md)
* Đã cài đặt **kubectl** trên thiết bị dùng để kết nối tới cluster. Phiên bản kubectl không nên lệch quá một minor version so với cluster. Xem [hướng dẫn cài đặt](https://kubernetes.io/vi/docs/tasks/tools/install-kubectl/).

***

## Khởi tạo Cluster

Để khởi tạo một Multi-AZ Cluster, hãy làm theo các bước bên dưới:

**Bước 1:** Truy cập vào [https://vks.console.greennode.ai/overview](https://vks.console.greennode.ai/overview)

**Bước 2:** Nếu đây là lần đầu bạn sử dụng VKS, chọn **Activate** tại màn hình **Overview** và chờ hệ thống khởi tạo tài khoản VKS.

**Bước 3:** Chọn **Create a Cluster.**

**Bước 4:** Tại màn hình khởi tạo Cluster, cấu hình thông tin cho **Cluster Configuration**:

* Cluster Information:
  * **Cluster Name:** Tên cho Cluster của bạn. Tên dài từ 5 đến 20 ký tự, chỉ chứa chữ thường (a-z), số (0-9) và dấu '-', bắt đầu và kết thúc bằng chữ hoặc số. Tên phải là duy nhất trong Khu vực và tài khoản GreenNode mà bạn đang tạo Cluster.
  * **Kubernetes Version:** Phiên bản Kubernetes sẽ sử dụng cho Cluster của bạn. Chúng tôi khuyên bạn nên chọn phiên bản mới nhất, trừ khi bạn cần phiên bản cũ hơn.
  * **Description:** Nhập vào thông tin bạn muốn ghi chú cho Cluster nhằm tạo dấu hiệu riêng cho việc quản lý chúng dễ dàng hơn trong tương lai.

**Bước 5:** Cấu hình **Network Setting** — đây là bước quan trọng nhất để tạo Multi-AZ Cluster:

* **Control Plane Availability:** Chọn **Multi-AZ** để triển khai Control Plane trên nhiều Availability Zone.

Có 2 lựa chọn (trên hạ tầng VKS mới tại region HCM, mọi cluster đều là Multi-AZ nên Portal không hiển thị trường này):

| Option                   | Mô tả                                                                                                      |
| ------------------------ | ---------------------------------------------------------------------------------------------------------- |
| **Single-AZ** (mặc định) | Triển khai cluster trong một Availability Zone. Phù hợp cho môi trường development và testing.             |
| **Multi-AZ**             | Triển khai cluster trên nhiều Availability Zones để đảm bảo High Availability. Khuyến nghị cho production. |

* **Chế độ truy cập:** Chọn **Public** hoặc **Private**. Lựa chọn này quyết định cách bạn kết nối tới kube-api và chi phí phát sinh:

| | Public Cluster | Private Cluster |
| --- | --- | --- |
| **Truy cập kube-api** | Từ internet, có thể giới hạn bằng [Whitelist](../clusters/whitelist.md) | Chỉ từ trong VPC của cluster |
| **Private Service Endpoint** | Không tạo | Hệ thống tự động tạo 4 endpoint (IAM, vCR, vServer, vStorage), có tính phí |

{% hint style="warning" %}
**Với Private Cluster:** các Private Service Endpoint ảnh hưởng tới toàn bộ VPC, kể cả các resources không thuộc cluster. Vui lòng đọc [lưu ý về Private Service Endpoint](../clusters/multi-az-control-plane.md#luu-y-quan-trong) trước khi tạo.
{% endhint %}

* **Network type:** Lựa chọn loại network mà bạn mong muốn sử dụng cho Cluster. VKS hỗ trợ **Cilium Overlay** và **Cilium VPC Native Routing**.
  * Đối với loại network **Cilium Overlay**: Encapsulation Mode được hệ thống chọn mặc định và bạn không thể thay đổi. Bạn có thể nhập lại thông số **CIDR** (dải mạng ảo mà các pod sẽ sử dụng).
  * Đối với loại network **Cilium VPC Native Routing**: Khi chọn loại network này, trường **Node CIDR mask size** sẽ xuất hiện ngay tại phần Network Setting. Thông số này cho biết kích thước CIDR dành cho mỗi node, quyết định số lượng địa chỉ IP từ dải Pod IP range có thể cấp phát cho node đó. Bạn có thể chọn từ `/24` đến `/26`.

{% hint style="info" %}
**Lưu ý về Cilium VPC Native Routing và Multi-AZ:**

Khi chọn **Cilium VPC Native Routing** kết hợp với **Multi-AZ**, trường **Pod IP range** (Default Pod IP range) sẽ **không nằm** ở phần Network Setting mà được chuyển xuống phần **Node Group Network Setting** (Bước 7). Điều này cho phép mỗi Node Group tại mỗi AZ có thể cấu hình Pod IP range riêng.
{% endhint %}

* **VPC:** Chọn VPC đã **bật DNS** từ dropdown. Lưu ý: khi chọn Multi-AZ, **chỉ các VPC đã bật DNS mới hiển thị**. Nếu bạn không thấy VPC nào trong danh sách, xem [cách bật DNS cho VPC](#id-1.-vpc-phai-bat-dns).
* **Subnets:** Khi chọn **Multi-AZ**, trường Subnet thay đổi thành dạng **multi-select dropdown**, cho phép bạn chọn nhiều subnets:
  * Hệ thống sẽ **tự động chọn sẵn 1 subnet đầu tiên của mỗi AZ** có trong VPC. Ví dụ: Nếu VPC có subnets ở HCM-1A, HCM-1B, HCM-1C → Mặc định chọn sẵn 3 subnets (1 subnet/zone).
  * Các subnet đã chọn hiển thị dạng **chip/tag**. Click nút **(x)** trên chip để xóa subnet khỏi danh sách đã chọn.
  * Bạn có thể thêm/bớt subnet nhưng phải đảm bảo **tối thiểu 2 subnets từ 2 AZ khác nhau**.

{% hint style="info" %}
**Validation Rules:**

* Tối thiểu **2 subnets** phải được chọn
* Các subnets phải thuộc **ít nhất 2 AZ khác nhau**
* Nếu chọn 2 subnet cùng AZ, hệ thống sẽ hiển thị lỗi: _"Các subnet phải thuộc ít nhất 2 Availability Zone khác nhau"_
{% endhint %}

{% hint style="warning" %}
**Platform Service Subnet:** VPC phải có subnet này thì bạn mới chọn được Subnet cho Multi-AZ Cluster. Nếu VPC chưa có, hệ thống báo lỗi ngay dưới trường **Subnet**. Khi đó, chọn **Create one for the VPC** để tạo Platform Service Subnet cho VPC, hoặc chọn một VPC khác.
{% endhint %}

**Bước 6:** Cấu hình **Default Node Group Configuration**:

* Node Group Information:
  * **Node Group Name**: Tên gợi nhớ cho Node Group của bạn. Tên dài từ 5 đến 15 ký tự, chỉ chứa chữ thường (a-z), số (0-9) và dấu '-', bắt đầu và kết thúc bằng chữ hoặc số.
  * **Number of nodes:** Số lượng Worker node của Node Group, từ 1 node trở lên. Số node tối đa phụ thuộc giới hạn **Nodes / Node Group** của tài khoản, xem tại [Usage & Limits](../usage-limits.md).
* Node Group Automation Setting:
  * **Auto Healing:** Tự động phát hiện và thay thế node bị lỗi. Tính năng này được bật mặc định.
  * **Auto Scaling:** Bật tính năng tự động tăng/giảm số node của Node Group.
    * **Minimum node**: số node tối thiểu của Node Group.
    * **Maximum node**: số node tối đa mà Node Group có thể scale tới.
  * **Node Group upgrade strategy:** Chiến lược upgrade Node Group thông qua phương thức **Surge upgrade**.
    * **Max surge:** giới hạn số lượng node được nâng cấp đồng thời. Mặc định **Max surge = 1**.
    * **Max unavailable**: giới hạn số lượng node không thể truy cập trong quá trình nâng cấp. Mặc định **Max unavailable = 0**.
* Node Group Setting:
  * **Image**: mặc định chúng tôi cung cấp 1 loại Image là Ubuntu with containerd.
  * **Instance type**: chọn loại phiên bản cấu hình phù hợp cho Worker node theo nhu cầu sử dụng của bạn.
* Node Group Volume Setting: **Cấu hình Boot Volume** – Các thông số được cài đặt mặc định bởi hệ thống giúp tối ưu cho Cluster của bạn.

**Bước 7:** Cấu hình **Node Group Network Setting** — đây là phần khác biệt so với Single-AZ Cluster:

* Chọn loại Node Group:
  * **Public Node Group**: node có Floating IP (Public IP) và truy cập được internet trực tiếp.
  * **Private Node Group**: node chỉ có IP private. Để node truy cập internet, ví dụ khi pull image từ Docker Hub, bạn cần cấu hình [NAT Gateway](create-a-public-cluster/create-a-public-cluster-with-private-node-group/pfsense-as-a-nat-gateway.md).
* **VPC:** Kế thừa từ Network Configuration (read-only, không thể thay đổi).
* **Subnet:** Dropdown single-select, **chỉ hiển thị các subnets đã chọn cho cluster ở Bước 5**. Mỗi Node Group chỉ được chọn **1 subnet** (tương ứng với 1 AZ).
* **Pod IP range** _(chỉ hiển thị khi Network type = Cilium VPC Native Routing)_: Dải địa chỉ IP thứ cấp (Secondary IP range) được sử dụng để cấp phát IP cho các pod trên Node Group này. Bạn cần lựa chọn ít nhất 1 dải Secondary IP range đã tạo từ vServer.

{% hint style="info" %}
**Lưu ý:**

* AZ của Node Group được xác định tự động dựa trên subnet đã chọn.
* Bạn có thể tạo thêm Node Group ở các AZ khác sau khi cluster được tạo.
* Để đảm bảo High Availability cho workloads, bạn nên tạo nhiều Node Group ở các AZ khác nhau. Điều này giúp phân bổ worker nodes trên nhiều AZ, tăng khả năng chịu lỗi cho ứng dụng.
* Khi sử dụng **Cilium VPC Native Routing**, mỗi Node Group có thể chọn **Pod IP range riêng**, phù hợp với việc phân bổ tài nguyên mạng theo từng AZ.
{% endhint %}

* Node Group Security Setting: Bạn có thể chọn **Security Group và SSH Key** cho Node Group của bạn.
* Node Group Metadata Setting: Bạn có thể nhập **Metadata** tương ứng cho Node Group.

**Bước 8:** Cấu hình **Plugin**:

* **Enable BlockStore Persistent Disk CSI Driver**: bật để chúng tôi tự động cài đặt CSI Controller trên Cluster của bạn.
* **Enable vLB Native Integration Driver**: bật để chúng tôi tự động cài đặt LB Controller trên Cluster của bạn.

**Bước 9:** Chọn **Create Kubernetes cluster.** Hãy chờ vài phút để chúng tôi khởi tạo Cluster của bạn, trạng thái của Cluster lúc này là **Creating**.

**Bước 10:** Khi trạng thái **Cluster** là **Active**, bạn có thể xem thông tin Cluster, thông tin Node Group bằng cách chọn vào Cluster Name tại cột **Name**. Tại cột **Control Plane Availability**, bạn sẽ thấy giá trị **Multi-AZ** xác nhận cluster đã được tạo đúng cấu hình.

***

## Kết nối và kiểm tra thông tin Cluster vừa tạo

Multi-AZ Cluster hỗ trợ cả 2 chế độ truy cập **Public Cluster** và **Private Cluster**. Cách kết nối tới kube-api tùy thuộc vào chế độ bạn đã chọn ở Bước 5:

{% hint style="info" %}
**Với Public Cluster:**

kube-api endpoint được expose ra internet. Mặc định, bạn có thể kết nối tới kube-api từ **bất kỳ đâu** có kết nối internet, không cần đứng trong VPC. Để giới hạn các IP được phép kết nối, sử dụng [Whitelist](../clusters/whitelist.md).
{% endhint %}

{% hint style="warning" %}
**Với Private Cluster:**

kube-api endpoint chỉ accessible từ trong VPC. Để truy cập vào **kube-api** của Control Plane, bạn cần **đứng trong VPC** mà bạn đã chọn sử dụng cho Cluster. Nếu bạn không đứng trong VPC, bạn sẽ không thể kết nối tới kube-api.

Bạn có thể SSH vào một server trong cùng VPC để thực hiện các bước bên dưới.
{% endhint %}

Sau khi Cluster được khởi tạo thành công, bạn có thể thực hiện kết nối và kiểm tra thông tin Cluster vừa tạo theo các bước:

**Bước 1:** Truy cập vào [https://vks.console.greennode.ai/k8s-cluster](https://vks.console.greennode.ai/k8s-cluster)

**Bước 2:** Danh sách Cluster được hiển thị, chọn biểu tượng 3 chấm, sau đó chọn **Download config file** để tải file kubeconfig. File này có toàn quyền truy cập vào Cluster, bạn cần bảo quản cẩn thận và không chia sẻ.

**Bước 3:** Đổi tên file này thành **config** và lưu vào thư mục **\~/.kube** (đường dẫn đầy đủ là **\~/.kube/config**). Nếu đã có file này, bạn cần sao lưu trước để không ghi đè cấu hình của cluster khác.

**Bước 4:** Thực hiện kiểm tra Cluster thông qua lệnh:

* Chạy câu lệnh sau đây để kiểm tra **node**

```
kubectl get nodes
```

* Nếu các node ở trạng thái **Ready** như ví dụ bên dưới, Cluster của bạn đã được khởi tạo thành công:

```
NAME                                       STATUS   ROLES    AGE   VERSION
vks-multi-az-cluster-nodegroup-1a-abc123   Ready    <none>   5m    v1.34.13
```

* Chạy câu lệnh sau đây để kiểm tra **service**

```
kubectl get svc
```

* Kết quả trả về tương tự sau:

```
NAME         TYPE        CLUSTER-IP   EXTERNAL-IP   PORT(S)   AGE
kubernetes   ClusterIP   10.96.0.1    <none>        443/TCP   10m
```

{% hint style="info" %}
**Bước tiếp theo:**

* Để đảm bảo High Availability cho workloads, bạn nên **tạo thêm Node Group ở các AZ khác**. Tham khảo hướng dẫn quản lý Node Group tại [đây](../node-groups/README.md).
* Để tìm hiểu thêm về quản lý, upgrade và xóa Multi-AZ Cluster, vui lòng tham khảo tại [Multi-AZ Control Plane](../clusters/multi-az-control-plane.md).
{% endhint %}
