# AI Lifestyle Companion

<img src="assets/cover.png" width="100%" alt="Case 05 cover: AI Lifestyle Companion, AI product strategy, economics and safety. A loop of context, action and feedback around trusted actions, inside safety boundaries. Educational case, prototype.">

### AI product strategy, economics and safety boundaries

**Portfolio case:** 05 of 5
**Case type:** Educational project (Product School), with a related independent product exploration (Vigo)
**My role:** Author of the strategy and business case; designer of the concept and UI prototypes
**Status:** Strategy and concept prototypes. Not launched and not validated with users.

---

## 1. Executive summary

| | |
|---|---|
| **Challenge** | Wellbeing apps collect plenty of data but rarely change behaviour. Can an AI companion turn lifestyle data into small, trusted daily actions, at viable unit economics? |
| **My contribution** | I wrote the strategy and business case (bet, defensibility, economics, reliability contract, guardrails, roadmap) and built a no-code concept prototype. Separately, I explored the same domain hands-on in Vigo. |
| **Key decisions** | A behaviour-change companion, not another tracker; defensibility from outcome data and a coach ecosystem, not from the AI conversation; cost-aware model routing; hard autonomy boundaries with warm handover to professionals. |
| **Rationale** | Platform players can copy conversation quality; trust, safety and longitudinal outcomes are harder to copy. In wellbeing, trust and safety are the product. |
| **Proposed value** | Sustained small actions for users with overlapping lifestyle issues, with variable cost per user estimated at about €1.31 per month. |
| **Evidence status** | Designed and prototyped. No user interviews or testing; economics are assumption-based; contribution margin and profitability are not modelled. |

## 2. Context and my role

Two related but distinct workstreams in the same problem domain:

- **AI Lifestyle Companion: product strategy and business case,** developed
  through a Product School AI product strategy programme. The programme set the
  structure; the content, choices and analysis are my own.
- **Vigo: independent hands-on product exploration and prototyping,** with a
  product brief, MVP scope, decision log and clickable UI prototype. The UI
  prototype has no working AI conversation; its code remains private.

Neither is a client project or a launched product. The concept prototype is
public: [ai-lifestyle-companion.lovable.app](https://ai-lifestyle-companion.lovable.app)
(not tested with users).

## 3. Business problem and desired outcomes

Existing apps track activity and present information, but rarely create
accountability, personalisation and lasting habit change. People with several
overlapping issues, such as stress, poor sleep and low energy, are poorly
served by single-purpose trackers.

**Desired outcomes, if pursued:** users take and sustain small, realistic
actions; trust the guidance and understand its limits; are guided to
professional help when needed; and unit economics stay viable as usage grows.

## 4. Users and stakeholders

| Group | Need or interest |
|---|---|
| **Target users** | Adults with interconnected lifestyle issues, often after earlier failed attempts, not in acute crisis; busy professionals who want guidance, not dashboards |
| **Coaches and healthcare professionals** | Clear escalation and handover; no AI overreach into diagnosis or treatment |
| **Potential partners** (employers, wellbeing providers) | Measurable wellbeing outcomes, privacy and trust |

## 5. Strategic options and trade-offs

| Choice | Option chosen | Trade-off |
|---|---|---|
| Value proposition | Behaviour-change companion, not a tracker | Harder to prove; needs outcome evidence |
| Defensibility | Longitudinal outcome data and a coach and provider ecosystem | Slow to build; platform players could move faster |
| Model routing | About 80% small model, 20% frontier model | Quality risk in complex conversations; must be evaluated |
| Pricing | Tiered subscription; costly agentic features only in higher tiers | Heavy use must be capped or metered |

See [`01-the-bet/`](01-the-bet/) and [`02-the-moat/`](02-the-moat/).

## 6. Product recommendation

**MVP scope (Vigo): three capabilities, nothing more**

1. **Emotional recognition:** respond to how the user actually feels.
2. **A simple personal plan:** one small, actionable next step per session.
3. **Warm handover:** calm escalation to professional help when needed.

**Principles:** trust before data · reduce shame before increasing motivation ·
guide, not therapist · hope over pressure. A real language model with a hard
safety layer is recommended from the first pilot; it is not yet implemented.

## 7. Data & AI considerations

- **Personalisation** comes from continuity across goals, habits and progress.
- **Cost-aware routing:** simple tasks to a small model, complex coaching to a
  frontier model.
- **Evaluation design:** ten golden-dataset scenarios as an **initial,
  illustrative test set** (safety, realism, contradictions, continuity). Any
  conclusion about accuracy or hallucination rates would need a larger,
  stratified dataset and repeated runs. Severe safety failures are a blocking
  release gate, separate from quality objectives; safety escalation works
  independently of the (uncalibrated) confidence score. Designed, not yet run.

See [`04-the-contract/`](04-the-contract/) and
[`05-the-guardrails/`](05-the-guardrails/).

## 8. Governance and risks

- **Autonomy boundaries:** the AI may coach and suggest; it never diagnoses,
  prescribes or gives medication advice.
- **Escalation triggers:** self-harm indicators, eating-disorder signals, severe
  mental-health concerns, and medical or medication requests.
- **Key risks:** emotional over-reliance, false confidence, unsafe guidance,
  wellness-to-medical classification and platform encroachment.
- **Regulation:** GDPR and the EU AI Act; the risk classification is a working
  assumption, not a legal assessment.

## 9. Roadmap and success metrics

| Horizon | Focus | Target (to validate) |
|---|---|---|
| Now (0–3 months) | Lifestyle baseline, weekly check-ins, a personal plan | ≥70% onboarding completion |
| Next (3–9 months) | Retention experiments, optional health-data integrations | ≥25% retention after 90 days |
| Later (9–18 months) | Evidence of behaviour-outcome improvement | Measurable improvement in a larger cohort |

**Economics (illustrative, assumption-based):** proposed tiers of €12.99,
€19.99 and €34.99 per month. Estimated variable product COGS is about **€1.31
per active user per month** at one baseline usage profile (not a validated
tier-specific cost model), of which AI inference is about **$0.45 (≈ €0.41
at the ECB reference rate of 9 December 2026)**. Contribution margin and
profitability are **not modelled**; no margin, revenue or break-even figure is
claimed. See [`03-the-margin/cost-curve.md`](03-the-margin/cost-curve.md) and
[`06-the-pitch/`](06-the-pitch/).

## 10. Evidence and validation status

| Element | Status |
|---|---|
| Strategy (bet, moat, margin, contract, guardrails, pitch) | **Designed** |
| Vigo product definition and MVP scope | **Designed** |
| Concept prototype | **Built**, not tested with users |
| Vigo UI prototype | **Built**, without a working AI conversation; private |
| Economics model | **Assumption-based** |
| Golden dataset and reliability targets | **Designed**, not run |
| User interviews and testing; willingness to pay; outcomes | **Not claimed** |

## 11. Key learnings and next steps

- In wellbeing, trust and safety are the product, not a compliance layer.
- Defensibility has to come from outcomes, data and ecosystem, not from the AI
  conversation itself.
- Model routing is both an experience decision and an economic decision.
- Explicit kill criteria give a clear basis for stopping, not only continuing.

**Next, if pursued:** test the concept prototype with target users against the
kill criteria; run the golden dataset against a real conversation engine; and
validate willingness to pay per tier.

---

**Repository contents:** [`01-the-bet`](01-the-bet/) ·
[`02-the-moat`](02-the-moat/) · [`03-the-margin`](03-the-margin/) ·
[`04-the-contract`](04-the-contract/) · [`05-the-guardrails`](05-the-guardrails/) ·
[`06-the-pitch`](06-the-pitch/)

Part of the [portfolio of Mark Verhoeven](https://github.com/markverhoeven69).

[← Previous: 04 Business Architecture & Integration](https://github.com/markverhoeven69/digital-architecture-integration-case) · [Portfolio overview](https://github.com/markverhoeven69/markverhoeven69)
