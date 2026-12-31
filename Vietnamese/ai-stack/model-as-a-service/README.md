---
description: >-
  AI Platform cung cấp dịch vụ Mô hình dưới dạng Dịch vụ (MaaS), cho phép các
  nhà phát triển và doanh nghiệp dễ dàng tích hợp các mô hình AI mạnh mẽ vào ứng
  dụng của họ.
---

# Model as a Service

Truy cập vào phần [Models ](https://aiplatform.console.greennode.ai/models)trong AI Platform. Số dư hiển thị ở góc trên theo **credit** (`1 credit = 1 VND`).

* Để sử dụng và enable bất kỳ mô hình nào, bạn cần có API key. [xem thêm](../ai-platform/bat-dau-voi-ai-platform.md#id-6.-quan-ly-api-keys)

Bạn có thể lọc và sắp xếp model ngay trên trang Models: **Context length**, **Hosting mode**, **API compatibility**, **Input modality**, **Provider**, cùng **Sort by** và **Search models by name**. Xem chi tiết từng bộ lọc, thẻ model và trang Model detail tại [Trang Models và Model detail](portal/models.md).

### Bật / Tắt mô hình

1. Nhấp vào nút **Enable / disable models**. User cần activate billing để enable model, đối với user Prepaid cần nạp quota để enable model còn user Postpaid có thể enable model và sử dụng được ngay. Tham khảo [cách tính phí](cach-tinh-phi.md)<br>

<figure><img src="../../.gitbook/assets/image (779).png" alt=""><figcaption></figcaption></figure>

2. Lựa chọn mô hình: Một cửa sổ popup sẽ hiện ra. Tại đây, bạn có thể tìm kiếm và lọc mô hình theo Nhà cung cấp (Provider), Trạng thái (Status) hoặc Loại mô hình (Type).
3. Bật/tắt riêng lẻ hoặc hàng loạt mô hình. Bạn cũng có thể bật/tắt ngay trên thẻ model bằng switch ở góc phải.
4. Lưu (Save) các thay đổi.

<figure><img src="../../.gitbook/assets/image (16) (1) (2).png" alt=""><figcaption></figcaption></figure>

Để bắt đầu thử nghiệm và so sánh các mô hình trước khi tích hợp, bạn có thể sử dụng [Playground](playground.md)

<figure><img src="../../.gitbook/assets/image (1120).png" alt=""><figcaption></figcaption></figure>

### **Thử nghiệm với AI Platform Playground**

Trước khi tích hợp vào ứng dụng của bạn, hãy khám phá các khả năng của mô hình trong Playground:

* So sánh các mô hình khác nhau dựa trên độ trễ, độ chính xác và khả năng hỗ trợ.
* Gửi các yêu cầu thử nghiệm một cách tương tác và đánh giá kết quả đầu ra.
* Tinh chỉnh các tham số để tìm ra mô hình hoạt động tốt nhất cho trường hợp sử dụng cụ thể.

[**Xây dựng với API của AI Platform MaaS**](maas-api.md)

Sau khi thử nghiệm trong Playground, bạn có thể truy cập các mô hình thông qua AI Platform MaaS:

* Hỗ trợ cả yêu cầu đồng bộ và truyền phát (streaming) cho các ứng dụng thời gian thực.

### Gọi MaaS qua mạng riêng

Nếu request không được đi qua internet công cộng, tạo [Private Endpoint](features/private-endpoint.md) trên vNetwork cho VPC của bạn.

### Bảo mật và quyền riêng tư dữ liệu

* Dữ liệu được mã hóa trên kênh truyền bằng **TLS 1.2 trở lên**.
* Prompt và kết quả chỉ được xử lý trong bộ nhớ, không được GreenNode lưu lại hay dùng để huấn luyện model. Xem chi tiết tại [Dữ liệu, quyền riêng tư và bảo mật](du-lieu-quyen-rieng-tu-va-bao-mat.md).
