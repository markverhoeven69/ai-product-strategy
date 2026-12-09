# Cost Curve & Pricing Model

> **Status: assumption-based model.** Every figure on this page is a planning
> assumption or a derived estimate. None is an observed cost, price, margin or
> revenue. The product has not been launched.

## 1. What this model does and does not cover

| Layer | What it includes | Status in this model |
|---|---|---|
| **AI inference cost** | Model calls (small and frontier models) | **Estimated**, in USD as originally drafted |
| **Variable product COGS** | Inference + infrastructure + data and storage + human safety review | **Estimated** per active user per month |
| **Contribution margin** | Net revenue (after VAT and payment or app-store fees) minus variable COGS, customer support and acquisition | **Not modelled** |
| **Profitability** | Contribution minus fixed costs (team, compliance, overheads) | **Not modelled** |

The baseline variable COGS (about €1.31) applies **one usage profile** (150 requests a month, 80/20 model routing) to every user. It is an illustrative baseline, **not a validated tier-specific cost model**, and it says nothing about contribution margin or profitability. Real usage per tier is unknown until measured.

No margin, revenue, break-even or profitability figure is claimed.

## 2. Assumptions

### AI inference (originally drafted in USD)

| Assumption | Value | Basis |
|---|---|---|
| AI requests per active user per month | 150 | About 3–5 interactions per day |
| Share routed to a small model | 80% | Reminders, goal tracking, summaries, FAQ |
| Share routed to a frontier model | 20% | Personalised plans, multi-step coaching, emotional-support conversations |
| Cost per small-model request | $0.002 | Planning estimate (not checked against current provider prices) |
| Cost per frontier-model request | $0.007 | Planning estimate (not checked against current provider prices) |

### Other variable costs (originally drafted in EUR)

| Assumption | € / active user / month | Covers |
|---|---|---|
| Infrastructure | 0.50 | Hosting, API gateway, monitoring |
| Data and storage | 0.20 | Profiles, history, embeddings |
| Human review | 0.20 | Occasional edge-case and safety review |

### Exchange rate

| Assumption | Value | Source |
|---|---|---|
| EUR/USD | **1 EUR = 1.088 USD** | European Central Bank euro foreign exchange reference rate, **9 December 2026** (ECB Data Portal, series `EXR.D.USD.EUR.SP00.A`; value checked against the series on 9 December 2026) |

The rate is used only to convert the USD inference estimate into euros. It is a
point-in-time reference, not a forecast: this is an **illustrative model dated
9 December 2026**, and the euro figures move with the exchange rate. Model prices
are likewise assumptions for that date, not quoted provider prices.

## 3. Derived cost per active user per month

| Line | Calculation | Result |
|---|---|---|
| Small-model inference | 150 × 80% × $0.002 | $0.24 |
| Frontier-model inference | 150 × 20% × $0.007 | $0.21 |
| **AI inference cost** | $0.24 + $0.21 | **$0.45 ≈ €0.41** (÷ 1.088) |
| Infrastructure, data and storage, human review | €0.50 + €0.20 + €0.20 | €0.90 |
| **Variable product COGS** | €0.41 + €0.90 | **≈ €1.31** |

AI inference is about one third of estimated variable COGS. Infrastructure is
the largest single line.

## 4. Cascading strategy

Use the least expensive model that is reliable enough for each task.

**Small model** (e.g. a GPT-4.1 mini or Claude Haiku class model)

* Habit reminders
* Goal tracking
* FAQ questions
* Progress summaries

**Frontier model** (e.g. a GPT-4o or Claude Sonnet class model)

* Personalised lifestyle plans
* Multi-step coaching
* Emotional-support conversations
* Health-information synthesis and long-context reasoning

The 80/20 split is a design target. It has not been measured.

## 5. Bundling strategy

### Core value — included in every tier

* AI lifestyle coach
* Personalised daily recommendations
* Goal-based action plans

### Low-cost features that add perceived value

* Daily summaries
* Motivational messages
* Habit streak tracking
* Sleep insights
* Progress reports

### High-cost features — premium only

* Deep agentic health planning
* Long-form report generation
* Continuous monitoring workflows
* Image-based nutrition analysis
* Personalised nutrition planning
* Wearable integrations and automated coaching loops

**Working rule:** bundle a feature into the base tier only if most users are
expected to use it. Expected usage of the high-cost features was estimated at
15–25% of users, so they belong in higher tiers rather than the base plan.

## 6. Proposed pricing scenario

| Tier | Proposed list price per month | Adds |
|---|---|---|
| **Essential** | €12.99 | AI lifestyle coach, daily guidance and check-ins, goal tracking, weekly summaries, habit and progress insights |
| **Pro** | €19.99 | Extended coaching conversations, personalised action plans, predictive insights, priority access to frontier models |
| **Agent** | €34.99 | Deep analysis workflows, personalised nutrition planning, wearable integrations, continuous monitoring and follow-up |

Agent-tier workflows carry the highest and least predictable cost. They should
be capped or metered; a per-unit price has not been set.

**Pricing principle:** users pay for coaching value, not for prompts or tokens.
Subscription tiers keep revenue predictable, while expensive AI workflows sit
in the tiers that pay for them.

## 7. Variable product COGS as a share of list price

| Scenario | Variable COGS | Essential (€12.99) | Pro (€19.99) | Agent (€34.99)* |
|---|---|---|---|---|
| Baseline | €1.31 | 10.1% | 6.6% | 3.8% |
| Provider prices +50% | €1.52 | 11.7% | 7.6% | 4.3% |
| Inference cost ×3 | €2.14 | 16.5% | 10.7% | 6.1% |
| Sensitivity: EUR/USD at parity (1.00) | €1.35 | 10.4% | 6.8% | 3.9% |

Formula: variable COGS ÷ list price. Inference scenarios multiply only the
inference line ($0.45 ÷ 1.088); the €0.90 of other variable costs is unchanged.

\* Lower bound only. The model applies the same usage to every tier. Pro and
Agent users are expected to use more frontier-model and agentic workflows,
which have not been modelled.

These shares are **not gross or contribution margins**. List prices may include
VAT, and payment or app-store fees, support, acquisition and fixed costs are
not included (see section 1).

## 8. What must be validated before this model is used for a decision

1. Real usage per tier, especially frontier-model and agentic workflows.
2. Current provider prices, and the routing split actually achieved.
3. The cost and frequency of human safety review.
4. Whether list prices include VAT, and the payment or app-store fees per
   channel.
5. Willingness to pay for each tier, and retention per tier.

## Reconciliation note

Earlier versions of this case contained margin, revenue and break-even figures
that did not reconcile with each other. They were removed. The source mixed
currencies: per-request AI costs were drafted in USD, while the cost table used
the same numbers in euros. This model keeps the USD inference estimates and
converts them once, at the documented ECB rate above. A separate "non-AI COGS
$1.35" input matched the itemised cost total including inference, so it was
treated as a duplicate rather than as an additional cost.
