# Cost Curve & Pricing Model

> **Status: assumption-based model.** Every figure on this page is a planning
> assumption or a derived estimate. None is an observed cost, price, margin or
> revenue. The product has not been launched.

## 1. Unit-cost assumptions (per active user per month)

| Assumption | Value | Basis |
|---|---|---|
| AI requests per active user | 150 | About 3–5 interactions per day |
| Share routed to a small model | 80% | Reminders, goal tracking, summaries, FAQ |
| Share routed to a frontier model | 20% | Personalised plans, multi-step coaching, emotional-support conversations |
| Cost per small-model request | €0.002 | Planning estimate |
| Cost per frontier-model request | €0.007 | Planning estimate |

The per-request estimates were first drafted in US dollars. They are carried
over here at the same nominal value as euro planning estimates and need
re-pricing against current provider rates before any decision.

## 2. Derived cost per active user per month

| Cost line | Calculation | € / user / month |
|---|---|---|
| Small-model inference | 150 × 80% × €0.002 | 0.24 |
| Frontier-model inference | 150 × 20% × €0.007 | 0.21 |
| **Inference subtotal** | blended €0.003 per request | **0.45** |
| Infrastructure | hosting, API gateway, monitoring | 0.50 |
| Data and storage | profiles, history, embeddings | 0.20 |
| Human review | occasional edge-case and safety review | 0.20 |
| **Total variable cost (baseline)** | | **1.35** |

## 3. Cascading strategy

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

## 4. Bundling strategy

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

## 5. Proposed pricing scenario

| Tier | Proposed list price | Adds |
|---|---|---|
| **Essential** | €12.99 / month | AI lifestyle coach, daily guidance and check-ins, goal tracking, weekly summaries, habit and progress insights |
| **Pro** | €19.99 / month | Extended coaching conversations, personalised action plans, predictive insights, priority access to frontier models |
| **Agent** | €34.99 / month | Deep analysis workflows, personalised nutrition planning, wearable integrations, continuous monitoring and follow-up |

Agent-tier workflows carry the highest and least predictable cost. They should
be capped or metered; a per-unit price has not been set.

**Pricing principle:** users pay for coaching value, not for prompts or tokens.
Subscription tiers keep revenue predictable, while expensive AI workflows sit
in the tiers that pay for them.

## 6. Variable cost as a share of list price

| Tier | Baseline cost (€1.35) | Provider prices +50% (€1.58) | Inference cost ×3 (€2.25) |
|---|---|---|---|
| Essential — €12.99 | 10% | 12% | 17% |
| Pro — €19.99 | 7% | 8% | 11% |
| Agent — €34.99 | 4%* | 4.5%* | 6%* |

\* Lower bound only. The model applies the same usage to every tier. Pro and
Agent users are expected to use more frontier-model and agentic workflows,
which have not been modelled.

**Not included:** VAT, payment or app-store fees, customer support, user
acquisition and fixed team costs. These shares are therefore **not gross
margins**, and no margin, revenue or break-even figure is claimed.

## 7. What must be validated before this model is used for a decision

1. Real usage per tier, especially frontier-model and agentic workflows.
2. Current provider prices and the routing split that is actually achieved.
3. The cost and frequency of human safety review.
4. Willingness to pay for each tier.
5. Retention per tier, which determines lifetime value.

## Reconciliation note

Earlier versions of this case contained margin, revenue and break-even figures
that did not reconcile with each other. They were removed, and the remaining
assumptions were rebuilt into the single euro model above.
