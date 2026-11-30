---
description: >-
  GreenNode MaaS xử lý, lưu trữ và bảo vệ dữ liệu bạn gửi tới model như thế
  nào: dữ liệu nào được xử lý, dữ liệu nào được lưu, lưu bao lâu và ai có thể
  truy cập.
---

# Dữ liệu, quyền riêng tư và bảo mật

**GreenNode MaaS** giúp bạn dùng nhiều model AI qua một API mà không phải đánh đổi quyền kiểm soát dữ liệu: prompt và kết quả của bạn chỉ tồn tại trong bộ nhớ trong lúc xử lý request, không được GreenNode lưu lại hay dùng để huấn luyện model.

{% hint style="info" %}
Trang này áp dụng cho các request gọi model qua MaaS API, gồm cả endpoint **PAYG** (API key) và **Token Plan** (subscription key). Cách xử lý dữ liệu giống nhau cho cả hai hình thức thanh toán.
{% endhint %}

***

## Cam kết chính

| Cam kết | Ý nghĩa với bạn |
|---|---|
| Không lưu nội dung | Prompt, file/hình ảnh đính kèm và kết quả model trả về chỉ nằm trong bộ nhớ khi xử lý, xử lý xong là không còn. |
| Không dùng để huấn luyện model | Dữ liệu của bạn không được GreenNode dùng để huấn luyện hay cải thiện model. Với model third-party, việc sử dụng dữ liệu phụ thuộc chính sách của provider. |
| Không chia sẻ với khách hàng khác | Mỗi request được xử lý độc lập; nội dung không được lưu nên không có bản sao nào để khách hàng khác truy cập. |
| API key của bạn ở lại GreenNode | Key chỉ dùng để xác thực tại GreenNode, không được gửi tới provider third-party. |
| Mã hoá trên toàn bộ đường truyền | Mọi chặng truyền dữ liệu đều dùng HTTPS (TLS). |
| Chỉ lưu thông tin sử dụng | GreenNode chỉ lưu bạn đã gọi model nào, bao nhiêu token, lúc nào — để tính phí. |

***

## MaaS xử lý những dữ liệu nào

| Loại dữ liệu | Ví dụ | Dùng để |
|---|---|---|
| Nội dung request | Message, prompt, hình ảnh, văn bản cần Embedding / Rerank, tài liệu cần OCR | Gửi tới model để xử lý |
| Kết quả từ model | Câu trả lời Chat / Completion, vector Embedding, điểm Rerank, ảnh được sinh ra | Trả về ứng dụng của bạn |
| Thông tin xác thực | API key (PAYG), subscription key (Token Plan) | Xác thực request, kiểm tra hạn mức |
| Thông tin sử dụng | Tài khoản, model, số token input / cache / output, số ảnh, thời gian | Tính phí, hiển thị trên **Usage & Cost** |
| Cấu hình | Model đã bật, rate limit, cấu hình Guardrail | Áp dụng đúng thiết lập của bạn cho từng request |

***

## Dữ liệu đi qua MaaS như thế nào

Dữ liệu trong MaaS đi theo ba luồng tách biệt: **Thiết lập**, **Gọi model** và **Tính phí**. Chỉ luồng Gọi model chạm tới nội dung bạn gửi, và nội dung đó chỉ nằm trong bộ nhớ.

<figure><img src="../../.gitbook/assets/maas-data-privacy-flow.png" alt="Luồng dữ liệu GreenNode MaaS theo ba luồng thiết lập, gọi model và tính phí: nội dung chỉ nằm trong bộ nhớ, chỉ cấu hình và thông tin sử dụng được lưu"><figcaption><p>Luồng dữ liệu trong ranh giới dịch vụ GreenNode MaaS</p></figcaption></figure>

### Thiết lập

* Khi bạn bật model, tạo key, mua Token Plan hoặc cấu hình Guardrail trên Console, cấu hình được lưu trong kho cấu hình của GreenNode và giữ đến khi bạn xoá.
* MaaS giữ bản đệm của key và hạn mức để xác thực nhanh. Bản đệm được làm mới mỗi khi cấu hình của bạn thay đổi.
* Khi bạn bật Guardrail, GreenNode khởi tạo một Guardrail riêng cho cấu hình của bạn.

### Gọi model

1. Ứng dụng của bạn gửi request tới endpoint MaaS qua HTTPS.
2. MaaS xác thực key và kiểm tra hạn mức. Bước này chỉ dùng key và tên model, không đọc nội dung request.
3. Nếu bạn bật [Guardrail](../ai-platform/guardrail/README.md), nội dung được kiểm tra trong bộ nhớ rồi bỏ đi. Guardrail chỉ ghi lại kết quả kiểm tra (đạt / chặn), không ghi nội dung.
4. MaaS chuyển request tới model bạn gọi:
   * **Model GreenNode self-host** — model chạy trên hạ tầng của GreenNode tại Việt Nam, xử lý trong bộ nhớ và không ghi nội dung ra đĩa.
   * **Model third-party** — request được chuyển tiếp qua HTTPS tới provider dưới tài khoản doanh nghiệp của GreenNode, theo hợp đồng chính thức.
5. Kết quả được trả về ứng dụng của bạn và không được lưu lại.
6. MaaS ghi một bản ghi sử dụng (tài khoản, model, số token, thời gian). Nội dung request, kết quả và key được loại bỏ khỏi bản ghi trước khi ghi. Bản ghi này dùng để tính phí.

{% hint style="info" %}
Để biết một model là self-host hay third-party, xem cột **Loại Provider** trong [Các Model được cung cấp](cac-model-duoc-cung-cap.md).
{% endhint %}

### Tính phí

* Bản ghi sử dụng được truyền qua TLS tới hệ thống log tập trung và giữ 30 ngày.
* Hệ thống tính phí tạo dữ liệu tính phí từ bản ghi sử dụng và giữ 3 tháng. Đây là nguồn cho hoá đơn và trang **Usage & Cost**.

***

## So sánh model self-host và model third-party

| Tiêu chí | Model GreenNode self-host | Model third-party |
|---|---|---|
| Nơi model xử lý request | Hạ tầng GreenNode tại Việt Nam | Hạ tầng của provider, vị trí phụ thuộc chính sách của provider |
| GreenNode lưu nội dung | Không | Không |
| Nội dung được lưu tại nơi xử lý model | Không — xử lý trong bộ nhớ, không ghi ra đĩa | Phụ thuộc chính sách của provider |
| Dùng để huấn luyện model | Không | Phụ thuộc chính sách của provider |
| API key của bạn | Chỉ dùng tại GreenNode | Không được gửi tới provider |
| Phù hợp khi | Dữ liệu nhạy cảm, cần dữ liệu được xử lý tại Việt Nam | Cần năng lực của các model thương mại hàng đầu |

{% hint style="warning" %}
Nếu dữ liệu của bạn có yêu cầu xử lý trong lãnh thổ Việt Nam, hoặc không được phép rời khỏi hạ tầng của GreenNode, hãy chọn model có **Loại Provider** là **GreenNode self-host**.
{% endhint %}

***

## Dữ liệu nào được lưu và lưu trong bao lâu

| Dữ liệu | Có lưu không | Thời gian giữ |
|---|---|---|
| Nội dung request và kết quả — model self-host | Không | — |
| Nội dung request và kết quả — model third-party | GreenNode không lưu. Việc lưu trữ tại provider phụ thuộc chính sách của provider | Theo chính sách của provider |
| Thông tin sử dụng (tài khoản, model, số token, thời gian) | Có | Log: 30 ngày. Dữ liệu tính phí: 3 tháng |
| API key, hạn mức | Có | Đến khi bạn xoá key |
| Cấu hình Guardrail | Có | Đến khi bạn xoá cấu hình |
| Log vận hành hệ thống | Có, không chứa nội dung request | 7 ngày |

***

## GreenNode bảo vệ dữ liệu của bạn như thế nào

### Mã hoá trên đường truyền

Mọi chặng truyền dữ liệu đều được mã hoá bằng HTTPS (TLS): từ ứng dụng của bạn tới MaaS, từ MaaS tới model self-host, và từ MaaS tới provider third-party.

### Xác thực và kiểm soát truy cập

* Mỗi request phải mang API key (PAYG) hoặc subscription key (Token Plan) hợp lệ. Request không có key hợp lệ hoặc đã hết hạn mức bị từ chối trước khi tới model.
* Kết nối từ MaaS tới hạ tầng model self-host được xác thực và giới hạn, chỉ MaaS mới gọi được model.
* Với model third-party, GreenNode gọi provider bằng tài khoản doanh nghiệp của GreenNode. Key của bạn không rời khỏi GreenNode.

### Log không chứa nội dung

Nội dung request, kết quả model và key được loại bỏ trước khi MaaS ghi bất kỳ log nào. Log vận hành hệ thống chỉ chứa thông tin kỹ thuật phục vụ giám sát, không chứa nội dung bạn gửi.

### Model không lưu trạng thái

Model self-host không giữ lại lịch sử hội thoại giữa các request. Nếu cần ngữ cảnh hội thoại, ứng dụng của bạn gửi lại lịch sử trong mỗi request. Với các model hỗ trợ prompt caching (token cache trên hoá đơn), phần ngữ cảnh lặp lại chỉ được giữ tạm trong bộ nhớ để tăng tốc và giảm chi phí, không ghi ra đĩa.

### Guardrail

[Guardrail](../ai-platform/guardrail/README.md) giúp bạn chặn nội dung độc hại và che dữ liệu nhạy cảm (email, số điện thoại, số thẻ…) trước khi request tới model. Guardrail cũng tuân theo nguyên tắc không lưu nội dung: nội dung được kiểm tra trong bộ nhớ, chỉ kết quả kiểm tra được ghi lại. Bật **Sensitive information** là cách nên dùng nếu ứng dụng của bạn có thể gửi dữ liệu cá nhân tới model third-party.

***

## Câu hỏi thường gặp

### GreenNode có dùng prompt của tôi để huấn luyện model không?

Không. GreenNode không dùng nội dung bạn gửi để huấn luyện hay cải thiện model. Với model third-party, việc sử dụng dữ liệu phụ thuộc chính sách của provider; nếu cần cam kết này cho mọi request, hãy chọn model self-host.

### Nhân viên GreenNode có xem được prompt của tôi không?

Không. Nội dung request và kết quả không được lưu, nên không có bản sao nào để xem. GreenNode chỉ có thông tin sử dụng (model, số token, thời gian) để tính phí và hỗ trợ bạn.

### Tôi muốn xoá dữ liệu của mình thì làm thế nào?

Nội dung request và kết quả không được lưu nên không cần xoá. API key và cấu hình Guardrail bạn tự xoá trên console. Thông tin sử dụng được giữ theo thời hạn ở bảng trên để phục vụ tính phí và đối soát.

### Dữ liệu của tôi có rời khỏi Việt Nam không?

Với model self-host: không, request được xử lý trên hạ tầng GreenNode tại Việt Nam. Với model third-party: phụ thuộc vị trí hạ tầng và chính sách của provider.

### Khi gặp lỗi, GreenNode có cần nội dung request để điều tra không?

GreenNode không có nội dung request của bạn. Khi cần hỗ trợ, hãy cung cấp thời điểm gọi, model và mã lỗi; nếu cần tái hiện lỗi, bạn chủ động gửi mẫu request đã lược bỏ dữ liệu nhạy cảm.

***

## Liên hệ và báo cáo sự cố

Để yêu cầu thêm thông tin về xử lý dữ liệu hoặc báo cáo vấn đề bảo mật, liên hệ [support@greennode.ai](mailto:support@greennode.ai), hotline **19001549** hoặc [Trung tâm hỗ trợ](https://helpdesk.greennode.ai/portal/vi/home). Khi báo cáo, hãy nêu model, thời điểm gọi và mô tả vấn đề.

***

## Bắt đầu

| Tôi muốn... | Đi đến |
|---|---|
| Biết model nào là self-host, model nào là third-party | [Các Model được cung cấp](cac-model-duoc-cung-cap.md) |
| Che dữ liệu nhạy cảm trước khi gửi tới model | [Guardrail](../ai-platform/guardrail/README.md) |
| Bắt đầu gọi model qua API | [MaaS API](maas-api.md) |
| Hiểu cách tính phí theo token | [Cách tính phí](cach-tinh-phi.md) |
| Xem mức tiêu thụ của tài khoản | [Xem Usage & Cost](../usage-budget/xem-usage-cost.md) |
| Xem cam kết uptime | [Cam kết SLA](cam-ket-sla.md) |
