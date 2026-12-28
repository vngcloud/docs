---
description: "Mỗi model có Platform limit riêng cho request và token, hiển thị trên portal. Bạn có thể đặt giới hạn riêng cho từng API key bằng policy; mức cao hơn Platform limit được xét theo từng trường hợp."
---

# Rate limit

## Platform limit theo từng model

**Platform limit** là số request và token tối đa mỗi phút GreenNode đặt cho từng model. Mức này khác nhau tùy model, nên hãy xem trên portal trước khi lên kế hoạch lưu lượng:

| Bạn đang... | Xem Platform limit ở |
| --- | --- |
| Chọn hoặc tìm hiểu model | Trang chi tiết model → tab **Protect & Govern**. Xem [Models](models.md). |
| Đặt limit cho API key | Màn hình tạo policy. Xem [Rate Limit](../../agent-base/protect-govern/rate-limit.md). |
| Gọi API | Các header `x-ratelimit-*` trong response. Xem [Giới hạn & rate limit](../api-reference/limits.md). |

* Platform limit được tính theo tài khoản: mọi API key của tài khoản dùng chung một bộ đếm cho mỗi model. Tạo thêm API key không làm tăng giới hạn.
* Mỗi model có bộ đếm riêng: gọi model này không làm giảm hạn mức của model khác.
* Tài khoản đã được cấp mức cao hơn thì dùng mức đó.

## Giới hạn riêng cho từng API key

Để một ứng dụng không dùng hết Platform limit chung, hãy tạo **policy** và gắn vào API key. Policy gồm danh sách model, mỗi model có limit Requests và Tokens riêng theo phút, giờ, ngày hoặc tháng, không vượt Platform limit của model đó.

| | Platform limit | Policy |
| --- | --- | --- |
| Ai đặt | GreenNode | Bạn |
| Bộ đếm | Chung cho mọi API key của tài khoản, theo từng model | Riêng cho từng API key, theo từng model |
| Áp dụng cho | Mọi API key | API key được gắn policy |

API key có policy chỉ gọi được các model trong policy; gọi model khác trả `403`. API key không có policy gọi được mọi model đã bật, theo Platform limit. Nhiều API key dùng chung được một policy. Xem [Rate Limit](../../agent-base/protect-govern/rate-limit.md) để tạo và gắn policy.

## Khi chạm giới hạn

Request trả `429` kèm `x-ai-error-code: request_denied` và message nêu giới hạn bị vượt: Platform limit chung của tài khoản hoặc limit trong policy của key. Các header `x-ratelimit-*` trong response cho biết giới hạn nào đang áp dụng và còn bao nhiêu giây đến lúc reset. Xem [Giới hạn & rate limit](../api-reference/limits.md).

* Retry với exponential backoff và tuân theo `Retry-After`. Xem [Lỗi](../api-reference/errors.md).
* Dàn đều lưu lượng trong cả phút thay vì gửi dồn một lúc. Ví dụ với limit 60 request mỗi phút, hãy gửi mỗi giây một request.
* Giảm reasoning effort để mỗi lần gọi ngắn hơn, và gộp việc vào ít request hơn.

## Đề nghị tăng giới hạn

Cần mức cao hơn Platform limit của một model? [Liên hệ GreenNode](https://helpdesk.greennode.ai/portal/vi/newticket) để được xét vào whitelist. Ghi rõ tài khoản, model ID, mức RPM/TPM cần và lưu lượng dự kiến. Yêu cầu được xét theo từng trường hợp và phụ thuộc năng lực phục vụ của model.
