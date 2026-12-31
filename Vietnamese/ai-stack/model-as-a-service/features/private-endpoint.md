---
description: "Gọi GreenNode MaaS từ VPC của bạn qua mạng nội bộ bằng Endpoint tạo trên vNetwork."
---

# Private Endpoint

Bạn gọi được model từ máy chủ trong VPC mà request không đi qua internet công cộng, phù hợp khi hệ thống có yêu cầu bảo mật hoặc tuân thủ không cho dữ liệu ra ngoài. Private Endpoint được tạo trên **vNetwork** với dịch vụ `maas-hcm`; API key, model ID và định dạng request giữ nguyên.

## Điều kiện

* VPC và Subnet tại region HCM.
* API key MaaS và model đã được bật.

## Tạo Endpoint

1. Mở [vNetwork → Endpoint](https://hcm-3-vnetwork.console.greennode.ai/endpoint/list) với region HCM.
2. Chọn **Create an Endpoint** và đặt tên cho Endpoint.
3. Chọn **Zone**. HCM-1C dùng chung cho mọi người dùng; HCM-1A và HCM-1B cần liên hệ GreenNode để được bật.
4. Ở **Service Categories**, chọn **VNGEndpoint**.
5. Ở **Service Selection**, chọn **maas-hcm**.
6. Chọn VPC và Subnet sẽ gọi MaaS.
7. Bật **Enable Private DNS** nếu VPC hỗ trợ DNS, để không phải khai báo host thủ công.
8. Kiểm tra giá tại **Summary**, rồi nhấn **CREATE ENDPOINT**.

Mỗi VPC chỉ tạo được một Endpoint bật **Enable Private DNS** cho mỗi dịch vụ. Chi tiết các tuỳ chọn xem tại [Tạo mới Endpoint](../../../vnetwork/endpoint/tao-moi-endpoint.md).

## Gọi MaaS qua Endpoint

Mở trang chi tiết Endpoint và ghi lại **Endpoint URL** cùng **Endpoint IP**.

1. Nếu VPC không hỗ trợ DNS hoặc bạn không bật **Enable Private DNS**, thêm một dòng vào `/etc/hosts` (Linux, macOS) hoặc `C:\Windows\System32\drivers\etc\hosts` (Windows) trên từng máy gọi MaaS:

   ```
   <Endpoint IP>    <tên miền trong Endpoint URL>
   ```

2. So **Endpoint URL** với base URL `https://maas-llm-aiplatform-hcm.api.vngcloud.vn`. Trùng tên miền thì giữ nguyên cấu hình ứng dụng; khác thì đổi base URL sang Endpoint URL.
3. Từ một máy trong VPC, gọi thử:

   ```bash
   curl https://<tên miền trong Endpoint URL>/v1/models \
     -H "Authorization: Bearer $GREENNODE_API_KEY"
   ```

{% hint style="info" %}
Gọi bằng tên miền, không gọi thẳng bằng Endpoint IP, để chứng chỉ TLS khớp.
{% endhint %}

## Kết quả

Request trả về danh sách model nghĩa là máy trong VPC đã gọi được MaaS. Để chắc chắn request đi qua Endpoint, kiểm tra tên miền đang phân giải về **Endpoint IP** (ví dụ bằng `ping` hoặc `nslookup` khi bật Private DNS).
