---
description: >-
  Detailed per-model pricing on GreenNode MaaS — Input, Output, and Cache unit
  prices per 1,000,000 tokens (or per image for image generation models).
---

# Model Pricing List

{% hint style="info" %}
Current pricing for models on GreenNode MaaS. Catalog and price changes are recorded in [Release Notes](../release-notes.md).
{% endhint %}

### 1. Token-based Models

Unit: **credits / 1,000,000 tokens** (`1 credit = 1 VND`). See how the pricing formula is applied in [Pricing](pricing.md).

Self-host models run on GreenNode infrastructure; Third-party models are operated by the model provider. Some models are offered both ways, each with its own price. See [Self-hosted and third-party](portal/enable-models.md#self-hosted-and-third-party).

| Model                    | Hosting     |  Input |  Output | Cache |
| ------------------------ | ----------- | -----: | ------: | ----: |
| GLM-5.3                  | Self-host   | 37,100 | 116,600 | 6,890 |
| GLM-5.3 Flash            | Self-host   |  4,253 |  14,178 |   851 |
| DeepSeek V4.1 Flash 1017 | Self-host   |  7,950 |  31,800 |   159 |
| Qwen 3.8 27B             | Self-host   | 13,250 |  79,500 | 2,650 |
| Gemma 4 31B-IT           | Self-host   |  5,671 |  14,178 | 2,552 |
| GLM-5.3 Flash            | Third-party |  4,253 |  14,178 |   851 |
| GLM-5.2                  | Third-party | 39,697 | 124,762 | 5,387 |
| DeepSeek V4.1 Flash      | Third-party |  8,507 |  34,026 |   170 |
| DeepSeek V4 Pro          | Third-party | 54,442 | 108,883 | 5,387 |
| Qwen 3.8 Max             | Third-party | 56,710 | 170,130 | 7,089 |
| Qwen 3.8 Flash           | Third-party |  4,253 |  13,327 |   454 |
| Qwen 3.7 Plus            | Third-party | 11,342 |  45,368 | 2,268 |
| Qwen 3.6 Plus            | Third-party | 14,178 |  85,065 | 1,722 |
| Qwen 3.6 Flash           | Third-party |  7,089 |  42,533 |   532 |
| Kimi K2.7 Code           | Third-party | 26,937 | 113,420 | 5,387 |
| Kimi K2.6                | Third-party | 26,937 | 113,420 | 4,537 |
| MiniMax M3               | Third-party |  8,506 |  34,026 | 1,701 |

### 2. Embedding, Rerank & OCR Models

| Model               | Hosting   |             Input |            Output |
| ------------------- | --------- | ----------------: | ----------------: |
| BGE-M3              | Self-host |             2,836 |                 — |
| BGE Reranker v2 m3  | Self-host |               265 |                 — |
| Qwen 3 Embedding 8B | Self-host |             2,650 |                 — |
| Qwen 3 Reranker 8B  | Self-host |             2,650 |                 — |
| GreenNode IDP       | Self-host | Not yet announced | Not yet announced |

{% hint style="info" %}
**Not yet announced**: no official price yet; it will be updated once announced.
{% endhint %}
