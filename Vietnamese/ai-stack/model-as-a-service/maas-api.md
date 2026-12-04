# MaaS API

**MaaS** cung cấp API **tương thích OpenAI và Anthropic** để gọi model. Bạn có thể tích hợp bằng **Python / JavaScript SDK**, hoặc trực tiếp qua **terminal với cURL**.

## 1. API Usage — ba kiểu gọi

Trang Model detail trên Portal có tab **API Usage** với code mẫu sẵn cho cả ba kiểu gọi và ba ngôn ngữ:

| Kiểu gọi | Endpoint | Dùng khi |
| --- | --- | --- |
| Chat | `POST /v1/chat/completions` | OpenAI SDK, hầu hết client |
| Messages | `POST /v1/messages` | Anthropic SDK, Claude Code |
| Responses | `POST /v1/responses` | OpenAI SDK mới, Codex CLI |

Mỗi kiểu có code mẫu **cURL**, **Python** và **Node.js**; bấm **COPY** rồi thay API key là chạy được.

Chi tiết từng endpoint: [Chat Completions](api-reference/chat-completions.md) · [Messages](api-reference/messages.md) · [Responses](api-reference/responses.md). Base URL và xác thực: [Tổng quan API](api-reference/overview.md). Danh mục model: [Models API](api-reference/models.md).

***

## 2. OCR API

Model OCR (`greennode/idp`) nhận file và trả kết quả bất đồng bộ nên dùng bộ endpoint riêng, không nhận `model` trong body. Xem [OCR API](api-reference/ocr.md) để biết header, trường upload, polling và các endpoint lấy kết quả.
