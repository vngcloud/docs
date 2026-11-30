---
description: >-
  How GreenNode MaaS processes, stores, and protects the data you send to
  models: what is processed, what is stored, for how long, and who can access
  it.
---

# Data, Privacy, and Security

**GreenNode MaaS** lets you use many AI models through a single API without giving up control of your data: your prompts and outputs exist only in memory while a request is processed, and are not stored or used by GreenNode to train models.

{% hint style="info" %}
This page applies to requests that call models through the MaaS API, on both the **PAYG** endpoint (API key) and the **Token Plan** endpoint (subscription key). Data handling is the same for both payment options.
{% endhint %}

***

## Key commitments

| Commitment | What it means for you |
|---|---|
| Content is not stored | Prompts, attached files/images, and model outputs live only in memory during processing and are gone once the request completes. |
| Not used to train models | GreenNode does not use your data to train or improve models. For third-party models, data use depends on the provider's policy. |
| Not shared with other customers | Each request is processed independently; content is not stored, so there is no copy for other customers to access. |
| Your API key stays with GreenNode | Your key is used only for authentication at GreenNode and is never sent to third-party providers. |
| Encrypted end to end in transit | Every network hop uses HTTPS (TLS). |
| Only usage information is stored | GreenNode stores only which model you called, how many tokens, and when — for billing. |

***

## What data MaaS processes

| Data type | Examples | Used to |
|---|---|---|
| Request content | Messages, prompts, images, text for Embedding / Rerank, documents for OCR | Send to the model for processing |
| Model output | Chat / Completion responses, Embedding vectors, Rerank scores, generated images | Return to your application |
| Credentials | API key (PAYG), subscription key (Token Plan) | Authenticate requests and check quota |
| Usage information | Account, model, input / cache / output token counts, image count, time | Billing and the **Usage & Cost** page |
| Configuration | Enabled models, rate limits, Guardrail configuration | Apply your settings to every request |

***

## How data flows through MaaS

Data in MaaS moves through three separate flows: **Setup**, **Model calls**, and **Billing**. Only the Model calls flow touches the content you send, and that content stays in memory only.

<figure><img src="../../.gitbook/assets/maas-data-privacy-flow.png" alt="GreenNode MaaS data flow across setup, model calls and billing: content stays in memory only; only configuration and usage information are stored"><figcaption><p>Data flow within the GreenNode MaaS service boundary</p></figcaption></figure>

### Setup

* When you enable models, create keys, buy a Token Plan, or configure Guardrail in the Console, the configuration is saved in GreenNode's configuration store and kept until you delete it.
* MaaS keeps a cache of keys and quotas for fast authentication. The cache is refreshed whenever your configuration changes.
* When you enable Guardrail, GreenNode provisions a dedicated Guardrail for your configuration.

### Model calls

1. Your application sends a request to the MaaS endpoint over HTTPS.
2. MaaS authenticates the key and checks your quota. This step uses only the key and the model name; it does not read the request content.
3. If you enable [Guardrail](../ai-platform/guardrail/README.md), the content is checked in memory and then discarded. Guardrail records only the check result (pass / block), never the content.
4. MaaS routes the request to the model you called:
   * **GreenNode self-hosted model** — the model runs on GreenNode infrastructure in Vietnam, processes in memory, and never writes content to disk.
   * **Third-party model** — the request is forwarded over HTTPS to the provider under GreenNode's enterprise account, under an official contract.
5. The result is returned to your application and is not stored.
6. MaaS writes a usage record (account, model, token count, time). Request content, output, and keys are removed before the record is written. This record is used for billing.

{% hint style="info" %}
To check whether a model is self-hosted or third-party, see the **Provider Type** column in [Available Models](available-models.md).
{% endhint %}

### Billing

* Usage records are sent over TLS to the central log system and kept for 30 days.
* The billing system creates billing data from usage records and keeps it for 3 months. This is the source for your invoices and the **Usage & Cost** page.

***

## Self-hosted vs third-party models

| Criteria | GreenNode self-hosted model | Third-party model |
|---|---|---|
| Where the model processes the request | GreenNode infrastructure in Vietnam | The provider's infrastructure; location depends on the provider's policy |
| GreenNode stores content | No | No |
| Content stored where the model runs | No — processed in memory, never written to disk | Depends on the provider's policy |
| Used to train models | No | Depends on the provider's policy |
| Your API key | Used only at GreenNode | Never sent to the provider |
| Best for | Sensitive data, or data that must be processed in Vietnam | Access to leading commercial models |

{% hint style="warning" %}
If your data must be processed within Vietnam, or must not leave GreenNode infrastructure, choose a model whose **Provider Type** is **GreenNode self-host**.
{% endhint %}

***

## What is stored and for how long

| Data | Stored? | Retention |
|---|---|---|
| Request content and output — self-hosted models | No | — |
| Request content and output — third-party models | Not stored by GreenNode. Storage at the provider depends on the provider's policy | Per the provider's policy |
| Usage information (account, model, token count, time) | Yes | Logs: 30 days. Billing data: 3 months |
| API keys, quotas | Yes | Until you delete the key |
| Guardrail configuration | Yes | Until you delete the configuration |
| System operations logs | Yes, without request content | 7 days |

***

## How GreenNode protects your data

### Encryption in transit

Every network hop is encrypted with HTTPS (TLS): from your application to MaaS, from MaaS to self-hosted models, and from MaaS to third-party providers.

### Authentication and access control

* Every request must carry a valid API key (PAYG) or subscription key (Token Plan). Requests without a valid key, or over quota, are rejected before reaching any model.
* Connections from MaaS to the self-hosted model infrastructure are authenticated and restricted, so only MaaS can call the models.
* For third-party models, GreenNode calls the provider with GreenNode's enterprise account. Your key never leaves GreenNode.

### Logs contain no content

Request content, model output, and keys are removed before MaaS writes any log. System operations logs contain only technical information for monitoring, never the content you send.

### Stateless models

Self-hosted models do not keep conversation history between requests. If you need conversational context, your application resends the history with each request. For models that support prompt caching (cache tokens on your bill), repeated context is held temporarily in memory only to speed up processing and reduce cost, and is never written to disk.

### Guardrail

[Guardrail](../ai-platform/guardrail/README.md) blocks harmful content and masks sensitive data (emails, phone numbers, card numbers, etc.) before a request reaches the model. Guardrail follows the same no-content-storage principle: content is checked in memory and only the check result is recorded. Enabling **Sensitive information** is recommended if your application may send personal data to third-party models.

***

## FAQ

### Does GreenNode use my prompts to train models?

No. GreenNode does not use the content you send to train or improve models. For third-party models, data use depends on the provider's policy; if you need this guarantee for every request, choose a self-hosted model.

### Can GreenNode staff see my prompts?

No. Request content and output are not stored, so there is no copy to view. GreenNode has only usage information (model, token count, time) for billing and support.

### How do I delete my data?

Request content and output are not stored, so there is nothing to delete. You can delete API keys and Guardrail configurations yourself in the console. Usage information is retained for the periods in the table above for billing and reconciliation.

### Does my data leave Vietnam?

For self-hosted models: no, requests are processed on GreenNode infrastructure in Vietnam. For third-party models: it depends on the provider's infrastructure location and policy.

### When something goes wrong, does GreenNode need my request content to investigate?

GreenNode does not have your request content. When you need support, provide the call time, the model, and the error code; if the issue needs to be reproduced, you can choose to share a sample request with sensitive data removed.

***

## Contact and incident reporting

To request more information about data handling or to report a security issue, contact [support@greennode.ai](mailto:support@greennode.ai), hotline **19001549**, or the [Help Center](https://helpdesk.greennode.ai/portal/vi/home). In your report, include the model, the call time, and a description of the issue.

***

## Getting Started

| I want to... | Go to |
|---|---|
| Find out which models are self-hosted and which are third-party | [Available Models](available-models.md) |
| Mask sensitive data before it reaches the model | [Guardrail](../ai-platform/guardrail/README.md) |
| Start calling models through the API | [MaaS API](maas-api.md) |
| Understand token-based billing | [Pricing](pricing.md) |
| View my account's usage | [View Usage & Cost](../usage-budget/view-usage-cost.md) |
| Review uptime commitments | [SLA](sla.md) |
