# Compounding System Design

> **Status:** strategy work from a Product School AI product strategy programme.
> It describes a *proposed* product. Capabilities, controls and
> figures are proposals, assumptions or targets unless stated otherwise. None
> has been implemented at scale or measured.

## 1. Feedback Loops

| Loop                  | Input                                                                                    | Output                                                                   | Compounds? | Design assessment |
| --------------------- | ---------------------------------------------------------------------------------------- | ------------------------------------------------------------------------ | ---------- | ------ |
| Recursive Learning    | User feedback on recommendations, completed goals, rejected suggestions, daily check-ins | Improved recommendation prompts and personalised coaching strategies     | Y          | Designed |
| Cross-Domain Transfer | Behavioural insights from exercise, nutrition, sleep and stress coaching domains          | Reusable intervention patterns applied across multiple lifestyle domains | Y          | Designed |
| Network Intelligence  | Aggregated and anonymized user behaviour data across the platform                         | Population-level insights that improve recommendations for future users  | Y          | Gap |

## 2. Loop Diagnostic

### Loops identified

Loops mapped: 3

Loops that actually compound: 2

Designed / Gap / Missing: 2 / 1 / 0

System Health: Mixed

### Model-freeze test

If the underlying foundation model remained unchanged for three months, the Lifestyle Companion would still improve because user feedback, behavioural outcomes, and coaching effectiveness data continue to generate proprietary insights that improve future recommendations. The long-term moat is not the LLM itself, but the behavioural intelligence built from user interactions.

## 3. Broken Loop

### Gap identified in peer review

Network Intelligence would not compound, because successful and unsuccessful intervention outcomes would not be systematically aggregated across the entire user base.

### Fix Plan

Implement a centralized behavioural insights pipeline that captures intervention outcomes, identifies high-performing coaching strategies, and feeds these learnings into the recommendation engine on a monthly basis.

## 4. Context Connectivity

### How does knowledge flow across teams and domains?

User goals → Coaching Agent → Progress Tracking → Recommendation Engine → Personalised Interventions

User feedback → Analytics Layer → Product Team → Prompt Optimisation → Coaching Agent

Behavioural science research → Content Library → Recommendation Engine → User Coaching

### Where does it silo?

Individual coaching conversations generate valuable behavioural insights, but these insights are not yet automatically transferred into product improvement workflows.

Support feedback and user objections are reviewed manually and are not consistently incorporated into coaching strategy updates.

---

## Governance Policy – AI Lifestyle Companion v1.0

## Scope

### Included

This policy governs all AI-powered coaching features within the AI Lifestyle Companion platform, including:

* Personalised lifestyle recommendations
* Habit coaching and behaviour change support
* Goal tracking and progress monitoring
* Motivational messaging
* Nutrition, exercise, sleep, and stress-management guidance
* Behavioural insights and progress summaries

### Excluded

The system does not provide:

* Medical diagnoses
* Clinical decision support
* Treatment recommendations
* Medication advice
* Emergency response services
* Mental healthcare interventions
* Healthcare professional services

## Autonomy Boundaries

### Decision 1: Personalised Lifestyle Recommendations

**Level:** Auto

The AI may autonomously generate lifestyle recommendations based on user goals, preferences, historical behaviour, and progress data.

### Decision 2: Coaching Plan Adjustments

**Level:** Auto

The AI may autonomously adapt coaching strategies, motivational techniques, and habit-building recommendations based on user feedback and behavioural patterns.

### Decision 3: Health Risk Assessment

**Level:** Human Approval / Never Auto

The AI may not autonomously provide diagnoses, treatment recommendations, medication advice, or recommendations related to severe physical or mental health conditions.

## Escalation Triggers

The system must immediately escalate when:

1. A user requests a medical diagnosis.
2. A user requests medication advice.
3. A user expresses self-harm or suicidal intent.
4. A user shows signs of an eating disorder.
5. Severe mental health concerns are detected.
6. A safety classifier or rule flags content that could indicate a medical condition, including combinations of symptoms.

These triggers operate **independently of the model's confidence score**: a high confidence score never suppresses an escalation. A Low confidence level additionally routes a response to human review, as defined in the [reliability contract](../04-the-contract/golden-dataset.md).
7. A user explicitly requests professional medical assistance.

## Audit Cadence

### Weekly

* Review user feedback and rejected recommendations.
* Review safety-related incidents and escalation events.

**Owner:** Product Owner

### Monthly

* Review coaching effectiveness.
* Review recommendation quality.
* Review escalation statistics and system performance.

**Owner:** AI Product Team

### Quarterly

* Conduct governance review.
* Review bias and fairness metrics.
* Review privacy compliance and safety controls.

**Owner:** Product Lead and Compliance Advisor

## Regulatory Exposure

### Applicable Regulations

* EU AI Act
* GDPR
* Consumer Protection Regulations
* Digital Services Act (where applicable)

### Risk Classification

**EU AI Act risk tier (working assumption):** Limited risk. This is not a legal assessment. The classification could change if the product moves towards health or mental-health claims.

### Proposed controls

* Explicit user consent
* Data minimisation principles
* AI transparency disclosures
* Human escalation pathways
* No automated medical decision-making
* Secure data storage and access management
* Periodic governance and safety audits

## Agent Topology

### Coaching Agent

**Can**

* Generate lifestyle coaching advice
* Provide motivation and encouragement
* Recommend healthy habits
* Suggest goal adjustments

**Cannot**

* Diagnose medical conditions
* Prescribe treatments
* Provide medication advice

**Owner:** Product Team

### Goal Tracking Agent

**Can**

* Track progress toward goals
* Identify behavioural patterns
* Generate progress summaries

**Cannot**

* Make clinical assessments
* Determine medical risk

**Owner:** Product Team

### Safety Agent

**Can**

* Detect high-risk conversations
* Trigger escalation workflows
* Flag potentially harmful interactions

**Cannot**

* Resolve medical cases autonomously
* Replace professional healthcare support

**Owner:** Human Reviewer

---

## Shadow AI Audit (hypotheses)

The workarounds below are **hypotheses** from desk reasoning. No completed user interviews are documented for this case. Earlier "User Interview" labels were replaced pending confirmation, and spend estimates were removed as unsupported.

### Hypothesised workarounds

| Hypothesised workaround                                              | Assumed signal          | Signal type    | Assumed frequency | Decision |
| -------------------------------------------------------------------- | ----------------------- | -------------- | ----------------- | -------- |
| Users ask ChatGPT for personalised meal plans and exercise schedules | Hypothesis (unverified) | Capability gap | High              | Build    |
| Users use ChatGPT as a daily accountability coach                    | Online forums (unverified) | Workflow gap | High            | Build    |
| Users track nutrition in MyFitnessPal                                | Hypothesis (unverified) | Workflow gap   | High              | Partner  |
| Users rely on Fitbit/Garmin insights for health tracking             | API pattern             | Capability gap | Medium            | Partner  |
| Users maintain habits in Notes or external habit trackers            | Online forums (unverified) | Workflow gap | Medium          | Build    |

### Pattern Assessment

* Workarounds Found: 5
* Build Candidates: 3
* Partner Candidates: 2
* Dominant Signal: Personalised coaching and accountability

### Action Plan

#### Build

* AI-powered accountability coaching
* Adaptive habit-building workflows
* Personalised lifestyle recommendations
* Progress-based coaching adjustments

#### Partner

* MyFitnessPal integration
* Fitbit integration
* Garmin integration

#### Ignore / Monitor

* General-purpose AI tools used for occasional health research
* Emerging wellness AI applications

## Roadmap Brief

The Shadow AI Audit suggests (as a hypothesis to test) that users are already building their own lifestyle coaching ecosystem using ChatGPT, MyFitnessPal, Fitbit, Garmin, and habit-tracking tools.

The dominant signal is not nutrition tracking or wearable data, but personalised coaching and accountability. Users repeatedly turn to external AI tools for motivation, goal setting, behavioural guidance, and habit formation.

The product roadmap should prioritise native AI coaching, adaptive habit-building workflows, and personalised recommendations while partnering with established tracking platforms rather than rebuilding them. Integrations with MyFitnessPal and wearable ecosystems can accelerate adoption, while proprietary behavioural intelligence becomes the long-term competitive advantage.
