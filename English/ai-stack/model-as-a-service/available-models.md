# Available Models

The MaaS API provides access to model families such as Qwen, DeepSeek, GLM, Kimi, MiniMax, Gemma and more. See the full list below.

{% hint style="info" %}
The model catalog below covers models self-hosted by GreenNode and third-party models under official contracts. See catalog changes in [Release Notes](../release-notes.md), the retirement policy in [Model lifecycle](model-lifecycle.md) and the billing rules in [Pricing](pricing.md).
{% endhint %}

### Rate limits

Each model has its own **Platform limit**, counted separately per model and shown on the model detail page of the portal. See [Rate limits](portal/rate-limits.md) for details and how to request more.

***

### Model list

The full model list (Model ID, context length, input, endpoints, reasoning) is kept up to date automatically in **[Model list](models/README.md)**.

Models are offered in one of two ways:

* **GreenNode self-host** — the model runs on GreenNode infrastructure.
* **Third-party** — the request is forwarded to the model vendor under an official contract.

Under the [SLA](sla.md), the commitment on Monthly Uptime Percentage applies to the availability of the Service for GreenNode Models; GreenNode does not commit to any SLA for Third-party Models. The list of available models and their classification are published and updated by GreenNode on the [Service Console](https://aiplatform.console.greennode.ai/models).

MaaS supports these model types: **Chat**, **Embedding**, **Rerank** and **OCR**. Chat models can be called through one or more API standards: **Chat Completions**, **Messages** (Anthropic) and **Responses** — see the `API compatibility` row on a Model detail page.
