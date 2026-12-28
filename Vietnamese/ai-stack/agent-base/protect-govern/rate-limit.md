# Rate Limit

> Quyết định mỗi API key được gọi model nào và gọi bao nhiêu, để một ứng dụng không dùng hết hạn mức chung và chi phí luôn trong tầm kiểm soát.

---

## Tổng quan

Bạn kiểm soát API key bằng **policy**: danh sách model kèm limit Tokens và Requests cho từng model. Policy giúp bạn:

| Bạn muốn... | Policy giúp thế nào |
|---|---|
| Giữ ứng dụng production ổn định | Đặt limit thấp cho key thử nghiệm, để key này không chiếm hết hạn mức chung của tài khoản |
| Kiểm soát chi phí | Chỉ cho key gọi những model phù hợp với nhu cầu và ngân sách |
| Giảm rủi ro khi lộ key | Key bị lộ chỉ gọi được các model trong policy, trong mức limit đã đặt |
| Giữ dữ liệu trong hạ tầng GreenNode | Tạo policy chỉ gồm model Self-host; key dùng policy này không gọi được model Third-party. Xem [Dữ liệu, quyền riêng tư và bảo mật](../../model-as-a-service/du-lieu-quyen-rieng-tu-va-bao-mat.md) |
| Quản lý nhiều key nhanh hơn | Gắn một policy cho nhiều key; sửa một lần, áp dụng cho tất cả |

### API key, policy và model

| Quan hệ | Quy tắc |
|---|---|
| API key và policy (n:1) | Nhiều API key dùng chung được một policy. Mỗi API key có tối đa 1 policy; gắn policy mới sẽ thay policy cũ |
| Policy và model (n:n) | Một policy chứa nhiều model. Một model có thể nằm trong nhiều policy, với limit khác nhau |

```text
key-web ─────┐
key-mobile ──┴─→ policy production ──→ GLM-5.3, Gemma 4 31B-IT
key-test ──────→ policy testing ─────→ GLM-5.3
key-internal ──→ không có policy ────→ mọi model đã bật
```

| API key | Model gọi được | Limit áp dụng |
|---|---|---|
| Có policy | Chỉ các model trong policy; model khác bị chặn với lỗi `403` | Limit của model đó trong policy |
| Không có policy | Mọi model đã bật, gồm cả model Third-party | Platform limit |

### Platform limit

**Platform limit** là số token và request tối đa mỗi phút GreenNode đặt cho từng model. Mức này khác nhau tùy model và hiển thị khi bạn xem chi tiết model hoặc tạo policy. Limit trong policy không vượt được mức này; nếu cần cao hơn, hãy [đề nghị tăng giới hạn](../../model-as-a-service/portal/rate-limits.md#de-nghi-tang-gioi-han).

{% hint style="info" %}
Mỗi key được đếm riêng theo policy, nhưng Platform limit dùng chung cho mọi API key của tài khoản. Ví dụ một model có Platform limit 100 request mỗi phút và 3 key đều có limit 100 request mỗi phút: cả 3 key cộng lại vẫn chỉ gửi được 100 request mỗi phút.
{% endhint %}

---

## Điều kiện cần

- Tài khoản GreenNode với vai trò Root hoặc Admin
- Ít nhất một model đã bật trong [GreenNode MaaS](https://aiplatform.console.greennode.ai/models)
- API key loại PAYG nếu muốn gắn policy ngay (xem [API key](../../model-as-a-service/portal/api-keys.md)). API key của Token Plan theo limit của gói và không gắn được policy

---

## Tạo policy

**Bước 1:** Mở [Protect & Govern → Rate limit](https://aiplatform.console.greennode.ai/protect-govern/rate-limit) và nhấn **Create Rate limit policy**.

<figure><img src="../../../.gitbook/assets/Agentbase-image/ai-stack-rate-limit-create-policy.png" alt="Tạo Rate limit policy"><figcaption><p>Hình ảnh demo</p></figcaption></figure>

**Bước 2:** Điền thông tin policy:

| Trường | Giá trị ví dụ | Ghi chú |
|---|---|---|
| **Policy name** | `production` | 5–100 ký tự, gồm chữ thường, số và dấu `-`; không trùng tên policy khác |
| **Models** | `GLM-5.3`, `Gemma 4 31B-IT` | Các model mà API key được gọi. Model không có trong danh sách sẽ bị chặn |
| **Tokens** | `500,000` **per min** | Limit token của từng model, tối đa bằng Platform limit |
| **Requests** | `50` **per min** | Limit request của từng model, tối đa bằng Platform limit |
| **API keys** | `key-web` | Không bắt buộc; có thể gắn key sau |

**Bước 3:** Chọn chu kỳ cho từng limit: phút, giờ, ngày hoặc tháng. Chu kỳ dài phù hợp khi bạn muốn giới hạn tổng lượng dùng thay vì tốc độ gọi. Limit tối đa được quy đổi từ Platform limit, ví dụ với model có Platform limit 100 request mỗi phút:

| Chu kỳ | Cách quy đổi | Limit tối đa |
|---|---|---|
| Phút | × 1 | 100 |
| Giờ | × 60 | 6.000 |
| Ngày | × 1.440 | 144.000 |
| Tháng | × 43.200 (30 ngày) | 4.320.000 |

**Bước 4:** Kiểm tra dòng tóm tắt số API key sẽ dùng policy và số key chuyển từ policy khác, rồi nhấn **Create Rate limit policy**.

{% hint style="warning" %}
API key có policy chỉ gọi được các model trong policy. Hãy thêm đủ model mà ứng dụng đang dùng trước khi gắn key, nếu không request tới model còn thiếu sẽ lỗi `403`. Model bạn bật sau này cũng cần được thêm vào policy.
{% endhint %}

---

## Gắn hoặc đổi policy cho API key

Bạn có thể đổi quyền gọi model của một ứng dụng mà không cần tạo key mới hay sửa code.

**Bước 1:** Mở trang **API Keys**, nhấn **⋮** ở cột **Action** của key rồi chọn mục thêm hoặc đổi policy. Để gắn cho nhiều key cùng lúc, chọn các key rồi nhấn biểu tượng policy phía trên bảng.

<figure><img src="../../../.gitbook/assets/Agentbase-image/ai-stack-api-keys-change-policy.png" alt="Đổi policy của API key"><figcaption><p>Hình ảnh demo</p></figcaption></figure>

**Bước 2:** Chọn một trong các cách sau:

| Lựa chọn | Kết quả |
|---|---|
| Một policy trong danh sách | Key chỉ gọi được các model trong policy đó. Policy đang dùng có nhãn **Current** |
| **No policy** | Gỡ policy. Key gọi được mọi model đã bật, theo Platform limit |
| **Create policy for this key** | Tạo policy mới cho key này |

**Bước 3:** Nhấn **Apply**.

---

## Xem limit đang áp dụng

Khi ứng dụng gặp lỗi `429`, hãy xem limit của key trước để biết cần tăng limit trong policy hay đề nghị tăng Platform limit.

- **Theo API key:** mở trang **API Keys** → nhấn tên key → mục **Rate limit**
- **Theo model:** mở trang chi tiết model → tab **Protect & Govern**, xem Platform limit, **Token limit** và **Request limit** của từng key gọi được model đó, cùng các policy có chứa model

Nhãn **Platform limit is lower** cho biết Platform limit đang thấp hơn limit trong policy. Khi đó Platform limit được áp dụng.

---

## Chỉnh sửa policy

1. Tại trang **Rate limit**, nhấn **Edit** ở policy cần sửa
2. Cập nhật tên, model, limit hoặc API key
3. Nhấn **Save**

Thay đổi áp dụng cho mọi API key đang dùng policy. Khi bạn xóa một model khỏi policy, các key này không gọi được model đó nữa.

---

## Xóa policy

1. Tại trang **Rate limit**, chọn policy cần xóa
2. Nhấn biểu tượng thùng rác phía trên bảng
3. Kiểm tra danh sách API key đang dùng policy trong hộp **Delete policy**, rồi nhấn **Delete**

<figure><img src="../../../.gitbook/assets/Agentbase-image/ai-stack-rate-limit-delete-policy.png" alt="Xác nhận xóa policy"><figcaption><p>Hình ảnh demo</p></figcaption></figure>

{% hint style="warning" %}
Không thể hoàn tác thao tác này. Các API key đang dùng policy sẽ gọi được mọi model đã bật và chỉ còn chịu Platform limit.
{% endhint %}

---

## Rate limit có nhãn Legacy

Rate limit tạo theo cách cũ có nhãn **Legacy**. Các limit này vẫn có hiệu lực nhưng không sửa được, chỉ xóa được. Để đặt limit riêng cho từng model, hãy tạo policy mới, gắn vào API key, rồi xóa limit **Legacy**.

---

## Kết quả

Mỗi API key chỉ gọi được model bạn cho phép, trong mức limit bạn đặt. Khi request bị từ chối, mã lỗi cho biết cần làm gì:

| Trường hợp | Lỗi | Cách xử lý |
|---|---|---|
| Vượt limit trong policy hoặc Platform limit | `429` | Chờ hết chu kỳ, giãn request, hoặc tăng limit trong policy nếu còn thấp hơn Platform limit |
| Gọi model không có trong policy | `403` “model not allowed for this key” | Thêm model vào policy, hoặc dùng API key khác |

| Tôi muốn tiếp theo... | Đến |
|---|---|
| Đề nghị tăng Platform limit | [Đề nghị tăng giới hạn](../../model-as-a-service/portal/rate-limits.md#de-nghi-tang-gioi-han) |
| Đọc header và lỗi rate limit khi gọi API | [Giới hạn & rate limit](../../model-as-a-service/api-reference/limits.md) |
| Xem chi phí và lượng dùng | [Usage & Budget](../../usage-budget/README.md) |
