---
description: "Lấy danh mục model mà API key dùng được, kèm metadata đầy đủ theo chuẩn OpenAI/OpenRouter — context length, modality, giá và tham số hỗ trợ."
---

# Models

`GET /v1/models` trả danh sách model mà API key của bạn dùng được. `GET /v1/models/{id}` trả chi tiết một model. Metadata theo chuẩn OpenAI/OpenRouter nên tool, SDK và script so sánh giá đọc được ngay, không phải tra docs thủ công.

## Endpoint

| Method | Path | Trả về |
| --- | --- | --- |
| `GET` | `/v1/models` | Danh sách model key dùng được |
| `GET` | `/v1/models/{id}` | Một model; `id` dạng `vendor/model`, ví dụ `z-ai/glm-5.3` |
| `HEAD` | `/v1/models/{id}` | `200` nếu model tồn tại, không có body |

Gửi API key như mọi endpoint khác — xem [Xác thực](overview.md#xac-thuc). Danh sách chỉ gồm model key dùng được: model chưa bật, hoặc thuộc gói / sub-key đã hết hạn, không xuất hiện.

## Query parameter

| Tham số | Giá trị | Mô tả |
| --- | --- | --- |
| `view` | `basic` | Mỗi item chỉ gồm 6 field của shape cũ (`id`, `object`, `created`, `owned_by`…), không có `pricing`, `architecture`, `supported_parameters`. Giữ nguyên để code cũ không phải sửa. |

## Field của một model

| Field | Kiểu | Mô tả |
| --- | --- | --- |
| `id` | string | Model ID dạng `vendor/model`; dùng làm giá trị `model` khi gọi API. |
| `object` | string | Loại object, luôn là `model`. |
| `created` | integer | Thời điểm model vào catalog (Unix timestamp). |
| `description` | string | Mô tả model. |
| `context_length` | integer | Tổng token tối đa của input + output. |
| `architecture.modality` | string | Chiều dữ liệu, ví dụ `text->text`, `text+image->text`. |
| `architecture.tokenizer` | string | Tokenizer dùng để đếm token. |
| `pricing.prompt` | number | Giá mỗi input token, đơn vị credit. |
| `pricing.completion` | number | Giá mỗi output token, đơn vị credit. |
| `pricing.cache` | number | Giá mỗi cache token, đơn vị credit. |
| `supported_parameters` | array | Tham số model nhận, ví dụ `temperature`, `tools`, `reasoning_effort`. Luôn là mảng, không `null`. |
| `top_provider.max_completion_tokens` | integer | Output token tối đa. |
| `top_provider.is_moderated` | boolean | Model có qua lớp kiểm duyệt nội dung hay không. |
| `reasoning.mandatory` | boolean | `true` = luôn suy luận, không tắt được. |
| `reasoning.default_enabled` | boolean | `true` = suy luận khi không truyền gì. |
| `reasoning.default_effort` | string | Mức effort áp dụng khi không truyền. |
| `reasoning.supported_efforts` | array | Các mức `reasoning_effort` model nhận. |
| `per_request_limits` | object | Giới hạn request của model (ví dụ RPM) để client tự điều tiết trước khi gặp 429. |

`pricing` là giá **mỗi token**. Để ra đơn vị quen thuộc **credit / 1.000.000 token**, nhân giá trị với `1.000.000`. `1 credit = 1 VND`.

## Ví dụ

Danh sách model:

```bash
curl https://maas-llm-aiplatform-hcm.api.vngcloud.vn/v1/models \
  -H "Authorization: Bearer $GREENNODE_API_KEY"
```

```json
{
  "object": "list",
  "data": [
    {
      "id": "z-ai/glm-5.3",
      "object": "model",
      "created": 1751328000,
      "description": "GLM-5.3 is Z.ai's open-weight flagship model ...",
      "context_length": 1000000,
      "architecture": { "modality": "text->text", "tokenizer": "glm" },
      "pricing": { "prompt": 0.0000371, "completion": 0.0001166, "cache": 0.00000689 },
      "supported_parameters": ["temperature", "tools", "reasoning_effort"],
      "top_provider": { "max_completion_tokens": 131072, "is_moderated": false },
      "reasoning": {
        "mandatory": true,
        "default_enabled": true,
        "default_effort": "max",
        "supported_efforts": ["minimal", "low", "medium", "high", "xhigh", "max"]
      }
    }
  ]
}
```

Chi tiết một model:

```bash
curl https://maas-llm-aiplatform-hcm.api.vngcloud.vn/v1/models/z-ai/glm-5.3 \
  -H "Authorization: Bearer $GREENNODE_API_KEY"
```

Response là một object model (không bọc trong `data`), cùng schema với item ở trên.

{% hint style="info" %}
`GET /v1/models` là nguồn dữ liệu nên dùng khi build tool. Trang [Danh sách model](../models/README.md) trên docs là bản đọc được của cùng danh mục đó.
{% endhint %}

## Lỗi

| HTTP | Code | Khi nào |
| --- | --- | --- |
| `401` | `invalid_api_key` | Thiếu API key hoặc key không hợp lệ. |
| `404` | `model_not_found` | `id` không tồn tại hoặc bạn không có quyền dùng model đó. |

`401` trên các endpoint sinh nội dung (`/v1/chat/completions`, `/v1/messages`, `/v1/responses`) dùng mã `request_denied`; `/v1/models` dùng `invalid_api_key`. Xem [Lỗi](errors.md).
