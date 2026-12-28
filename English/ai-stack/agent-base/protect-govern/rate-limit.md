# Rate Limit

> Decide which models each API key can call and how much, so one application cannot use up the shared limit and cost stays under control.

---

## Overview

You control API keys with a **policy**: a list of models with Tokens and Requests limits for each one. A policy helps you:

| You want to... | How a policy helps |
|---|---|
| Keep production stable | Set low limits on test keys so they do not take up the shared limit of the account |
| Control cost | Let a key call only the models that fit your needs and budget |
| Reduce the risk of a leaked key | A leaked key can call only the models in its policy, within the limits you set |
| Keep data on GreenNode infrastructure | Create a policy with only Self-host models; keys using this policy cannot call Third-party models. See [Data, Privacy, and Security](../../model-as-a-service/data-privacy-and-security.md) |
| Manage many keys faster | Add one policy to many keys; edit it once and the change applies to all of them |

### API keys, policies and models

| Relationship | Rule |
|---|---|
| API key and policy (n:1) | Many API keys can share one policy. Each API key has at most 1 policy; adding a new one replaces the old one |
| Policy and model (n:n) | One policy contains many models. One model can be in many policies, with different limits |

```text
key-web ─────┐
key-mobile ──┴─→ policy production ──→ GLM-5.3, Gemma 4 31B-IT
key-test ──────→ policy testing ─────→ GLM-5.3
key-internal ──→ no policy ──────────→ every enabled model
```

| API key | Models it can call | Limit that applies |
|---|---|---|
| With a policy | Only the models in the policy; other models are blocked with `403` | The limit of that model in the policy |
| Without a policy | Every enabled model, including Third-party models | The Platform limit |

### Platform limit

The **Platform limit** is the maximum number of tokens and requests per minute GreenNode sets for each model. It differs from model to model and is shown when you view a model or create a policy. A policy limit can never go above it; if you need more, [request a higher limit](../../model-as-a-service/portal/rate-limits.md#request-a-higher-limit).

{% hint style="info" %}
Each key is counted separately against its policy, but the Platform limit is shared by all API keys of the account. For example, if a model has a Platform limit of 100 requests per minute and 3 keys each have a limit of 100 requests per minute, the 3 keys together can still send only 100 requests per minute.
{% endhint %}

---

## Prerequisites

- A GreenNode account with the Root or Admin role
- At least one model enabled in [GreenNode MaaS](https://aiplatform.console.greennode.ai/models)
- A PAYG API key if you want to add the policy right away (see [API keys](../../model-as-a-service/portal/api-keys.md)). Token Plan API keys follow the limit of the plan and cannot have a policy

---

## Create a policy

**Step 1:** Open [Protect & Govern → Rate limit](https://aiplatform.console.greennode.ai/protect-govern/rate-limit) and click **Create Rate limit policy**.

<figure><img src="../../../.gitbook/assets/Agentbase-image/ai-stack-rate-limit-create-policy.png" alt="Create a Rate limit policy"><figcaption><p>Demo image</p></figcaption></figure>

**Step 2:** Fill in the policy:

| Field | Example value | Notes |
|---|---|---|
| **Policy name** | `production` | 5–100 characters: lowercase letters, numbers and `-`; must not match another policy name |
| **Models** | `GLM-5.3`, `Gemma 4 31B-IT` | The models the API keys can call. Models not in the list are blocked |
| **Tokens** | `500,000` **per min** | Token limit of each model, up to the Platform limit |
| **Requests** | `50` **per min** | Request limit of each model, up to the Platform limit |
| **API keys** | `key-web` | Optional; you can add keys later |

**Step 3:** Select a period for each limit: minute, hour, day or month. A longer period fits when you want to cap total usage rather than call speed. The highest limit is converted from the Platform limit, for example with a model whose Platform limit is 100 requests per minute:

| Period | Conversion | Highest limit |
|---|---|---|
| Minute | × 1 | 100 |
| Hour | × 60 | 6,000 |
| Day | × 1,440 | 144,000 |
| Month | × 43,200 (30 days) | 4,320,000 |

**Step 4:** Check the summary of how many API keys will use the policy and how many will switch from another policy, then click **Create Rate limit policy**.

{% hint style="warning" %}
An API key with a policy can call only the models in that policy. Include every model your application uses before you add the key; otherwise requests to the missing models fail with `403`. Models you enable later must also be added to the policy.
{% endhint %}

---

## Add or change the policy of an API key

You can change which models an application can call without creating a new key or editing code.

**Step 1:** Open the **API Keys** page, click **⋮** in the **Action** column of the key and choose to add or change the policy. For several keys at once, select them and click the policy icon above the table.

<figure><img src="../../../.gitbook/assets/Agentbase-image/ai-stack-api-keys-change-policy.png" alt="Change the policy of an API key"><figcaption><p>Demo image</p></figcaption></figure>

**Step 2:** Select one of the following:

| Option | Result |
|---|---|
| A policy in the list | The key can call only the models in that policy. The policy in use is marked **Current** |
| **No policy** | Removes the policy. The key can call every enabled model at its Platform limit |
| **Create policy for this key** | Creates a new policy for this key |

**Step 3:** Click **Apply**.

---

## View the limits that apply

When an application gets `429`, check the limits of its key first to see whether to raise the policy limit or request a higher Platform limit.

- **By API key:** open the **API Keys** page → click the key name → **Rate limit** section
- **By model:** open the model detail page → **Protect & Govern** tab to see the Platform limit, the **Token limit** and **Request limit** of each key that can call the model, and the policies that include the model

The **Platform limit is lower** label means the Platform limit is below the policy limit. The Platform limit then applies.

---

## Edit a policy

1. On the **Rate limit** page, click **Edit** on the policy
2. Update the name, models, limits or API keys
3. Click **Save**

Changes apply to every API key using the policy. When you remove a model from the policy, those keys can no longer call it.

---

## Delete a policy

1. On the **Rate limit** page, select the policy
2. Click the trash icon above the table
3. Check the API keys using the policy in the **Delete policy** dialog, then click **Delete**

<figure><img src="../../../.gitbook/assets/Agentbase-image/ai-stack-rate-limit-delete-policy.png" alt="Confirm policy deletion"><figcaption><p>Demo image</p></figcaption></figure>

{% hint style="warning" %}
This cannot be undone. API keys that used the policy can then call every enabled model and are limited only by the Platform limit.
{% endhint %}

---

## Rate limits marked Legacy

Rate limits created the old way are marked **Legacy**. They still apply, but they can only be deleted, not edited. To set limits model by model, create a policy, add it to your API keys, then delete the **Legacy** limit.

---

## Result

Each API key can call only the models you allow, within the limits you set. When a request is rejected, the error code tells you what to do:

| Case | Error | What to do |
|---|---|---|
| Policy limit or Platform limit exceeded | `429` | Wait for the period to end, spread out requests, or raise the policy limit if it is still below the Platform limit |
| Calling a model that is not in the policy | `403` “model not allowed for this key” | Add the model to the policy, or use another API key |

| I want to next... | Go to |
|---|---|
| Request a higher Platform limit | [Request a higher limit](../../model-as-a-service/portal/rate-limits.md#request-a-higher-limit) |
| Read rate limit headers and errors when calling the API | [Rate limits & limits](../../model-as-a-service/api-reference/limits.md) |
| View usage and cost | [Usage & Budget](../../usage-budget/README.md) |
