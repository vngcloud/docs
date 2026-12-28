---
description: "An API key identifies your account on every MaaS request. You need one before you can enable or call any model."
---

# API keys

## Create an API key

1. Sign in to [AI Platform](https://aiplatform.console.greennode.ai) and open **API Keys**.
2. Click **Create an API key**.
3. Enter an **API Key Name**: 5–35 characters, lowercase letters (a-z), digits (0-9) and hyphens (`-`) only; it must not start or end with a hyphen and must not match an existing key name. Optionally tick **Set as default** to make it the default key.
4. Click **Create API key**. The key appears in the list.

{% hint style="info" %}
**Limit**

By default each account can have up to 50 API keys. Creating more returns “API key limit exceeded”. If you need more, [contact support](../help/support.md). All keys of an account share the same enabled models and the same Platform limit on each model.
{% endhint %}

## View or delete a key

| Action | Steps |
| --- | --- |
| View / copy | Click ︙ in the **Action** column → **View API Key**. |
| Delete | Click ︙ → **Delete API Key** and confirm. Requests using that key start failing with 401. |

## Choose models and limits for a key with a policy

Add a **policy** so a key can call only the models you allow, within the limits you set. One application then cannot use up the shared limit, and a leaked key does less damage. Many keys can share one policy; each key has at most 1 policy.

The **Rate limit policy** column shows the policy and models of each key. A key that shows **Platform limit** has no policy: it can call every enabled model at its Platform limit.

| Action | Steps |
| --- | --- |
| Add / change the policy of one key | Click ︙ in the **Action** column, choose to add or change the policy, select a policy → **Apply**. |
| Add a policy to several keys | Select the keys, click the policy icon above the table, select a policy → **Apply**. |
| Remove the policy | Open the **Change policy** dialog, select **No policy** → **Apply**. |
| See the limits of a key for each model | Click the key name → **Rate limit** section. |

<figure><img src="../../../.gitbook/assets/Agentbase-image/ai-stack-api-keys-change-policy.png" alt="Change the policy of an API key"><figcaption><p>Demo image</p></figcaption></figure>

Token Plan keys follow the limit of the plan and cannot have a policy. See [Rate Limit](../../agent-base/protect-govern/rate-limit.md) to create a policy.

## Send the key

| Header | Typical client |
| --- | --- |
| `Authorization: Bearer <API_KEY>` | OpenAI SDK, curl |
| `x-api-key: <API_KEY>` | Anthropic SDK, Claude Code |

{% code title="shell" %}
```bash
export GREENNODE_API_KEY="<your API key>"

curl https://maas-llm-aiplatform-hcm.api.vngcloud.vn/v1/models \
  -H "Authorization: Bearer $GREENNODE_API_KEY"
```
{% endcode %}

## Key errors

Every response below carries the header `x-ai-error-code: request_denied`.

| HTTP | Body | Cause and fix |
| --- | --- | --- |
| 401 | `{"error":{"message":"missing api key","code":"request_denied","type":"request_denied"}}` | No key header was sent. Add one of the headers above. |
| 401 | `{"error":{"message":"unknown api key","code":"request_denied","type":"request_denied"}}` | The key is wrong or was deleted. Copy it again from the portal or create a new one. |
| 403 | `{"error":{"message":"model not allowed for this key","code":"request_denied","type":"request_denied"}}` | The model is not enabled for your account (see [Enable / disable models](enable-models.md)), or the key has a policy that does not include this model. Add the model to the [policy](../../agent-base/protect-govern/rate-limit.md#edit-a-policy) or use another key. |

## Rotate a key without downtime

1. Create a new key. Give it a dated name such as `backend-2026-11` so you can tell keys apart.
2. Deploy the new key to your application and confirm requests succeed with it.
3. Delete the old key. Requests still using it fail with `401` “unknown api key”.

Use one key per application or environment, so that rotating or revoking one does not affect the others. Keys of one account share enabled models, the Platform limit and billing; use a policy to limit each key separately.

## If a key is exposed

1. Delete the key on the portal right away. This is the only way to revoke it.
2. Create a replacement key and deploy it.
3. Open **Usage & Budget → Usage & Cost** and check for usage you do not recognise in the period the key was exposed.
4. Remove the key from wherever it leaked (repository history, logs, chat) and contact support if you see unexpected charges.

## Keep keys safe

* Never put a key in browser or mobile code. Call MaaS from your backend.
* Store keys in environment variables or a secret manager, not in source code.
* If a key leaks, delete it in the portal and create a new one.
* Never send your key to support. Send the request ID instead.
