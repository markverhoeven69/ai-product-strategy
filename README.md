# AI Lifestyle Companion

> A greenfield AI product concept: turning lifestyle data and good intentions
> into small, trusted daily actions. It covers strategy, personalisation,
> product economics, evaluation design and safety boundaries.

**Case type:** Product strategy and business case (Product School), with a related, independent product exploration (Vigo)
**Status:** Strategy and concept prototypes. Not launched and not validated with users.

---

## 1. Executive summary

Health and wellbeing apps collect a lot of data but rarely turn it into
sustained behaviour change. This case explores whether an AI companion can
close that gap. The companion would give personalised guidance and one small
next step at a time, with clear boundaries where human or professional help is
needed.

The case brings together two related but distinct workstreams in the same
problem domain:

- **AI Lifestyle Companion: product strategy and business case**, developed
  through a Product School AI product strategy programme. It covers the bet,
  defensibility, economics, the reliability contract, governance and a roadmap,
  with a no-code concept prototype.
- **Vigo: independent hands-on product exploration and prototyping.** It
  includes a product definition for a Dutch audience, an MVP scope, a decision
  log and a clickable UI prototype.

The main conclusion: the strategy only works if trust, safety boundaries and
cost-aware model routing are designed in from the start. A strong concept still
has to earn the right to scale through user evidence, which has not yet been
collected.

## 2. Context and my role

I developed this concept independently, as founder and product manager in a
simulated setting. It is not a client project and not a launched product.

- The **AI Lifestyle Companion strategy** follows the Product School
  programme's structure. The content, choices and analysis are my own.
- **Vigo** is a separate, independent exploration in the same problem domain:
  a product brief, a strategy decision log and a clickable UI prototype. The UI
  prototype does not include a working AI conversation; its code remains
  private.
- The **concept prototype** was built with Lovable:
  [ai-lifestyle-companion.lovable.app](https://ai-lifestyle-companion.lovable.app)

## 3. Business problem and desired outcomes

**Problem:** existing apps track activity and present information. They rarely
create accountability, personalisation and lasting habit change. People with
several overlapping issues (stress, poor sleep, low energy, unhealthy habits)
are poorly served by single-purpose trackers.

**Desired outcomes, if pursued:**

- users take and sustain small, realistic actions;
- users trust the guidance and understand its limits;
- people who need professional help are guided towards it;
- unit economics remain viable as usage grows.

## 4. Users and stakeholders

| Group | Need or interest |
|---|---|
| **Vigo target users** | Dutch adults with interconnected lifestyle issues, often after earlier failed attempts, who are not in acute crisis |
| **Strategy target users** | Busy professionals who want personalised daily guidance, not more dashboards |
| **Coaches and healthcare professionals** | Clear escalation and handover; no AI overreach into diagnosis or treatment |
| **Potential partners** (employers, wellbeing providers) | Measurable wellbeing outcomes, privacy and trust |

## 5. Strategic options and trade-offs

| Choice | Option chosen | Trade-off |
|---|---|---|
| Value proposition | Behaviour-change companion, not another tracker | Harder to prove; requires outcome evidence |
| Defensibility | Longitudinal behaviour-outcome data and a coach and provider ecosystem | Slow to build; platform players (OpenAI, Apple, Google) could move faster |
| Conversation engine (Vigo) | Recommended, not yet implemented: a real language model from the first pilot, with a hard safety layer | More safety work up front, but trust is built on the real experience |
| Model routing | About 80% small model, 20% frontier model | Quality risk for complex conversations; must be evaluated |
| Pricing | Tiered subscription; costly agentic features only in higher tiers | Simpler for users; heavy use must be capped or metered |

The full vulnerability assessment is in [`01-the-bet/`](01-the-bet/) and
[`02-the-moat/`](02-the-moat/).

## 6. Product recommendation

**Vigo MVP scope: three capabilities, nothing more**

1. **Emotional recognition:** respond to how the user actually feels, not to the
   closest category.
2. **A simple personal plan:** one small, actionable next step per session.
3. **Warm handover:** calm escalation to professional help when needed.

**Product principles:** trust before data · reduce shame before increasing
motivation · guide, not therapist · hope over pressure.

## 7. Data & AI considerations

- **Personalisation** builds on goals, habits, preferences and progress. The
  value comes from continuity, not from a single conversation.
- **Cost-aware routing:** simple tasks go to a small model and complex coaching
  to a frontier model.
- **Evaluation design:** a 10-case golden dataset covering safety, realism,
  contradictions and continuity. Accuracy, hallucination, latency and drift each
  have design targets and defined consequences when a threshold trips.
- **Confidence experience:** the product shows uncertainty and missing
  information instead of hiding them.

Details: [`04-the-contract/`](04-the-contract/) and
[`05-the-guardrails/`](05-the-guardrails/).

## 8. Governance and risks

- **Autonomy boundaries:** the AI may coach and suggest. It never diagnoses,
  prescribes or gives medication advice.
- **Escalation triggers:** self-harm indicators, eating-disorder signals, severe
  mental-health concerns, and medical or medication requests.
- **Key risks:** emotional over-reliance on an AI companion, false confidence,
  unsafe health guidance, wellness-to-medical regulatory classification, and
  platform encroachment.
- **Regulation:** GDPR and the EU AI Act. The risk classification is a working
  assumption, not a legal assessment.

## 9. Roadmap and success metrics

| Horizon | Focus | Example target |
|---|---|---|
| Now (0–3 months) | Lifestyle baseline, weekly check-ins, a personal plan | ≥70% onboarding completion |
| Next (3–9 months) | Retention experiments, optional health-data integrations | ≥25% retention after 90 days |
| Later (9–18 months) | Evidence of behaviour-outcome improvement | Measurable improvement across a larger cohort |

**Economics (assumption-based):** proposed tiers are Essential (€12.99), Pro
(€19.99) and Agent (€34.99) per month. Estimated variable product COGS is about
€1.31 per active user per month at baseline usage, of which AI inference is about
$0.45 (≈ €0.41 at the ECB reference rate of 9 December 2026). Contribution margin
and profitability are not modelled, and no margin, revenue or break-even figure
is claimed. See [`03-the-margin/cost-curve.md`](03-the-margin/cost-curve.md).

All metrics are **targets** for a validation programme. Full roadmap:
[`06-the-pitch/`](06-the-pitch/).

## 10. Evidence and validation status

| Element | Status |
|---|---|
| Strategy (bet, moat, margin, contract, guardrails, pitch) | **Designed** |
| Vigo product definition and MVP scope | **Designed** |
| Concept prototype (Lovable) | **Built**, not tested with users |
| Vigo UI prototype | **Built**, without a working AI conversation; private |
| Economics model | **Assumption-based** |
| Golden dataset and reliability targets | **Designed**, not run |
| User interviews and user testing | **Not claimed** |
| Willingness to pay, retention, wellbeing outcomes | **Not validated** |
| Regulatory classification | **Working assumption** |

## 11. Key learnings and next steps

**Learnings**

- In wellbeing, trust and safety are the product, not a compliance layer.
- Platform encroachment is the biggest strategic risk. Defensibility has to come
  from outcomes, data and ecosystem, not from the AI conversation itself.
- Model routing is both an experience decision and an economic decision.
- Explicit kill criteria give a clear basis for stopping, not only for
  continuing.

**Next steps, if pursued**

1. Test the concept prototype with target users against the kill criteria.
2. Run the golden dataset against a real conversation engine.
3. Validate willingness to pay for each tier and measure real usage per tier.

---

**Repository contents:** [`01-the-bet`](01-the-bet/) ·
[`02-the-moat`](02-the-moat/) · [`03-the-margin`](03-the-margin/) ·
[`04-the-contract`](04-the-contract/) · [`05-the-guardrails`](05-the-guardrails/) ·
[`06-the-pitch`](06-the-pitch/)

Part of the [portfolio of Mark Verhoeven](https://github.com/markverhoeven69).
