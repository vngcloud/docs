# Automatically Upgrade

Automatically Upgrade (Regular Upgrade) là việc VKS tự nâng cấp cluster theo **ngày/giờ trong tuần bạn chọn**, giúp cluster luôn ở phiên bản mới. Tính năng này là tùy chọn: bạn bật/tắt bằng **Enable Automatic Upgrade**.

Regular Upgrade tuân theo [Quy tắc nâng cấp](README.md#quy-tac-nang-cap): mỗi lần tối đa 1 minor version, Control Plane trước rồi đến Node Group, không hạ cấp.

{% hint style="info" %}
Nếu không bật Regular Upgrade, VKS **không tự nâng cấp** cluster của bạn, kể cả khi có bản vá bảo mật. Hãy theo dõi release note và [nâng cấp thủ công](manually-upgrade.md) khi VKS khuyến nghị.
{% endhint %}

***

## Regular Upgrade

### Hệ thống nâng cấp lên phiên bản nào

Mỗi lần chạy, VKS đưa cluster lên **một bước**:

* Nếu có Node Group đang chậm hơn Control Plane: lần này chỉ nâng các Node Group lên bằng phiên bản Control Plane.
* Nếu không: nâng Control Plane rồi các Node Group lên **phiên bản mới nhất trong minor hiện tại hoặc minor kế tiếp** mà VKS đã cho phép nâng cấp tự động.

{% hint style="warning" %}
Regular Upgrade **bao gồm cả nâng minor version**. Ví dụ cluster 1.31.x có thể được nâng lên 1.32.x trong một lần chạy, và lên 1.33.x ở lần chạy tuần sau. Minor version mới có thể gỡ bỏ các API cũ — hãy kiểm tra [API sẽ bị gỡ](README.md#truoc-khi-nang-cap) thường xuyên khi bật Regular Upgrade. Nếu cần kiểm soát thời điểm lên minor mới, hãy tắt Regular Upgrade và nâng cấp thủ công.
{% endhint %}

Phiên bản mới phát hành có thể chưa được chọn ngay cho Regular Upgrade; khi đó bạn vẫn có thể [nâng cấp thủ công](manually-upgrade.md) lên phiên bản đó.

### Lịch chạy

* Bạn chọn **một hoặc nhiều ngày trong tuần** và **một giờ** (định dạng 24h, ví dụ `20:00`, giờ Việt Nam UTC+07:00).
* Lần nâng cấp đầu tiên diễn ra **ít nhất 6 ngày** sau khi bạn lưu lịch, để bạn có thời gian chuẩn bị.
* Khoảng **6 ngày trước** mỗi lần chạy, VKS gửi email thông báo phiên bản hiện tại, phiên bản đích và thời điểm chạy.
* Sau mỗi lần chạy, VKS lên lịch cho lần tiếp theo theo các ngày bạn đã chọn — **chỉ khi còn phiên bản mới hơn**. Nếu cluster đã ở phiên bản mới nhất được phép, sẽ không có email và không có lần chạy nào.
* Mỗi cluster chỉ có một lần nâng cấp đang chờ tại một thời điểm.

<details>

<summary>Ví dụ: chọn Thứ Ba hằng tuần, 20:00</summary>

Giả sử hôm nay là **Thứ Hai, 14/12/2026**, cluster đang ở 1.31 và đã có 1.32, 1.33.

* **16/12/2026 (Thứ Tư):** email thông báo lần nâng cấp 1.
* **22/12/2026 (Thứ Ba) 20:00:** nâng cấp lần 1, cluster lên 1.32.
* **23/12/2026 (Thứ Tư):** email thông báo lần nâng cấp 2.
* **29/12/2026 (Thứ Ba) 20:00:** nâng cấp lần 2, cluster lên 1.33.
* Sau đó không còn phiên bản mới hơn → không có email, không có lần chạy cho tới khi VKS phát hành phiên bản mới.

Thứ Ba gần nhất (15/12) bị bỏ qua vì chưa đủ 6 ngày kể từ khi lưu lịch.

</details>

### Khi nào một lần chạy bị bỏ qua hoặc hoãn

* **Bạn đổi lịch hoặc tắt Regular Upgrade** trước thời điểm chạy: lần chạy đã thông báo bị hủy; lịch mới được tính lại từ đầu (ít nhất 6 ngày).
* **Bạn đã nâng cấp thủ công** lên phiên bản đích trước thời điểm chạy: lần chạy không còn việc gì để làm. Bạn có thể bỏ qua email đã nhận.
* **Cluster không ở trạng thái Active**, hoặc có Node Group đang không ở trạng thái Active/Degraded (ví dụ đang cập nhật): hệ thống không lên lịch nâng cấp.
* **Tải hệ thống:** VKS giới hạn số cluster nâng cấp trong một ngày, nên một lần chạy có thể bị chuyển sang chu kỳ kế tiếp. Lần chạy cũng được chuyển sang chu kỳ kế tiếp nếu không bắt đầu được trong khoảng 3 giờ sau giờ đã hẹn.

Node Group ở trạng thái **Error** không được nâng cấp tự động.

***

## Cấu hình Regular Upgrade

### Khi tạo cluster (VKS Portal)

**Bước 1:** Truy cập [VKS Portal](https://vks.console.greennode.ai/overview), chọn **Create a Cluster**.

**Bước 2:** Tại mục **Cluster Upgrade Policy**:

* Chọn **Enable Automatic Upgrade** để bật Regular Upgrade, rồi chọn:
  * **Ngày trong tuần**: một hoặc nhiều ngày (ví dụ Monday, Thursday).
  * **Giờ**: ví dụ 20:00.
* Bỏ chọn **Enable Automatic Upgrade** để tắt Regular Upgrade.

![Cấu hình Cluster Upgrade Policy khi tạo cluster](../../.gitbook/assets/vks_autoupgrade1.png)

**Bước 3:** Chọn **Create Kubernetes cluster**, chờ cluster chuyển từ **Creating** sang **Active**.

### Với cluster đã có (VKS Portal)

**Bước 1:** Mở chi tiết cluster, chọn tab **Upgrade**. Mục đầu tiên hiển thị trạng thái **Automatic upgrade** (Enabled/Disabled) và **Upgrade window** hiện tại. Bấm biểu tượng **Edit** (bút chì) để mở hộp thoại **Edit Maintenance policy**. Cluster phải ở trạng thái **Active**.

**Bước 2:** Bật/tắt **Enable Automatic Upgrade**, chọn ngày và giờ.

![Bật/tắt Enable Automatic Upgrade](../../.gitbook/assets/vks-enable-automatic-upgrade.png)

**Bước 3:** Bấm **Save**. Lịch mới được tính lại từ thời điểm lưu (lần chạy đầu ít nhất sau 6 ngày).

### Bằng GreenNode CLI

```bash
# Bật hoặc đổi lịch: Thứ Hai và Thứ Năm, 20:00
grn vks config-auto-upgrade --cluster-id <cluster-id> --weekdays Mon,Thu --time 20:00

# Tắt Regular Upgrade
grn vks delete-auto-upgrade-config --cluster-id <cluster-id>
```

### Bằng Terraform

Khai báo khối `auto_upgrade_config` trong resource `vngcloud_vks_cluster`. Thay đổi được áp dụng tại chỗ, không tạo lại cluster.

```hcl
resource "vngcloud_vks_cluster" "primary" {
  # ...
  auto_upgrade_config {
    weekdays = "mon,thu"
    time     = "20:00"
  }
}
```

Chi tiết: [Terraform Registry — vngcloud_vks_cluster](https://registry.terraform.io/providers/vngcloud/vngcloud/latest/docs/resources/vks_cluster).
