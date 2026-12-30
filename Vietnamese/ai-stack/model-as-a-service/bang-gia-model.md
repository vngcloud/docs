---
description: >-
  Bảng giá chi tiết theo từng model trên GreenNode MaaS — đơn giá Input,
  Output, Cache tính theo 1.000.000 token (hoặc theo ảnh đối với model tạo ảnh).
---

# Bảng giá Model

{% hint style="info" %}
Bảng giá hiện hành của các model trên GreenNode MaaS. Các lần thay đổi danh mục và giá được ghi tại [Release Notes](../release-notes.md).
{% endhint %}

### 1. Model tính theo Token

Đơn vị: **credit / 1.000.000 token** (`1 credit = 1 VND`). Xem cách áp dụng công thức tính phí tại [Cách tính phí](cach-tinh-phi.md).

Model Self-host chạy trên hạ tầng GreenNode, model Third-party do nhà cung cấp model vận hành. Một số model có cả hai hình thức, mỗi hình thức có đơn giá riêng. Xem [Self-host và third-party](portal/enable-models.md#self-host-va-third-party).

| Model                    | Hình thức   |  Input |  Output | Cache |
| ------------------------ | ----------- | -----: | ------: | ----: |
| GLM-5.3                  | Self-host   | 37.100 | 116.600 | 6.890 |
| GLM-5.3 Flash            | Self-host   |  4.253 |  14.178 |   851 |
| DeepSeek V4.1 Flash 1017 | Self-host   |  7.950 |  31.800 |   159 |
| Qwen 3.8 27B             | Self-host   | 13.250 |  79.500 | 2.650 |
| Gemma 4 31B-IT           | Self-host   |  5.671 |  14.178 | 2.552 |
| GLM-5.3 Flash            | Third-party |  4.253 |  14.178 |   851 |
| GLM-5.2                  | Third-party | 39.697 | 124.762 | 5.387 |
| DeepSeek V4.1 Flash      | Third-party |  8.507 |  34.026 |   170 |
| DeepSeek V4 Pro          | Third-party | 54.442 | 108.883 | 5.387 |
| Qwen 3.8 Max             | Third-party | 56.710 | 170.130 | 7.089 |
| Qwen 3.8 Flash           | Third-party |  4.253 |  13.327 |   454 |
| Qwen 3.7 Plus            | Third-party | 11.342 |  45.368 | 2.268 |
| Qwen 3.6 Plus            | Third-party | 14.178 |  85.065 | 1.722 |
| Qwen 3.6 Flash           | Third-party |  7.089 |  42.533 |   532 |
| Kimi K2.7 Code           | Third-party | 26.937 | 113.420 | 5.387 |
| Kimi K2.6                | Third-party | 26.937 | 113.420 | 4.537 |
| MiniMax M3               | Third-party |  8.506 |  34.026 | 1.701 |

### 2. Model Embedding, Rerank & OCR

| Model               | Hình thức |        Input |       Output |
| ------------------- | --------- | -----------: | -----------: |
| BGE-M3              | Self-host |        2.836 |            — |
| BGE Reranker v2 m3  | Self-host |          265 |            — |
| Qwen 3 Embedding 8B | Self-host |        2.650 |            — |
| Qwen 3 Reranker 8B  | Self-host |        2.650 |            — |
| GreenNode IDP       | Self-host | Chưa công bố | Chưa công bố |

{% hint style="info" %}
**Chưa công bố**: model chưa có giá chính thức; giá sẽ được cập nhật khi công bố.
{% endhint %}
