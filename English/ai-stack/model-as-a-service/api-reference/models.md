---
description: "Read the model catalog that your API key can use, with full OpenAI/OpenRouter-compatible metadata — context length, modality, pricing and supported parameters."
---

# Models

`GET /v1/models` returns the models your API key can use. `GET /v1/models/{id}` returns one model. The metadata follows the OpenAI/OpenRouter schema, so existing tools, SDKs and price-comparison scripts can read it without manually checking the docs.

## Endpoints

| Method | Path | Returns |
| --- | --- | --- |
| `GET` | `/v1/models` | The models your key can use |
| `GET` | `/v1/models/{id}` | One model; `id` has the form `vendor/model`, for example `z-ai/glm-5.3` |
| `HEAD` | `/v1/models/{id}` | `200` if the model exists, with no body |

Send the API key as on every other endpoint — see [Authentication](overview.md#authentication). The list only contains models your key can use: models that are not enabled, or that belong to an expired package / sub-key, do not appear.

## Query parameter

| Parameter | Value | Description |
| --- | --- | --- |
| `view` | `basic` | Each item only has the 6 fields of the legacy shape (`id`, `object`, `created`, `owned_by`…), without `pricing`, `architecture` or `supported_parameters`. Kept unchanged so existing code does not break. |

## Fields of a model

| Field | Type | Description |
| --- | --- | --- |
| `id` | string | Model ID in the form `vendor/model`; use it as the `model` value when calling the API. |
| `object` | string | Object type, always `model`. |
| `created` | integer | When the model was added to the catalog (Unix timestamp). |
| `description` | string | Model description. |
| `context_length` | integer | Maximum tokens for input + output. |
| `architecture.modality` | string | Data direction, for example `text->text`, `text+image->text`. |
| `architecture.tokenizer` | string | Tokenizer used to count tokens. |
| `pricing.prompt` | number | Price per input token, in credits. |
| `pricing.completion` | number | Price per output token, in credits. |
| `pricing.cache` | number | Price per cache token, in credits. |
| `supported_parameters` | array | Parameters the model accepts, for example `temperature`, `tools`, `reasoning_effort`. Always an array, never `null`. |
| `top_provider.max_completion_tokens` | integer | Maximum output tokens. |
| `top_provider.is_moderated` | boolean | Whether the model goes through content moderation. |
| `reasoning.mandatory` | boolean | `true` = the model always reasons; it cannot be turned off. |
| `reasoning.default_enabled` | boolean | `true` = the model reasons when you pass nothing. |
| `reasoning.default_effort` | string | Effort level applied when you pass nothing. |
| `reasoning.supported_efforts` | array | `reasoning_effort` levels the model accepts. |
| `per_request_limits` | object | Per-model request limits (for example RPM) so clients can throttle before hitting a 429. |

`pricing` is the price **per token**. To get the familiar unit **credits / 1,000,000 tokens**, multiply the value by `1,000,000`. `1 credit = 1 VND`.

## Examples

List models:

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

Get one model:

```bash
curl https://maas-llm-aiplatform-hcm.api.vngcloud.vn/v1/models/z-ai/glm-5.3 \
  -H "Authorization: Bearer $GREENNODE_API_KEY"
```

The response is a single model object (not wrapped in `data`), with the same schema as an item above.

{% hint style="info" %}
`GET /v1/models` is the source to build against. The [Model list](../models/README.md) page is a human-readable view of the same catalog.
{% endhint %}

## Errors

| HTTP | Code | When |
| --- | --- | --- |
| `401` | `invalid_api_key` | The API key is missing or invalid. |
| `404` | `model_not_found` | The `id` does not exist, or you do not have access to that model. |

A `401` on generation endpoints (`/v1/chat/completions`, `/v1/messages`, `/v1/responses`) uses `request_denied`; `/v1/models` uses `invalid_api_key`. See [Errors](errors.md).
