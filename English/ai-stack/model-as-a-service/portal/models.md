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
| Badge `Third-party` / `Self-hosted` | Where the model runs. See [Self-host and third-party](enable-models.md#self-hosted-and-third-party). |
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
| Platform limit | Maximum requests and tokens per minute GreenNode sets for the model, shared by all API keys of the account. View only. See [Rate limits](rate-limits.md). |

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

### Usage tab

The **Usage** tab lets you check the usage, errors and cache efficiency of one model without leaving the page. Pick a time window from **Last 15m** to **1d**, and filter by **Agents** or **Model API Keys** (choosing one locks the other).

| Card | Meaning |
| --- | --- |
| Requests | Number of requests to the model. |
| Tokens | Total tokens, split into input (uncached), cache read and output. |
| Cache hit rate | Percentage of input tokens served from cache, with the token counts `X cache read of Y input`. Shows `—` when there is no input. |
| Errors | Number of failed requests. |

The **Cache hit rate** chart draws the model's line next to an **All models (same window)** line for comparison. The formula is the same as on the [Usage & Cost](../../usage-budget/view-usage-cost.md#cache-hit-rate) page. Click **Open in Usage & Cost** to look at a longer range, with the Provider and Model already selected.

### Protect & Govern tab

The **Protect & Govern** tab shows how the model is protected and limited, so you know which keys can call it and how much.

<figure><img src="../../../.gitbook/assets/Agentbase-image/ai-stack-model-detail-protect-govern.png" alt="Protect & Govern tab of Model detail"><figcaption><p>Demo image</p></figcaption></figure>

| Section | Meaning |
| --- | --- |
| Guardrail | The guardrail attached to the model. Click **Configure Guardrail** to set one up. See [Guardrail](../../ai-platform/guardrail/README.md). |
| Platform limit | Maximum tokens and requests per minute GreenNode sets for this model, shared by all API keys of the account. Click **Contact support** if you need more. |
| API keys | The API keys that can call this model, with the **Rate limit policy**, **Token limit** and **Request limit** of each key. Token Plan API keys show **Follows the plan limit**. |
| Policies with this model | The policies that include this model, with the models and API keys of each policy. Hover over a model to see its limits. Click **Add to Rate limit policy** to add this model to a policy. |

To change the limits of a key, see [Rate Limit](../../agent-base/protect-govern/rate-limit.md).

## Related

* [Enable / disable models](enable-models.md)
* [Model list](../models/README.md)
* [Models API](../api-reference/models.md)
