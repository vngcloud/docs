# Manually Upgrade

Nâng cấp thủ công chạy ngay khi bạn thực hiện. Làm theo thứ tự: Control Plane trước, sau đó Node Group.

Trước khi bắt đầu, hãy đọc [Quy tắc nâng cấp](README.md#quy-tac-nang-cap) và hoàn thành [checklist trước khi nâng cấp](README.md#truoc-khi-nang-cap).

{% hint style="info" %}
* Cluster phải ở trạng thái **Active** và các Node Group ở trạng thái **Active** trước khi nâng cấp.
* Trong lúc nâng cấp, bạn không thể thay đổi cấu hình cluster.
* Thời gian nâng cấp phụ thuộc vào số node và workload của cluster.
{% endhint %}

***

## Nâng cấp Control Plane

### Trên VKS Portal

**Bước 1:** Truy cập [VKS Portal](https://vks.console.greennode.ai/overview), chọn menu **Kubernetes Cluster**.

**Bước 2:** Mở hộp thoại nâng cấp bằng một trong hai cách:

* Tại danh sách cluster, chọn biểu tượng **⋮** (Menu) ở cluster cần nâng cấp → **Upgrade control plane version**.
* Hoặc mở chi tiết cluster, bấm **Upgrade** cạnh mục **Version**.

**Bước 3:** Chọn phiên bản đích. Danh sách gồm các phiên bản mới hơn trong minor hiện tại (patch hoặc bản build mới hơn) và các phiên bản của minor kế tiếp.

**Bước 4:** Xác nhận. Trạng thái cluster chuyển sang **Updating**; khi trở lại **Active**, Control Plane đã nâng cấp xong.

{% hint style="info" %}
Nếu chọn minor kế tiếp mà nhận lỗi `Version is not compatible with node group.`, nghĩa là có Node Group đang chậm hơn Control Plane — hãy [nâng cấp Node Group](#nang-cap-node-group) lên phiên bản Control Plane hiện tại trước.
{% endhint %}

### Bằng GreenNode CLI

```bash
# Xem các phiên bản hiện có
grn vks list-cluster-versions

# Nâng cấp Control Plane
grn vks update-cluster --cluster-id <cluster-id> --k8s-version <phiên-bản-đích>
```

### Bằng Terraform

Đổi thuộc tính `version` của resource `vngcloud_vks_cluster` rồi chạy `terraform apply`. Thay đổi này nâng cấp cluster tại chỗ, **không** tạo lại cluster.

```hcl
resource "vngcloud_vks_cluster" "primary" {
  # ...
  version = "<phiên-bản-đích>"
}
```

***

## Nâng cấp Node Group

Node Group chỉ có thể nâng lên phiên bản **không mới hơn Control Plane**. Thông thường bạn nâng Node Group lên đúng phiên bản Control Plane sau khi Control Plane đã nâng cấp xong.

### Trên VKS Portal

Khi phiên bản Node Group khác phiên bản Control Plane, Portal hiển thị thông báo và nút nâng cấp trong tab **Node group**.

**Bước 1:** Truy cập [VKS Portal](https://vks.console.greennode.ai/overview), chọn menu **Kubernetes Cluster**, mở chi tiết cluster cần nâng cấp.

**Bước 2:** Tại tab **Node group**, bấm **Upgrade Node group version**.

**Bước 3:** Phiên bản đích là phiên bản Control Plane hiện tại (đã chọn sẵn). Bấm **Save**.

**Bước 4:** Trạng thái các Node Group chuyển sang **Updating**; khi trở lại **Active**, Node Group đã nâng cấp xong.

{% hint style="info" %}
Trên Portal, thao tác này nâng cấp **tất cả** Node Group của cluster lên phiên bản Control Plane. Để nâng từng Node Group riêng lẻ, dùng CLI hoặc Terraform.
{% endhint %}

Node Group được nâng cấp theo cơ chế surge — xem [Điều gì xảy ra khi nâng cấp](README.md#node-group) và cấu hình `maxSurge` / `maxUnavailable`.

### Bằng GreenNode CLI

Nâng cấp từng Node Group:

```bash
grn vks upgrade-nodegroup-version --cluster-id <cluster-id> --nodegroup-id <nodegroup-id> --k8s-version <phiên-bản-đích>
```

Thêm `--dry-run` vào các lệnh CLI để kiểm tra yêu cầu mà không thực hiện.

### Bằng Terraform

Đổi thuộc tính `kubernetes_version` của resource `vngcloud_vks_cluster_node_group` rồi chạy `terraform apply`. Thay đổi này nâng cấp các node theo cơ chế surge, **không** tạo lại Node Group.

```hcl
resource "vngcloud_vks_cluster_node_group" "primary" {
  # ...
  kubernetes_version = "<phiên-bản-đích>"
}
```

{% hint style="warning" %}
Với Node Group khai báo **inline** trong `vngcloud_vks_cluster` (khối `node_group`), đổi `kubernetes_version` không có tác dụng. Hãy quản lý Node Group bằng resource riêng `vngcloud_vks_cluster_node_group` nếu muốn nâng cấp qua Terraform.
{% endhint %}

### Tài liệu tham khảo

* API: [VKS API reference](https://docs.api.greennode.ai/service-docs/vks-api.html)
* Terraform: [Working VKS with Terraform](https://docs.greennode.ai/vn/vks/su-dung-vks-voi-terraform) · [Terraform Registry — vngcloud_vks_cluster](https://registry.terraform.io/providers/vngcloud/vngcloud/latest/docs/resources/vks_cluster) · [vngcloud_vks_cluster_node_group](https://registry.terraform.io/providers/vngcloud/vngcloud/latest/docs/resources/vks_cluster_node_group)

***

## Sau khi nâng cấp

* Kiểm tra cluster và các Node Group ở trạng thái **Active**, mọi node ở trạng thái **Ready** (`kubectl get nodes`).
* Kiểm tra các ứng dụng hoạt động bình thường.
* Nếu nâng cấp báo lỗi hoặc bị treo lâu, xem [Xử lý lỗi thường gặp](README.md#xu-ly-loi-thuong-gap) hoặc liên hệ bộ phận hỗ trợ kèm ID cluster.
