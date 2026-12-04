---
description: "The Models and Model detail pages: how to filter, sort, read a model card, pick a variant, and understand every field on the detail page."
---

# Models and Model detail pages

## Models page

Open [Models](https://aiplatform.console.greennode.ai/models). Your balance is shown at the top in **credits** (`1 credit = 1 VND`).

### Filters

The left sidebar has 5 filter groups; selecting several values in one group widens the result:

| Filter group | Values |
| --- | --- |
| **Context length** | Slider from `Any length` to `1M` — only models whose context fits the range are shown. |
| **Hosting mode** | `Third-party`, `Self-hosted` |
| **API compatibility** | `Chat`, `Embedding`, `Rerank`, `OCR`, `Responses`, `Messages` |
| **Input modality** | `Text`, `Image`, `Video` |
| **Provider** | Google, DeepSeek, GreenNode, Qwen, BAAI, Minimax, Z.ai, Kimi |

Use **Search models by name** to search by name, **Sort by** to order the list, and the Grid/List toggle to change the layout.

### Model card

| Element | Meaning |
| --- | --- |
| Badge `Third-party` / `Self-hosted` | Where the model runs. See [Self-host and third-party](enable-models.md#self-host-and-third-party). |
| Badge `ENABLED` / `DISABLED` | Whether the model is enabled for your account. |
| Switch | Enable / disable the model right on the card. |
| `1/2 ENABLED` + `2 variants` | The model has several variants; how many are enabled out of the total. |
| `by <Provider> · <date>` | Provider and release date. |
| Model type at the bottom | `CHAT`, `RERANK`… |

### Picking a variant

Models with several variants (for example self-host and third-party) show the variant badges and an `N variants` dropdown on the card:

* Click a variant badge directly on the card to open that variant's page.
* Click the `N variants` dropdown to open **Select a variant**, then choose the variant to view.

Each variant has its own enabled state and price.

## Model detail page

Click a model name to open its detail page. The top right has **Variants** (switch variant), **Disable model** and **Try Playground** (open the Playground with this model).

### Summary specs

| Spec | Meaning |
| --- | --- |
| API compatibility | API standards that can call the model: `Chat`, `Responses`, `Messages`. |
| Release date | When the model was added to MaaS. |
| Modalities | Input → output data types, for example `Text, Image → Text`. |
| Context length | Maximum tokens for input + output. |
| Max output | Maximum output tokens. |
| Default TPM / Default RPM | Default token and request limits per minute for the model. |

### Model information

| Item | Meaning |
| --- | --- |
| Hosting mode | `Self-hosted` or `Third-party`. |
| Provider | The company behind the model. |
| API compatibility | API standards plus compatibility notes (for example Claude Code support). |
| Pricing | Price in **credits / 1,000,000 tokens** for input, cache and output. `TBA` = not published yet. |
| Capabilities | `Reasoning`, `Tool Calling`, `Structured Output`, `Prompt Caching`, `Vision`. A grey `Not Supported` label means the model does not support it. |
| Self-hosted details | `Precision`, `Total parameters`, `Weights` with a **Model weights** link. Self-hosted models only. |

The **Best for** section suggests use cases that fit the model.

### API Usage

The **API Usage** tab ships ready-to-run code for `cURL`, `Python` and `Node.js` across all three call styles: `Chat` (`/v1/chat/completions`), `Messages` (`/v1/messages`) and `Responses` (`/v1/responses`). Click **COPY**, replace the API key and run.

## Related

* [Enable / disable models](enable-models.md)
* [Model list](../models/README.md)
* [Models API](../api-reference/models.md)
