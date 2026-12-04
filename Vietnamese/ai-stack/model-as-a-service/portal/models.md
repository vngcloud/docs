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
| Default TPM / Default RPM | Giới hạn token và request mặc định mỗi phút cho model. |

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

## Liên quan

* [Bật / tắt model](enable-models.md)
* [Danh sách model](../models/README.md)
* [Models API](../api-reference/models.md)
