---
description: "API key định danh tài khoản của bạn trong mọi request MaaS. Bạn cần có key trước khi bật hoặc gọi bất kỳ model nào."
---

# API key

## Tạo API key

1. Đăng nhập [AI Platform](https://aiplatform.console.greennode.ai) và mở mục **API Keys**.
2. Bấm **Create an API key**.
3. Nhập **API Key Name**: 5–35 ký tự, chỉ gồm chữ thường (a-z), số (0-9) và dấu gạch ngang (`-`); không bắt đầu hoặc kết thúc bằng `-` và không trùng tên key đã có. Có thể chọn **Set as default** để đặt làm key mặc định.
4. Bấm **Create API key**. Key xuất hiện trong danh sách.

{% hint style="info" %}
**Giới hạn**

Mặc định mỗi tài khoản có tối đa 50 API key. Tạo thêm sẽ báo “API key limit exceeded”. Cần nhiều hơn, hãy [liên hệ hỗ trợ](../help/support.md). Mọi key của một tài khoản dùng chung danh sách model đã bật và chung Platform limit của từng model.
{% endhint %}

## Xem hoặc xoá key

| Thao tác | Cách làm |
| --- | --- |
| Xem / sao chép | Bấm ︙ ở cột **Action** → **View API Key**. |
| Xoá | Bấm ︙ → **Delete API Key** và xác nhận. Request dùng key đó sẽ lỗi 401. |

## Chọn model và limit cho key bằng policy

Gắn **policy** để key chỉ gọi được những model bạn cho phép, trong mức limit bạn đặt. Nhờ vậy, một ứng dụng không dùng hết hạn mức chung, và key bị lộ cũng gây ít thiệt hại hơn. Nhiều key dùng chung được một policy; mỗi key có tối đa 1 policy.

Cột **Rate limit policy** cho biết policy và các model của từng key. Key hiện **Platform limit** là key không có policy: gọi được mọi model đã bật, theo Platform limit.

| Thao tác | Cách làm |
| --- | --- |
| Gắn / đổi policy cho một key | Bấm ︙ ở cột **Action**, chọn mục thêm hoặc đổi policy, chọn policy → **Apply**. |
| Gắn policy cho nhiều key | Chọn các key, bấm biểu tượng policy phía trên bảng, chọn policy → **Apply**. |
| Gỡ policy | Mở hộp **Change policy**, chọn **No policy** → **Apply**. |
| Xem limit của key theo từng model | Bấm tên key → mục **Rate limit**. |

<figure><img src="../../../.gitbook/assets/Agentbase-image/ai-stack-api-keys-change-policy.png" alt="Đổi policy của API key"><figcaption><p>Hình ảnh demo</p></figcaption></figure>

Key của Token Plan theo limit của gói và không gắn được policy. Xem [Rate Limit](../../agent-base/protect-govern/rate-limit.md) để tạo policy.

## Gửi key trong request

| Header | Client thường dùng |
| --- | --- |
| `Authorization: Bearer <API_KEY>` | OpenAI SDK, curl |
| `x-api-key: <API_KEY>` | Anthropic SDK, Claude Code |

{% code title="shell" %}
```bash
export GREENNODE_API_KEY="<your API key>"

curl https://maas-llm-aiplatform-hcm.api.vngcloud.vn/v1/models \
  -H "Authorization: Bearer $GREENNODE_API_KEY"
```
{% endcode %}

## Lỗi liên quan đến key

Tất cả response dưới đây đều kèm header `x-ai-error-code: request_denied`.

| HTTP | Nội dung | Nguyên nhân và cách xử lý |
| --- | --- | --- |
| 401 | `{"error":{"message":"missing api key","code":"request_denied","type":"request_denied"}}` | Không gửi header chứa key. Thêm một trong các header ở trên. |
| 401 | `{"error":{"message":"unknown api key","code":"request_denied","type":"request_denied"}}` | Key sai hoặc đã bị xoá. Sao chép lại từ portal hoặc tạo key mới. |
| 403 | `{"error":{"message":"model not allowed for this key","code":"request_denied","type":"request_denied"}}` | Model chưa được bật cho tài khoản (xem [Bật / tắt model](enable-models.md)), hoặc key có policy không chứa model này. Thêm model vào [policy](../../agent-base/protect-govern/rate-limit.md#chinh-sua-policy) hoặc dùng key khác. |

## Xoay vòng key không gián đoạn

1. Tạo key mới. Đặt tên có ngày, ví dụ `backend-2026-11`, để dễ phân biệt.
2. Triển khai key mới cho ứng dụng và xác nhận request chạy được với key này.
3. Xoá key cũ. Request còn dùng key cũ sẽ lỗi `401` “unknown api key”.

Dùng mỗi ứng dụng hoặc môi trường một key, để khi xoay vòng hay thu hồi một key thì các key khác không bị ảnh hưởng. Các key cùng tài khoản dùng chung model đã bật, Platform limit và billing; dùng policy để giới hạn riêng từng key.

## Khi key bị lộ

1. Xoá key trên portal ngay. Đây là cách duy nhất để thu hồi key.
2. Tạo key thay thế và triển khai.
3. Mở **Usage & Budget → Usage & Cost** và kiểm tra mức dùng lạ trong khoảng thời gian key bị lộ.
4. Gỡ key khỏi nơi bị lộ (lịch sử repository, log, chat) và liên hệ hỗ trợ nếu thấy khoản phí bất thường.

## Giữ key an toàn

* Không đặt key trong code chạy trên trình duyệt hay mobile. Gọi MaaS từ backend.
* Lưu key trong biến môi trường hoặc secret manager, không lưu trong mã nguồn.
* Nếu key bị lộ, xoá key trên portal và tạo key mới.
* Không gửi key cho bộ phận hỗ trợ. Hãy gửi request ID.
