# View Usage & Cost

> Guide for Root, Admin, Viewer and Member to track requests, errors, tokens and spend of models (MaaS) and agents (Runtime) on the **Usage & Cost** dashboard.

---

## Prerequisites

- Signed in with role **Root**, **Admin**, **Viewer** or **Member**

---

## Open Usage & Cost

1. Go to **AI Platform Console** → sidebar → **Usage & Budget** → **Usage & Cost**
2. The dashboard opens on the **Usage** tab; the default range is **Past 1 month**, timezone **GMT+7**

<figure><img src="../../.gitbook/assets/Agentbase-image/ai-stack-usage-cost-usage-tab.png" alt="Usage & Cost — Usage tab"><figcaption><p>Demo image</p></figcaption></figure>

---

## Select a Time Range

The range applies to **every widget on both tabs**. The top bar shows the selected preset, the resolved interval and the timezone **GMT+7**.

| Preset group | Presets |
|---|---|
| **Rolling** | Last 15 minutes · Last 1 hour · Last 6 hours · Last 24 hours · Last 7 days · Last 30 days · Last 90 days |
| **Calendar** | Today · Yesterday · This week · This month · Last month |
| **Custom** | Enter a From date and To date; validates To ≥ From and To ≤ now |

Display rules:

| Rule | Detail |
|---|---|
| Retention (Usage tab) | Usage data is kept for **90 days** — presets or dates beyond 90 days are disabled |
| Resolution (Cost tab) | Cost is aggregated **hourly** — ranges shorter than 1 hour are disabled |
| Chart bucket | Picked automatically by range: ≤ 1 hour → 1 minute · ≤ 6 hours → 5 minutes · ≤ 2 days → 1 hour · ≤ 90 days → 1 day |
| **Data as of** | The latest usage/cost record already aggregated into the source; requests after this moment are not shown yet |

Click the refresh icon to reload the numbers.

---

## Apply Filters

Click **Filter** to open the filter panel. Filters apply to both the **Usage** and the **Cost** tab.

| Filter | Selection type | Description |
|---|---|---|
| **Provider** | Multi-select | Filter by model provider (OpenAI, Google, Anthropic, Z.ai, DeepSeek, ...) |
| **Model** | Multi-select, depends on Provider | Choosing providers narrows the Model list to their models; a model no longer under the selected providers is dropped. The label reads **All** by default and **n / total** only when you select a subset |
| **Agent** | Single select, searchable | Includes the pinned **No agent** entry — requests not tied to any AgentBase agent (direct calls or your own app) |
| **API key** | Single select, searchable | **Disabled** or deleted keys stay listed while they have usage in the range |

Combining filters:

- **Agent** and **API key** are mutually exclusive: selecting one disables the other dropdown with the tooltip "Agent and API key can't be combined". The system doesn't know which key an agent uses, so it never infers one from the other.
- **Provider** and **Model** combine with both Agent and API key.
- Selecting an **Agent** hides the **API keys** table (Usage tab) and **Cost by API key** (Cost tab) with a note. Selecting an **API key** hides the **Agents** table and **Cost by agent**, and excludes Runtime cost.
- Click **Clear filters** to drop every filter and go back to the **All** scope.

---

## Usage Tab — Requests, Errors and Tokens

### 6 KPI cards

| Card | How it is calculated |
|---|---|
| **Total Requests** | Every request in the range, including failed ones. The denominator of every ratio |
| **Success Rate** | Succeeded ÷ Total Requests. Succeeded = HTTP 1xx–3xx; status 0 (no response) counts as failed |
| **Tokens Consumed** | Input (uncached) + Cache read + Output, succeeded requests only; the subline shows the average tokens per succeeded request |
| **Active Agents** | Number of agents with at least one request in the range — **No agent** is not counted |
| **Client-side Errors** | (Rate limited + Access denied + Bad request) ÷ Total Requests — orange, caused on your side |
| **Server-side Errors** | (Provider / gateway error + No response) ÷ Total Requests — red, caused by MaaS or the provider |

### Requests over time

Stacked column chart over time; the bucket is picked automatically by range; switch **Daily** / **Hourly** to change the resolution. Switch the view:

| Mode | Segments |
|---|---|
| **Outcome** | Succeeded · Client-side Errors · Server-side Errors |
| **Error group** | Rate limited · Access denied · Bad request · Provider / gateway error · No response |

Hover a column to see the timestamp, the requests per segment and the total.

### Token breakdown

The large **Cache hit rate** figure shows the percentage of input tokens served from cache. Below it are a proportion bar and a **Type · Tokens · % tokens · Cost share (est.)** table with 3 token types:

- **Input (uncached)** — input tokens that did not hit the cache
- **Cache read** — tokens read from cache; a separate line, **not** part of Input. The subline shows `cache hit rate X% of input`
- **Output** — generated tokens

The last row is the total and matches the **Tokens Consumed** card. The footer shows how many tokens went through a **Token Plan** and notes the gap between % tokens and % cost.

### Cache hit rate

Cache hit rate tells you whether prompt caching is working, why costs differ between models and which model's prompts to optimize first. The same formula applies to the Token breakdown, each point on the chart and each model:

```text
Cache hit rate (%) = Cache read ÷ (Input (uncached) + Cache read) × 100
```

- Tokens are summed over the whole range before dividing; daily percentages are not averaged. For example, day A has 100 input tokens with 90 from cache and day B has 900 input tokens with 90 from cache: the cache hit rate is 180 ÷ 1,000 = 18%
- Output tokens and tokens written to the cache (cache write) are not counted
- A range without input tokens shows **—**; a range with input but no cache hits shows **0.0%**

Switch the view:

| Mode | Content |
|---|---|
| **Over time** | Line chart where each point is the cache hit rate of one bucket. Buckets without input are left blank. Hover to see the cache hit rate and the number of input tokens |
| **By model** | **Model · Input tokens · Cache read · Cache hit rate** table; the provider name is below the model name |

The lines on the **Over time** chart depend on the filters:

| Filter | Lines shown |
|---|---|
| No Provider or Model filter | **All models** and the 4 models with the most input tokens |
| **Provider** filtered | The selected provider and up to 10 of its models with the most input tokens |
| **Model** filtered | The selected model, with **All models** as a baseline |

The **By model** table shows which models make good use of the cache and which still spend on repeated input:

<figure><img src="../../.gitbook/assets/Agentbase-image/ai-stack-usage-cost-cache-hit-by-model.png" alt="Cache hit rate by model table"><figcaption><p>Demo image</p></figcaption></figure>

The table shows the first 10 models; click **View all N models** to see the rest. Sort by **Input volume** (default) or **Lowest hit rate first** to find the models to optimize first. The **All models** row at the bottom matches the Token breakdown figure and carries a **✓ Σ = KPI** chip.

{% hint style="info" %}
Buckets with few requests often make the cache hit rate swing widely. Check the input tokens in the tooltip before drawing a conclusion. To raise the rate, see [Prompt caching](../model-as-a-service/features/prompt-caching.md).
{% endhint %}

### Errors by group

The table splits failed requests into non-overlapping groups by HTTP status; Σ groups = Failed requests = Total Requests − Succeeded.

| Group | HTTP status | Handled by | Meaning | What to do |
|---|---|---|---|---|
| **Rate limited** | 429 | Your side | A rate limit was exceeded — the GreenNode Platform limit or the limit in the API key's policy | Spread requests or lower concurrency; raise the limit in the [policy](../agent-base/protect-govern/rate-limit.md) if it is still below the Platform limit; ask support to raise the Platform limit |
| **Access denied** | 401 · 403 · 404 | Your side | API key invalid, expired, disabled or without access to the model (the model is not enabled or not in the key's policy); includes requests blocked by your guardrail | Check the API key and its model access |
| **Bad request** | 400 · 422 · 404 | Your side | Request is invalid: context length exceeded, wrong parameter, unknown model | Fix the request payload |
| **Provider / gateway error** | 500 · 501 · 502 · 503 · 504 | MaaS side | The upstream provider or gateway returned a server error | Retry with backoff — MaaS is monitoring |
| **No response** | 499 | MaaS side | Connection closed before any response | Retry; raise the client timeout |

Table columns: **Group · HTTP status · Side · Requests · % of requests · % of failed · Meaning • what to do**.

- Click a row to expand it: the per-status breakdown (e.g. **Bad request** → 400 / 404 / 413 / 422) or the failing models (**Error requests by model**) with the requests per model.
- When requests were blocked by your own guardrail policy, the table adds a **GUARDRAIL_BLOCKED** row (400 · 403, Your side). Those requests are also counted in **Access denied**.
- The total row shows **Failed requests (Σ 5 groups)**, the totals per side (Your side / MaaS side) and the number of succeeded requests.

<figure><img src="../../.gitbook/assets/Agentbase-image/ai-stack-usage-cost-errors-by-group.png" alt="Errors by group"><figcaption><p>Demo image</p></figcaption></figure>

### Usage by Agent

Usage and cost per agent, sorted by **Total cost** descending by default; click a column header to change the sort.

| Column | Description |
|---|---|
| **Agent** | Agent name. The **No agent (direct API)** row = requests made directly or from your own app, not through an AgentBase agent |
| **Requests** | Requests in the range |
| **Tokens** | Total tokens consumed |
| **Errors client / server** | Client-side errors (orange) / Server-side errors (red) |
| **MaaS cost** | Cost of model calls (VND) |
| **Runtime cost** | Agent compute cost (VND); shows **—** for the **No agent** row or when Runtime is excluded |
| **Total cost** | MaaS cost + Runtime cost |
| **Last request** | Timestamp of the agent's most recent request |

The **No agent** row sits at the bottom (italic, muted) and is included in the **Total** row. An agent that only incurred Runtime cost in the range still appears with **Requests = 0** and **Tokens = 0**.

### Usage by API Key

A table parallel to Agents, with the same structure minus the Runtime column, because Runtime is not attached to an API key:

**API Key** (with an **Active** / **Disabled** badge) · **Requests** · **Tokens** · **Errors client / server** · **MaaS cost** · **Last request**

<figure><img src="../../.gitbook/assets/Agentbase-image/ai-stack-usage-cost-usage-by-agent-apikey.png" alt="Usage by Agent and Usage by API Key"><figcaption><p>Demo image</p></figcaption></figure>

---

## Cost Tab — Spend and Budget

<figure><img src="../../.gitbook/assets/Agentbase-image/ai-stack-usage-cost-cost-tab.png" alt="Usage & Cost — Cost tab"><figcaption><p>Demo image</p></figcaption></figure>

### 3 KPI cards

| Card | Description |
|---|---|
| **Total cost** | MaaS cost + Runtime cost in the selected range and filters; the subline shows **MaaS X + Runtime Y** |
| **Budget used** | % of the current billing cycle's cost against the monthly budget — **not** driven by the range or filters |
| **Top cost driver** | The most expensive model, its % of Total cost and the matching VND amount |

{% hint style="info" %}
**Runtime** belongs to an agent, not to a provider, model or API key. It is counted only while **Provider**, **Model** and **API key** are all **All**. When you filter any of the three, the card shows `Runtime —` and Total cost = MaaS cost; every breakdown table still sums to the same Total. Filtering an **Agent** keeps that agent's Runtime.
{% endhint %}

### Budget used states

| State | What it shows |
|---|---|
| No budget set | **Not set** + a **Set budget** button |
| No spending limit | **Unlimited**; states the VND used and "No spending limit" |
| Below 80% | Green; states the 80% alert threshold and the 100% lock threshold |
| 80–99% | Orange; states "Services lock at 100%", the VND left and the estimated time to reach 100% |
| 100% and above | Red; states "Budget reached — services locked": every MaaS request is blocked and agent runtimes are shut down, plus an **Increase budget** button |

### Budget banner

| Usage level | Banner |
|---|---|
| Below 80% | Not shown |
| 80–99% | Yellow banner, **Usage tab only** (the Cost tab already has the Budget used card) |
| 100% and above | Red banner on **both tabs** because the account is locked |

The banner uses the real percentage and amount from the budget, with a **View Budget & Alert** link.

### Cost over time

This chart shows which day cost went up and which provider or model caused it, without comparing tables. Columns are stacked over time, with Runtime as a separate series. Switch **Daily** / **Hourly** to change the resolution; Σ every bucket = Total cost.

Switch **By provider** / **By model** to change how cost is split. The chart and the table below it change together; the range, filters and Total cost stay the same:

| Mode | Chart | Table below |
|---|---|---|
| **By provider** (default) | Stacked by provider | **Provider · Models · Cost · % of total** |
| **By model** | The 10 most expensive models, with the rest grouped as **Other models (n)** | **Model · Provider · Cost · % of total** |

In **By model** view:

- With 10 models or fewer, each model is its own series and there is no **Other models**
- Click **View all N models** to list every model in the table; the chart keeps the **Other models (n)** group
- Models that received requests but incurred no cost are not shown
- Two variants with the same name are told apart by the **(Self-hosted)** and **(Third-party)** suffixes

### Cost by provider

A proportion bar plus a **Provider · Tokens · Cost (VND) · % of total** table. A **Runtime (compute)** row is added so Σ = Total cost.

### Cost by agent

**Agent · (MaaS/Runtime mini bar) · MaaS · Runtime · Total (VND) · %**, sorted by Total descending. A **No agent (direct API)** row is included with Runtime = **—**. Cost that cannot be attributed to any agent shows as an **Unattributed** row instead of leaving a gap.

### Cost by API key

**API key · (mini bar) · Tokens · MaaS cost (VND) · %**. When no API key, Provider or Model is filtered, the table adds a **Runtime (compute) — not attributed to an API key** row so Σ = Total cost; with a filter that row is hidden and Total = MaaS cost.

### Cost per model

**Model · Provider · Tokens · Cost (VND) · % of total · Cost / 1M tokens**, sorted by cost descending.

- **Cost / 1M tokens** = MaaS cost ÷ (tokens ÷ 1,000,000), Runtime excluded — use it to compare models
- **% of total** is computed against Total cost, not against Σ model; Runtime is a separate row

<figure><img src="../../.gitbook/assets/Agentbase-image/ai-stack-usage-cost-cost-breakdown.png" alt="Cost breakdown by provider, agent and API key"><figcaption><p>Demo image</p></figcaption></figure>

### Reconciling Σ = Total

Every breakdown table carries a reconciliation chip:

| Chip | Meaning |
|---|---|
| **✓ Σ = Total cost** | The table sums exactly to Total cost |
| **⚠ gap X VND** | The table is off by X VND — recheck the filters or contact support |

Every amount is an integer VND; sums are computed on raw values and rounded only for display, so a displayed Σ may differ by **±1 VND** without being an error.

---

## Role-based Visibility

| Role | Data visible |
|---|---|
| **Root** | Full org data (all agents, providers, models, MaaS/Runtime) + access to **Budget & Alerts** |
| **Admin** | Full org data; no access to **Budget & Alerts** |
| **Viewer** | Full org data; no access to **Budget & Alerts** |

---

## Result

Once a range and filters are set, the **Usage** and **Cost** tabs share the same scope: KPIs, charts and every breakdown table sum to the same Total cost, so you can reconcile what the page shows against your invoice or against **Budget & Alerts**.

| I want to... | Go to |
|---|---|
| Set a budget limit and receive alerts | [Configure Budget & Alerts](budget-alert.md) |
| Usage & Budget overview | [Usage & Budget](README.md) |
