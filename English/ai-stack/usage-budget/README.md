# Usage & Budget

**Usage & Budget** helps you monitor resource consumption and control monthly spending — combining usage from Agents (AgentBase) and direct MaaS calls, in a single menu group on the AI Platform Console.

---

## Overview

**Usage & Budget** contains two main pages:

| Page | Description | Access |
|---|---|---|
| **Usage & Cost** | Dashboard for requests, errors, tokens and cost by agent, API key, provider and model — with filters and a time range shared by both tabs | Root, Admin, Viewer, Member |
| **Budget & Alerts** | Set a monthly budget limit (VND) and configure automated alerts when spending approaches the limit | Root only |

---

## Key Features

### Usage & Cost Dashboard

A unified dashboard for org-wide usage and cost with multi-dimensional filters:

- **Global filters:** Provider → Model (hierarchical), Agent or API Key (mutually exclusive), Time Range — shared by both tabs
- **Usage tab:** 6 KPIs (Total Requests, Success Rate, Tokens Consumed, Active Agents, Client-side Errors, Server-side Errors); Requests over time; Token Breakdown; **Cache hit rate** over time and by model; **Errors by group** (5 groups by HTTP status); **Usage by Agent** and **Usage by API Key** tables
- **Cost tab:** Total cost (MaaS + Runtime), Budget used, Top cost driver; Cost over time by provider or by model; Cost by Provider, by Agent, by API Key, Cost per model — every table sums to Total cost

### Budget & Alerts

Root sets a monthly budget limit in **VND** (fixed currency — no other currency option). When spending reaches a threshold:

- **80%:** Email alert sent to Root + yellow warning banner pinned to the **Usage tab**
- **100%:** Email alert sent + red warning banner pinned to the **Usage tab**

The budget automatically rolls over to the next month (always recurring) — no reconfiguration needed each month.

---

## Getting Started

| I want to... | Go to |
|---|---|
| View requests, errors, tokens and cost | [View Usage & Cost](view-usage-cost.md) |
| Set a budget limit and configure alerts | [Configure Budget & Alerts](budget-alert.md) |
