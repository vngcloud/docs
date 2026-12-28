---
description: "Each model has its own Platform limit for requests and tokens, shown on the portal. You can set a separate limit for each API key with a policy; anything above the Platform limit is granted case by case."
---

# Rate limits

## Platform limit of each model

The **Platform limit** is the maximum number of requests and tokens per minute GreenNode sets for each model. It differs from model to model, so check it on the portal before you plan traffic:

| You are... | Where to see the Platform limit |
| --- | --- |
| Choosing or exploring a model | Model detail page → **Protect & Govern** tab. See [Models](models.md). |
| Setting limits for an API key | The policy creation screen. See [Rate Limit](../../agent-base/protect-govern/rate-limit.md). |
| Calling the API | The `x-ratelimit-*` headers of the response. See [Rate limits & limits](../api-reference/limits.md). |

* The Platform limit is counted per account: all API keys of the account share one counter for each model. Creating more API keys does not raise the limit.
* Each model has its own counter: calling one model does not consume the quota of another.
* An account that has been granted a higher limit uses that limit instead.

## Limits for each API key

To keep one application from using up the shared Platform limit, create a **policy** and add it to an API key. A policy is a list of models, each with its own Requests and Tokens limits per minute, hour, day or month, up to the Platform limit of that model.

| | Platform limit | Policy |
| --- | --- | --- |
| Set by | GreenNode | You |
| Counter | Shared by all API keys of the account, per model | Separate for each API key, per model |
| Applies to | Every API key | API keys that have the policy |

An API key with a policy can call only the models in that policy; calling any other model returns `403`. An API key without a policy can call every enabled model at its Platform limit. Many API keys can share one policy. See [Rate Limit](../../agent-base/protect-govern/rate-limit.md) to create and add policies.

## When you hit a limit

The request returns `429` with `x-ai-error-code: request_denied` and a message naming the limit: the shared Platform limit of the account or the limit in the key's policy. The `x-ratelimit-*` response headers show which limit applied and how many seconds remain until it resets. See [Rate limits & limits](../api-reference/limits.md).

* Retry with exponential backoff and honour `Retry-After`. See [Errors](../api-reference/errors.md).
* Spread traffic over the whole minute instead of sending it in bursts. For example, with a limit of 60 requests per minute, send one request per second.
* Lower the reasoning effort to shorten each call, and batch work into fewer requests.

## Request a higher limit

Need more than the Platform limit of a model? [Contact GreenNode](https://helpdesk.greennode.ai/portal/en/newticket) to be considered for the whitelist. Include your account, the model IDs, the RPM/TPM you need and the expected traffic. Requests are reviewed case by case and depend on the capacity of the model.
