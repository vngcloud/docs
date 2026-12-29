---
description: "Model được bổ sung và ngừng cung cấp thế nào, bạn được báo trước bao lâu và cần làm gì để ứng dụng không gián đoạn."
---

# Vòng đời model

Trước khi ngừng một model hoặc phiên bản, GreenNode báo trước tối thiểu 30 ngày và giữ model cũ chạy song song với model thay thế, để bạn có thời gian kiểm thử rồi mới chuyển. Riêng model Third-party có thể ngừng sớm hơn nếu nhà cung cấp rút ngắn thời hạn.

{% hint style="warning" %}
GreenNode không tự động chuyển request sang model khác. Nếu ứng dụng vẫn gọi Model ID cũ sau ngày ngừng cung cấp, request sẽ trả về lỗi.
{% endhint %}

## Các giai đoạn của model

| Giai đoạn | Gọi API được | Ý nghĩa |
| --- | --- | --- |
| **Active** | Có | Model đang được cung cấp chính thức. Xem [Danh sách model](models/README.md). |
| **Deprecated** (sắp ngừng) | Có | Đã có thông báo ngừng cung cấp. Model vẫn hoạt động bình thường, đơn giá giữ nguyên và không có thêm tính năng mới. Trên Portal, model có nhãn **Deprecated** kèm ngày ngừng cung cấp. |
| **Retired** (đã ngừng) | Không | Model đã ngừng cung cấp, request trả về lỗi. Trên Portal, model có nhãn **Retired**. |

SLA được giữ nguyên đến ngày Retired, kể cả trong giai đoạn Deprecated. Phạm vi áp dụng cho model Self-host và Third-party theo [Cam kết chất lượng dịch vụ](https://greennode.ai/vi/terms-of-service/vietnam/service-level-agreement).

Khách hàng mới vẫn dùng được model Deprecated. Nếu bạn mới bắt đầu tích hợp, hãy chọn model thay thế được đề xuất để không phải chuyển đổi lại.

Các giai đoạn này áp dụng chung cho mọi khách hàng, khác với trạng thái `ENABLED` / `DISABLED` là việc bật hoặc tắt model trong tài khoản của bạn. Xem [Bật / tắt model](portal/enable-models.md#trang-thai-model).

## Bổ sung model và phiên bản mới

Mỗi model hoặc phiên bản được kiểm tra chất lượng, hiệu năng và độ ổn định trước khi lên [danh mục model](https://aiplatform.console.greennode.ai/models).

| Loại model | Thời gian lên danh mục |
| --- | --- |
| Self-host | Thường 2–3 tuần từ khi nhà phát triển phát hành open-weight |
| Third-party | Thường 5–7 ngày từ khi nhà phát triển công bố |

Thời gian thực tế phụ thuộc vào năng lực hạ tầng và lịch phát hành. Nếu phiên bản mới chưa cải tiến đáng kể, GreenNode có thể bỏ qua và chờ bản phát hành tiếp theo.

## Khi nào một phiên bản ngừng cung cấp

GreenNode duy trì hai phiên bản gần nhất của mỗi model ở giai đoạn Active. Một phiên bản có thể ngừng cung cấp khi:

* **Có phiên bản thứ ba:** phiên bản cũ nhất chuyển sang Deprecated và vẫn gọi được đến ngày Retired.
* **Nhà cung cấp Third-party ngừng phiên bản đó:** GreenNode theo lịch của nhà cung cấp, kể cả khi đây là một trong hai phiên bản gần nhất.

| | Self-host | Third-party |
| --- | --- | --- |
| Đơn vị vận hành | GreenNode, trên hạ tầng tại Việt Nam | Nhà cung cấp model |
| Bên quyết định lịch ngừng | GreenNode | Nhà cung cấp model |
| Thời hạn báo trước | Tối thiểu 30 ngày | 30 ngày. Nếu nhà cung cấp ngừng sớm hơn, GreenNode báo ngay khi nhận được thông tin |
| Dùng tiếp phiên bản cũ sau khi ngừng | Có thể triển khai riêng trên GPU | Theo chính sách của nhà cung cấp |

## Lịch thông báo

| Mốc thời gian | Điều gì xảy ra |
| --- | --- |
| Ngày thông báo | Phiên bản chuyển sang Deprecated. Bạn nhận email nêu ngày ngừng cung cấp và model thay thế được đề xuất. |
| Thời gian chuyển đổi | Phiên bản cũ và model thay thế cùng hoạt động. GreenNode gửi email nhắc trước ngày ngừng 15 ngày và vào ngày cuối cùng phiên bản cũ còn hoạt động. |
| Ngày ngừng cung cấp | Phiên bản cũ chuyển sang Retired. Request dùng Model ID cũ trả về lỗi. |

Email được gửi tới địa chỉ liên hệ của tài khoản, nên hãy giữ địa chỉ này luôn chính xác. Thông báo cũng có trên Console; khách hàng có hợp đồng được quản lý khách hàng phụ trách liên hệ thêm.

## Chuyển sang model thay thế

Hoàn tất các bước sau trước ngày Retired. Endpoint và API key giữ nguyên.

1. Rà soát các ứng dụng và API key đang gọi model sắp ngừng.
2. [Bật model thay thế](portal/enable-models.md) cho tài khoản. Nếu API key có policy, thêm model này vào [policy](../agent-base/protect-govern/rate-limit.md); nếu không, request sẽ bị từ chối với lỗi `403`.
3. Kiểm thử model thay thế với dữ liệu thực tế: chất lượng câu trả lời, định dạng output và tool calling nếu có. Kết quả có thể khác nhau, kể cả giữa hai phiên bản của cùng một model.
4. Đổi Model ID trong request sang model thay thế.
5. Theo dõi lượng token và chi phí tại [Usage & Cost](../usage-budget/xem-usage-cost.md) trong những ngày đầu.

Lịch sử hội thoại do ứng dụng của bạn quản lý không bị ảnh hưởng. Lịch sử sử dụng và hoá đơn của model đã ngừng vẫn tra cứu được trên Portal.

## Liên quan

| Tôi muốn… | Đi đến |
| --- | --- |
| Xem các model đang được cung cấp | [Danh sách model](models/README.md) |
| So sánh giá model cũ và model thay thế | [Bảng giá Model](bang-gia-model.md) |
| Tra mã lỗi khi gọi API | [Lỗi](api-reference/errors.md) |
| Cần hỗ trợ khi chuyển đổi | [Hỗ trợ & thuật ngữ](help/support.md) |
