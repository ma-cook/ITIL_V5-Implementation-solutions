# ITIL and AI: 6C Capability, Governance and Exam Focus (2.5%)

This deep-dive covers syllabus category 6, **ITIL and AI**, weighted at 2.5% of the ITIL Foundation (Version 5) exam. PeopleCert governs ITIL v5, and the official syllabus [PC-SYL] is the authority. The category expects recall of core AI terms, an explanation of the **ITIL AI Capability Model (6C)**, and awareness that AI adoption creates governance, ethics and accountability obligations.

---

## What this category asks you to know

| Exam-facing skill | What you should be able to do |
|---|---|
| Define key terms | Recall AI, AI maturity, generative AI and agentic AI at a high level |
| Explain 6C | Name all six capabilities and give an example of each |
| Locate 6C correctly | Place it within the Information and Technology dimension as a functional taxonomy |
| Apply AI across the lifecycle | Give examples of AI assistance in product and service lifecycle and value chain activities |
| Recognise governance themes | Identify accountability, transparency, human oversight and data/privacy concerns |
| Distinguish qualifications | Separate Foundation awareness from the separate ITIL AI Governance extension module |

**Sources & further reading:** [PC-SYL] for the official category; [PC-FND] for the Foundation page.

---

## Core definitions

| Term | Working definition | Example |
|---|---|---|
| **Artificial intelligence (AI)** | Technology that performs tasks associated with human intelligence, such as learning from data, recognising patterns, reasoning, generating content or supporting decisions | Ticket classification trained on resolved incidents |
| **AI maturity** | The extent to which AI is adopted, integrated, governed and measured effectively in an organisation | Moving from ad-hoc chatbot use to governed models with owners, validation and review |
| **Generative AI (GenAI)** | AI that generates new content, such as text, code, images or summaries, from patterns learned during training | Drafting a knowledge article or summarising a long incident thread |
| **Agentic AI** | AI that can plan and carry out multi-step actions toward a goal within defined boundaries, with human-set limits and oversight | An assistant that gathers device diagnostics, proposes a fix and requests approval before acting |
| **Automation** | Technology performing a defined task without human intervention; it may or may not involve AI | A scheduled script restarting a failed print spooler service |
| **Model** | The trained artefact that makes predictions, classifications or generations from input data | A model that suggests incident priority based on historical tickets |

GenAI is a subset of AI, not a synonym for it. Agentic AI is a higher-level pattern that may use GenAI, but it is not automatically trustworthy or ungoverned. At Foundation level, keep definitions high level and avoid claims about specific products, algorithms or exam detail beyond the syllabus.

**Sources & further reading:** [PC-SYL]; [EDGE] (unofficial) for pedagogical examples.

---

## The ITIL AI Capability Model (6C)

The **ITIL AI Capability Model (6C)** sits inside the **Information and Technology** dimension. Its six capabilities are:

**Creation, Curation, Clarification, Cognition, Communication, Coordination.**

This is a **functional taxonomy**: it classifies what AI capabilities do. It is **not a maturity ladder**, and an organisation does not "progress" from Creation to Coordination. A team may be strong in Curation and weak in Communication, or the reverse. The 6C model is also **not** the same thing as the separate ITIL AI Governance extension module.

| C | Capability | Exam-facing meaning | Example |
|---|---|---|---|
| **Creation** | Generate | Produce new content, code, designs or configurations | Generate a draft knowledge article or test script |
| **Curation** | Organise and improve | Filter, classify, maintain and improve information quality | Tag tickets with a controlled resolution category |
| **Clarification** | Explain and disambiguate | Make intent, meaning or context explicit from ambiguous input | Turn a user's "my PC is slow again" into structured symptom information |
| **Cognition** | Reason and predict | Analyse patterns, infer relationships and support decisions | Predict device failure from telemetry trends |
| **Communication** | Interact | Exchange information through natural language or other interfaces | Virtual agent answering a service request question |
| **Coordination** | Orchestrate | Coordinate AI and human actors across activities and hand-offs | Route an incident, request approval and trigger a remediate action |

### Creation

Creation concerns new artefacts. In product and service development, AI can draft requirements, user stories, designs, code, test cases, documentation and release notes. The value is speed and breadth of options; the risk is plausible but incorrect output. Created material should be reviewed by an accountable human before it becomes a controlled specification, change or customer communication.

### Curation

Curation is about information quality. AI can deduplicate records, classify tickets, recommend tags, enrich a configuration item and identify stale knowledge articles. Curation works best with controlled vocabularies: if historical resolution codes are inconsistent, a classifier learns inconsistent labels. Curation therefore includes maintaining the data and knowledge assets that other capabilities depend on.

### Clarification

Clarification makes ambiguous input usable. Users rarely describe problems in structured terms; they say "the system is broken" or "it is slow again". AI can ask follow-up questions, extract likely symptoms and restate the request for confirmation. Clarification should not silently guess: the output should be explicit enough for a user or analyst to correct before it drives action.

### Cognition

Cognition covers analysis, pattern recognition and prediction. Examples include trend detection, anomaly detection, probable cause suggestions, capacity forecasting and risk scoring. Cognition supports decisions; it does not remove the need for accountable decision-making. Confidence thresholds, validation and monitoring are needed so that uncertain outputs do not become automatic actions.

### Communication

Communication is the interaction layer: chatbots, virtual assistants, natural-language search, proactive notifications and summarised explanations. It is the capability most visible to consumers, so tone, accessibility and clarity matter. Communication should also make the status of automation clear, for example "I have detected a problem and will ask an engineer before making changes."

### Coordination

Coordination connects capabilities and actors across a workflow. It may route work, assemble context, schedule actions, request approval, update records and hand over to a human. This is where AI meets governance: every coordinated action needs an owner, authority, scope, audit trail and a way to stop or reverse it. Coordination is not permission for autonomous behaviour without controls.

**Sources & further reading:** [PC-SYL] for the 6C taxonomy; [PC-COMM-AI] (unofficial) for context; [PC-FAQ] for the separate extension-module status.

---

## AI across the product and service lifecycle

AI can assist every lifecycle activity. The Product and Service Lifecycle has eight iterative activities: Discover, Design, Acquire, Build, Transition, Operate, Deliver and Support. These are not a strict waterfall, and AI feedback from later activities can inform earlier ones.

| Lifecycle activity | How AI can assist | Practical control |
|---|---|---|
| Discover | Analyse demand trends and user feedback to identify needs | Validate findings against strategy and consumer research |
| Design | Generate prototypes, wireframes and experience options | Human review of accessibility, security and feasibility |
| Acquire | Compare supplier information and analyse contract risk | Maintain supplier accountability and due diligence |
| Build | Generate code, test data and test cases; detect defects | Code review, testing gates and secure development practices |
| Transition | Predict deployment risk; generate release notes and training material | Change approval and rollback plans remain required |
| Operate | Detect anomalies, forecast capacity and prioritise monitoring | Define thresholds, escalation paths and operational ownership |
| Deliver | Personalise access, summarise usage and answer routine requests | Protect personal data and provide human escalation |
| Support | Classify incidents, suggest fixes and summarise resolution history | Human confirmation for consequential actions; measure accuracy |

### AI and the value chain activities

The Service Value Chain remains part of v5. AI can support its activities as follows:

| Value chain activity | AI assistance |
|---|---|
| Plan | Analyse demand and performance information to inform priorities |
| Improve | Identify recurring causes and candidate improvements from operational data |
| Engage | Clarify consumer intent and maintain two-way communication |
| Design and Transition | Generate and test design options; predict transition risk |
| Obtain/Build | Classify components, support coding and check acquisition options |
| Deliver and Support | Route requests, detect incidents and assist resolution |

### AI and automation across the flow

Automation applies AI or rule-based technology to tasks across these activities. A practical pattern is:

1. **Detect** — collect signals and identify patterns.
2. **Notify** — inform users or teams with context.
3. **Remediate** — perform low-risk actions under pre-approved boundaries.
4. **Optimise** — review outcomes and improve the model, rule or workflow.

This ladder is an applied repo pattern, not an official 6C maturity scale. The 6C capabilities describe functions; the ladder describes degrees of automation within a specific service desk context.

**Sources & further reading:** [PC-SYL] and [PC-NEW] for lifecycle and value chain context; applied: [Phase 4 AI and Analytics](../ITILV5-Phase4-AI-Analytics.md).

---

## AI governance, ethics and accountability

AI governance is about deciding and controlling how AI is used: who may use it, for what purpose, with what data, under what oversight and with what evidence of acceptable behaviour. It aligns with the governance activities **Evaluate, Direct and Monitor**.

| Concern | Practical question | Typical control |
|---|---|---|
| Accountability | Who is answerable for the outcome? | Named owner for each model or AI-assisted workflow |
| Transparency | Do people know when AI is involved and how decisions are informed? | Disclose AI use; document purpose, inputs and limits |
| Human oversight | Can a human review, override or stop the action? | Approval gates, override capability, kill switch |
| Data and privacy | Is personal data necessary, lawful and protected? | Minimisation, purpose limitation, retention rules, DPIA where appropriate |
| Fairness and bias | Could the model disadvantage a group or device class? | Representative training data and bias review |
| Accuracy and reliability | Does the model perform well enough for its use? | Validation thresholds, monitoring, rollback and retirement |
| Security | Can the model or its outputs be abused? | Access control, prompt and output controls, audit logging |
| Supplier risk | Are third-party AI services governed? | Contractual controls, data handling terms, review of changes |

Ethical use is not satisfied by technical accuracy alone. An accurate model can still be used unfairly, without consent, or in a context where no one can explain or challenge the outcome. Accountability remains with people and the organisation; "the AI decided" is not an acceptable answer in an incident review or audit.

### Foundation awareness vs the AI Governance extension

| Item | ITIL Foundation (Version 5) | ITIL AI Governance (Version 5) |
|---|---|---|
| Status | Foundation syllabus category, 2.5% weighting | Separate extension module [PC-FAQ] |
| Expectation | Define terms, explain 6C, recognise governance themes | Detailed governance module beyond Foundation scope |
| Designation link | Entry qualification | Not linked to any designation |
| Exam preparation | Use [PC-SYL] and official Foundation materials | Do not assume Foundation exam detail for the extension |

PeopleCert governs ITIL v5. Do not infer extension-module exam facts from Foundation material or from applied papers in this repository.

**Sources & further reading:** [PC-FAQ] for qualification status; [PC-SYL] for Foundation scope; official FAQ: <https://www.peoplecert.org/help-and-support/faq-itil>.

---

## Common exam traps

| Trap | Why it is wrong | Correct idea |
|---|---|---|
| Treating 6C as five or six maturity stages | It is a functional taxonomy, not a ladder | Creation, Curation, Clarification, Cognition, Communication, Coordination |
| Replacing a C with "Control" or "Compliance" | Those are governance concerns, not the 6C labels | Learn the exact official capability names |
| Calling 6C the AI Governance model | The capability taxonomy and the extension module are different | Say "ITIL AI Capability Model (6C)" |
| Assuming GenAI means all AI | GenAI is a subset that generates content | Classification and prediction can be AI without being generative |
| Assuming agentic AI needs no oversight | Boundaries and human accountability still apply | Agents act within defined limits and controls |
| Saying AI removes human accountability | Accountability stays with people and the organisation | AI augments decisions; humans remain answerable |
| Limiting AI to Support and Operate | AI can assist the whole lifecycle and value chain | Consider Discover through Support and all value chain activities |
| Assuming any automation is AI | Rule-based automation may contain no AI | Check whether the system learns, predicts or generates |
| Treating transparency as optional | Unexplained AI-driven outcomes damage trust and control | Disclose use and document limits and decisions |

---

## Self-check questions

1. Give a one-sentence definition of AI and distinguish it from GenAI.
2. Name all six 6C capabilities in order and explain why the order is not a maturity ladder.
3. Give one lifecycle example and one value chain example of AI assistance.
4. Explain why a model with high accuracy may still fail an ethical or governance review.
5. State two differences between Foundation AI awareness and the ITIL AI Governance extension module.
6. For an AI assistant that triggers a device remediation, identify the 6C capability and three governance controls you would require.

---

## Applied in this repo

- [Phase 4 AI and Analytics](../ITILV5-Phase4-AI-Analytics.md) — AI model governance, validation gates, confidence thresholds, model register and review cadence.
- [Unified ITSM Web Platform: Architecture and Integration Guide](../ITILV5-Unified-Platform-Architecture.md) — 6C governance for platform-initiated actions, role-based access, audit logging and data governance.
- [Change Management, Policy Alignment & Implementation Phases](../ITILV5-Change-Management-Policy-Alignment.md) — contains the AI and Automation Governance Policy template, the 6C capability and governance checklist, and the change gates for AI-assisted actions. The capability names follow [canonical sources](REFERENCES.md) and the official syllabus.
- [Canonical sources and editorial rules](REFERENCES.md) — authoritative list of official and unofficial sources for this repository.

---

## Sources & further reading

- [PC-SYL] — PeopleCert, *ITIL Foundation (Version 5) Syllabus v5.0*, February 2026. Official authority for Foundation scope, category weighting and the 6C capability names; available via the official certification page or learner account.
- [PC-FND] — PeopleCert, *ITIL Foundation (Version 5)*: <https://www.peoplecert.org/browse-certifications/it-governance-and-service-management/ITIL-1/itil-5-foundation-version-50-4154>
- [PC-FAQ] — PeopleCert, *ITIL FAQ*: <https://www.peoplecert.org/help-and-support/faq-itil> (qualification scheme and AI Governance extension status).
- [PC-NEW] — PeopleCert, *New ITIL Explained*: <https://www.peoplecert.org/news-and-announcements/itil-version-5-explained>
- [PC-COMM-AI] — PeopleCert Community, *AI Governance in Service Management*, 2026-05-12: <https://community.peoplecert.org/public/clubs/itil/blogs/ai-governance-in-service-management> (unofficial practitioner context).
- [EDGE] — EdgeSet, *ITIL Foundation V5 Study Guide*: <https://www.edgeset.dev/itil-5/> (unofficial teaching examples only).
- [ITSMTOOLS] — ITSM.tools, *ITIL (Version 5) Explained*: <https://itsm.tools> (unofficial explainer material).
- Internal: [AI analytics](../ITILV5-Phase4-AI-Analytics.md), [platform architecture](../ITILV5-Unified-Platform-Architecture.md), [change policy](../ITILV5-Change-Management-Policy-Alignment.md), [canonical sources](REFERENCES.md).

Verified: 2026-11-23. Framework facts must match [canonical sources](REFERENCES.md).
