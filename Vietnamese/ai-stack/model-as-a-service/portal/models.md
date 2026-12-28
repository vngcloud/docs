---
description: "Trang Models và Model detail: cách lọc, sắp xếp, đọc thẻ model, chọn biến thể và hiểu các thông số trên trang chi tiết."
---

# Trang Models và Model detail

## Trang Models

Mở [Models](https://aiplatform.console.greennode.ai/models). Số dư hiển thị ở góc trên theo **credit** (`1 credit = 1 VND`).

### Bộ lọc

Thanh bên trái có 5 nhóm lọc; chọn nhiều giá trị trong cùng nhóm để mở rộng kết quả:

| Nhóm lọc | Giá trị |
| --- | --- |
| **Context length** | Thanh kéo từ `Any length` đến `1M` — chỉ hiện model có ngữ cảnh trong khoảng đã chọn. |
| **Hosting mode** | `Third-party`, `Self-hosted` |
| **API compatibility** | `Chat`, `Embedding`, `Rerank`, `OCR`, `Responses`, `Messages` |
| **Input modality** | `Text`, `Image`, `Video` |
| **Provider** | Google, DeepSeek, GreenNode, Qwen, BAAI, Minimax, Z.ai, Kimi |

Dùng **Search models by name** để tìm theo tên, **Sort by** để sắp xếp danh sách, và nút Grid/List để đổi kiểu hiển thị.

### Thẻ model

| Thành phần | Ý nghĩa |
| --- | --- |
| Badge `Third-party` / `Self-hosted` | Nơi model chạy. Xem [Self-host và third-party](enable-models.md#self-host-va-third-party). |
| Badge `ENABLED` / `DISABLED` | Model đã bật hay chưa cho tài khoản. |
| Switch | Bật / tắt model ngay trên thẻ. |
| `1/2 ENABLED` + `2 variants` | Model có nhiều biến thể; số đã bật trên tổng số. |
| `by <Provider> · <ngày>` | Hãng và ngày release. |
| Tên loại ở cuối thẻ | `CHAT`, `RERANK`… |

### Chọn biến thể

Model có nhiều biến thể (ví dụ self-host và third-party) hiển thị badge biến thể và dropdown `N variants` trên thẻ:

* Bấm trực tiếp badge biến thể trên thẻ để mở đúng trang của biến thể đó.
* Bấm dropdown `N variants` để mở hộp **Select a variant**, rồi chọn biến thể muốn xem.

Mỗi biến thể có trạng thái bật/tắt và giá riêng.

## Trang Model detail

Bấm tên model để mở trang chi tiết. Góc phải có **Variants** (đổi biến thể), **Disable model** (tắt model) và **Try Playground** (mở Playground với model này).

### Thông số tóm tắt

| Thông số | Ý nghĩa |
| --- | --- |
| API compatibility | Các chuẩn API gọi được model: `Chat`, `Responses`, `Messages`. |
| Release date | Ngày model được đưa lên MaaS. |
| Modalities | Loại dữ liệu vào → ra, ví dụ `Text, Image → Text`. |
| Context length | Tổng token tối đa của input + output. |
| Max output | Số token output tối đa. |
| Platform limit | Số request và token tối đa mỗi phút GreenNode đặt cho model, dùng chung cho mọi API key của tài khoản. Chỉ xem, không sửa được. Xem [Rate limit](rate-limits.md). |

### Model information

| Mục | Ý nghĩa |
| --- | --- |
| Hosting mode | `Self-hosted` hoặc `Third-party`. |
| Provider | Hãng phát triển model. |
| API compatibility | Chuẩn API và ghi chú tương thích (ví dụ hỗ trợ Claude Code). |
| Pricing | Giá **credit / 1.000.000 token** cho input, cache và output. `TBA` = chưa công bố. |
| Capabilities | `Reasoning`, `Tool Calling`, `Structured Output`, `Prompt Caching`, `Vision`. Nhãn xám `Not Supported` = model không hỗ trợ. |
| Self-hosted details | `Precision`, `Total parameters`, `Weights` kèm link **Model weights**. Chỉ có với model self-host. |

Phần **Best for** gợi ý các use case phù hợp với model.

### API Usage

Tab **API Usage** có code mẫu sẵn cho `cURL`, `Python`, `Node.js` ở cả ba kiểu gọi `Chat` (`/v1/chat/completions`), `Messages` (`/v1/messages`) và `Responses` (`/v1/responses`). Bấm **COPY** để lấy đoạn code, thay API key là chạy được.

### Tab Usage

Tab **Usage** giúp bạn kiểm tra nhanh lượng dùng, lỗi và hiệu quả cache của một model mà không cần rời trang. Chọn cửa sổ thời gian từ **Last 15m** đến **1d**, và lọc theo **Agents** hoặc **Model API Keys** (chọn bên này thì bên kia bị khoá).

| Thẻ | Ý nghĩa |
| --- | --- |
| Requests | Số request tới model. |
| Tokens | Tổng token, tách thành input (uncached), cache read và output. |
| Cache hit rate | Phần trăm input token được phục vụ từ cache, kèm số token `X cache read of Y input`. Hiện `—` khi không có input. |
| Errors | Số request lỗi. |

Biểu đồ **Cache hit rate** vẽ đường của model cùng đường **All models (same window)** để so sánh. Cách tính giống trang [Usage & Cost](../../usage-budget/xem-usage-cost.md#cache-hit-rate). Bấm **Open in Usage & Cost** để xem range dài hơn, với Provider và Model đã chọn sẵn.

### Tab Protect & Govern

Tab **Protect & Govern** cho biết model đang được bảo vệ và giới hạn thế nào, để bạn biết key nào gọi được model này và được gọi bao nhiêu.

<figure><img src="../../../.gitbook/assets/Agentbase-image/ai-stack-model-detail-protect-govern.png" alt="Tab Protect & Govern của Model detail"><figcaption><p>Hình ảnh demo</p></figcaption></figure>

| Mục | Ý nghĩa |
| --- | --- |
| Guardrail | Guardrail đang gắn với model. Bấm **Configure Guardrail** để cấu hình. Xem [Guardrail](../../ai-platform/guardrail/README.md). |
| Platform limit | Số token và request tối đa mỗi phút GreenNode đặt cho riêng model này, dùng chung cho mọi API key của tài khoản. Bấm **Contact support** nếu cần mức cao hơn. |
| API keys | Các API key gọi được model này, kèm **Rate limit policy**, **Token limit** và **Request limit** của từng key. API key của Token Plan hiện **Follows the plan limit**. |
| Policies with this model | Các policy có chứa model này, kèm các model và API key của từng policy. Di chuột lên một model để xem limit. Bấm **Add to Rate limit policy** để thêm model này vào policy. |

Để đổi limit của một key, xem [Rate Limit](../../agent-base/protect-govern/rate-limit.md).

## Liên quan

* [Bật / tắt model](enable-models.md)
* [Danh sách model](../models/README.md)
* [Models API](../api-reference/models.md)
