# Gắn tag cho tài nguyên vServer với Terraform

Từ phiên bản **v1.3.24**, Terraform Provider for GreenNode hỗ trợ thuộc tính `tags` để gắn, sửa và xoá tag (cặp key/value) trên tài nguyên vServer. Thay đổi `tags` được cập nhật tại chỗ, không tạo lại tài nguyên.

{% hint style="warning" %}
**Đọc trước khi nâng cấp provider**

Terraform quản lý **toàn bộ** tag do người dùng gắn trên tài nguyên. Nếu tài nguyên đã có tag gắn ngoài Terraform (ví dụ trên Portal) mà cấu hình không khai báo `tags`, lần `terraform apply` tiếp theo sẽ **xoá các tag đó**. Xem cách giữ lại tại [Giữ tag gắn ngoài Terraform](gan-tag-cho-tai-nguyen-vserver-voi-terraform.md#giu-tag-ngoai-terraform).
{% endhint %}

### **Tài nguyên hỗ trợ**

| Tài nguyên | Resource Terraform |
| --- | --- |
| Server | [`vngcloud_vserver_server`](https://registry.terraform.io/providers/vngcloud/vngcloud/latest/docs/resources/vserver_server) |
| Volume | [`vngcloud_vserver_volume`](https://registry.terraform.io/providers/vngcloud/vngcloud/latest/docs/resources/vserver_volume) |
| Network Interface | [`vngcloud_vserver_network_interface`](https://registry.terraform.io/providers/vngcloud/vngcloud/latest/docs/resources/vserver_network_interface) |
| Virtual IP | [`vngcloud_vserver_vip`](https://registry.terraform.io/providers/vngcloud/vngcloud/latest/docs/resources/vserver_vip) |
| Network (VPC) | [`vngcloud_vserver_network`](https://registry.terraform.io/providers/vngcloud/vngcloud/latest/docs/resources/vserver_network) |
| Security Group | [`vngcloud_vserver_secgroup`](https://registry.terraform.io/providers/vngcloud/vngcloud/latest/docs/resources/vserver_secgroup) |

### **Điều kiện**

* Đã cài đặt Terraform và cấu hình provider theo hướng dẫn [Quản lý vServer với Terraform](quan-ly-vserver-voi-terraform.md).
* Dùng provider từ phiên bản **1.3.24** trở lên.
* Service account có các quyền sau, bên cạnh quyền quản lý tài nguyên tương ứng:

| Quyền | Mục đích |
| --- | --- |
| `vserver:ListTagByResourceId` | Đọc tag của tài nguyên. Policy `vServerFullAccess` và `vServerReadOnlyAccess` đã có quyền này |
| `vserver:UpdateTag` | Thêm, sửa, xoá tag trên tài nguyên đã tạo |

### **Cách thực hiện**

**Bước 1:** Khai báo phiên bản provider trong file `main.tf`:

```hcl
terraform {
  required_providers {
    vngcloud = {
      source  = "vngcloud/vngcloud"
      version = ">= 1.3.24"
    }
  }
}
```

Sau đó chạy lệnh sau để tải phiên bản mới:

```bash
terraform init -upgrade
```

**Bước 2:** Thêm `tags` vào tài nguyên. Ví dụ với Server:

```hcl
resource "vngcloud_vserver_server" "server" {
  project_id        = "pro-xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
  name              = "example-server"
  encryption_volume = false
  flavor_id         = "flav-xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
  image_id          = "img-xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
  network_id        = "net-xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
  subnet_id         = "sub-xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
  root_disk_size    = 20
  root_disk_type_id = "vtype-xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"

  tags = {
    env  = "prod"
    team = "backend"
  }
}
```

Các tài nguyên khác khai báo `tags` theo cùng cú pháp. Ví dụ với Security Group:

```hcl
resource "vngcloud_vserver_secgroup" "secgroup" {
  project_id = "pro-xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
  name       = "example-secgroup"

  tags = {
    env = "prod"
  }
}
```

**Bước 3:** Xem trước thay đổi, kiểm tra kỹ các dòng `tags` bị xoá (dấu `-`):

```bash
terraform plan
```

**Bước 4:** Áp dụng thay đổi:

```bash
terraform apply
```

### **Sửa và xoá tag**

| Bạn muốn | Cách khai báo | Kết quả |
| --- | --- | --- |
| Thêm, sửa hoặc xoá một tag | Sửa các cặp key/value trong `tags` | Cập nhật tại chỗ, không tạo lại tài nguyên |
| Xoá toàn bộ tag | Đặt `tags = {}` hoặc bỏ `tags` | Xoá toàn bộ tag do người dùng gắn |
| Khôi phục tag bị sửa trên Portal | Giữ nguyên cấu hình | `terraform plan` phát hiện khác biệt, `terraform apply` đưa tag về đúng cấu hình |

### **Giữ tag gắn ngoài Terraform** <a href="#giu-tag-ngoai-terraform" id="giu-tag-ngoai-terraform"></a>

Bạn có hai cách:

* Khai báo các tag hiện có vào `tags` để Terraform quản lý chúng.
* Thêm `ignore_changes` để Terraform không thay đổi tag của tài nguyên sau khi tạo:

```hcl
resource "vngcloud_vserver_server" "server" {
  # ...

  lifecycle {
    ignore_changes = [tags]
  }
}
```

{% hint style="info" %}
Khi dùng `ignore_changes = [tags]`, các thay đổi `tags` trong cấu hình cũng không được áp dụng lên tài nguyên đã tạo.
{% endhint %}

### **Quy tắc của tag**

| Quy tắc | Giá trị |
| --- | --- |
| Độ dài | Key và value đều từ 3 đến 255 ký tự |
| Ký tự hợp lệ | Chữ cái không dấu, chữ số và `_` `.` `-` `/` |
| Số tag trên mỗi tài nguyên | Theo quota của project, mặc định là 10 |
| Chữ hoa, chữ thường | Không phân biệt trong cùng project. Nếu đã có `env=prod` thì `env=Prod` dùng chung tag này và vẫn hiển thị là `prod` |

### **Lưu ý**

* **Tag hệ thống:** Tag do GreenNode tự gắn (ví dụ `vng.createdBy`, `vng.zone`) không hiển thị trong Terraform state và không bị Terraform thay đổi. Bạn không nên đặt key bắt đầu bằng `vng.`.
* **Boot volume:** Boot volume chỉ nhận tag của server **lúc tạo server**. Đổi tag của server sau đó không cập nhật tag của boot volume.
* **Chỉnh sửa trên Portal:** Tag có ký tự `.` hoặc `/` xem và xoá được trên Portal, nhưng không sửa được tại đó.
* **Scheduled Task:** Nếu bạn dùng [Scheduled Task theo tag](../operation-and-maintenance/tao-va-quan-ly-scheduled-task.md), việc đổi tag bằng Terraform cũng thay đổi danh sách máy chủ mà task áp dụng.

### **Xử lý sự cố**

| Thông báo lỗi | Nguyên nhân | Cách xử lý |
| --- | --- | --- |
| `Unsupported argument` tại `tags` | Provider đang dùng cũ hơn 1.3.24 | Cập nhật `version` rồi chạy `terraform init -upgrade` |
| `invalid key ...` hoặc `invalid value ...: must be 3-255 characters of letters, digits, '_', '.', '-', '/'` | Key hoặc value sai độ dài, hoặc có ký tự không hợp lệ. Ví dụ `version = "v1"` lỗi vì value chỉ có 2 ký tự | Sửa key hoặc value theo quy tắc của tag |
| `keys ... differ only by case; tag keys are case-insensitive` | Hai key chỉ khác nhau chữ hoa, chữ thường, ví dụ `Env` và `env` | Giữ lại một key |
| `cannot read tags of ...: missing permission "vserver:ListTagByResourceId"` | Service account thiếu quyền đọc tag | Thêm quyền `vserver:ListTagByResourceId` vào policy |
| `cannot update tags of ...: missing permission "vserver:UpdateTag"` | Service account thiếu quyền sửa tag | Thêm quyền `vserver:UpdateTag` vào policy |
