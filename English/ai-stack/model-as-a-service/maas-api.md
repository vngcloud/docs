# MaaS API

**MaaS** provides an **OpenAI- and Anthropic-compatible** API for calling models. You can integrate with the **Python / JavaScript SDK**, or directly from your **terminal with cURL**.

## 1. API Usage — three call styles

The Model detail page on the Portal has an **API Usage** tab with ready-to-run code for all three call styles in three languages:

| Call style | Endpoint | Use it for |
| --- | --- | --- |
| Chat | `POST /v1/chat/completions` | OpenAI SDK, most clients |
| Messages | `POST /v1/messages` | Anthropic SDK, Claude Code |
| Responses | `POST /v1/responses` | Newer OpenAI SDK, Codex CLI |

Each call style ships **cURL**, **Python** and **Node.js** samples; click **COPY**, replace the API key and run.

Per-endpoint details: [Chat Completions](api-reference/chat-completions.md) · [Messages](api-reference/messages.md) · [Responses](api-reference/responses.md). Base URL and authentication: [API overview](api-reference/overview.md). Model catalog: [Models API](api-reference/models.md).

***

## 2. OCR API

The OCR model (`greennode/idp`) accepts files and returns results asynchronously, so it uses its own set of endpoints and does not take `model` in the body. See [OCR API](api-reference/ocr.md) for headers, upload fields, polling and the result endpoints.
