---
description: "How models are added and retired, how much notice you get, and what to do to keep your application running."
---

# Model lifecycle

Before retiring a model or version, GreenNode gives you at least 30 days' notice and keeps the old model running alongside its replacement, so you can test before you switch. Third-party models may be retired sooner if the provider sets a shorter deadline.

{% hint style="warning" %}
GreenNode does not automatically redirect requests to another model. If your application still calls the old Model ID after the retirement date, the request returns an error.
{% endhint %}

## Model stages

| Stage | Callable via API | Meaning |
| --- | --- | --- |
| **Active** | Yes | The model is officially offered. See the [Model list](models/README.md). |
| **Deprecated** (retiring soon) | Yes | Retirement has been announced. The model keeps working as usual at the same price, but gets no new features. On the Portal, the model carries a **Deprecated** label with its retirement date. |
| **Retired** (no longer offered) | No | The model is no longer offered and requests return an error. On the Portal, the model carries a **Retired** label. |

The SLA stays in place until the Retired date, including during the Deprecated stage. Its scope for Self-host and Third-party models is defined in the [Service Level Agreement](https://greennode.ai/terms-of-service/vietnam/service-level-agreement).

New customers can still use a Deprecated model. If you are just starting to integrate, choose the suggested replacement so you do not have to migrate later.

These stages apply to all customers. They are separate from the `ENABLED` / `DISABLED` status, which shows whether a model is switched on in your account. See [Enable / disable models](portal/enable-models.md#model-status).

## Adding new models and versions

Each model or version is checked for quality, performance and stability before it joins the [model catalog](https://aiplatform.console.greennode.ai/models).

| Model type | Time to reach the catalog |
| --- | --- |
| Self-host | Usually 2–3 weeks after the developer's open-weight release |
| Third-party | Usually 5–7 days after the developer's announcement |

Actual timing depends on infrastructure capacity and release schedules. If a new version brings no significant improvement, GreenNode may skip it and wait for the next release.

## When a version is retired

GreenNode keeps the two most recent versions of each model in the Active stage. A version may be retired when:

* **A third version arrives:** the oldest version moves to Deprecated and stays callable until its Retired date.
* **The third-party provider retires it:** GreenNode follows the provider's schedule, even if the version is one of the two most recent.

| | Self-host | Third-party |
| --- | --- | --- |
| Operated by | GreenNode, on infrastructure in Vietnam | The model provider |
| Who sets the retirement schedule | GreenNode | The model provider |
| Notice period | At least 30 days | 30 days. If the provider retires the model sooner, GreenNode notifies you as soon as it is informed |
| Using the old version after retirement | Can be deployed separately on GPU | Subject to the provider's policy |

## Notification schedule

| Milestone | What happens |
| --- | --- |
| Announcement date | The version moves to Deprecated. You receive an email with the retirement date and the suggested replacement. |
| Transition period | The old version and its replacement both work. GreenNode sends reminder emails 15 days before retirement and on the old version's last day of operation. |
| Retirement date | The old version moves to Retired. Requests using the old Model ID return an error. |

Emails go to the contact address on your account, so keep it up to date. Notices also appear on the Console, and customers with a contract are contacted by their account manager.

## Switch to the replacement model

Complete these steps before the Retired date. Your endpoint and API keys stay the same.

1. Find the applications and API keys that call the retiring model.
2. [Enable the replacement model](portal/enable-models.md) for your account. If an API key has a policy, add the model to that [policy](../agent-base/protect-govern/rate-limit.md); otherwise requests are rejected with a `403` error.
3. Test the replacement with real data: answer quality, output format, and tool calling if you use it. Results can differ, even between two versions of the same model.
4. Change the Model ID in your requests to the replacement.
5. Monitor token usage and cost in [Usage & Cost](../usage-budget/view-usage-cost.md) for the first few days.

Conversation history managed by your application is not affected. Usage history and invoices for retired models remain available on the Portal.

## Related

| I want to… | Go to |
| --- | --- |
| See the models currently offered | [Model list](models/README.md) |
| Compare prices of the old and replacement models | [Model Pricing List](model-pricing-list.md) |
| Look up API error codes | [Errors](api-reference/errors.md) |
| Get help with the transition | [Support & glossary](help/support.md) |
