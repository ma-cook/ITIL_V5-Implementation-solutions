# ITIL® (Version 5)

## Foundation Training Programme — Hub Guide

*A structured, syllabus-aligned learning path for IT service management professionals*

---

| Field | Details |
|---|---|
| Framework | ITIL® (Version 5) |
| Governing body | PeopleCert |
| Foundation launch | February 2026 |
| Exam code | ITILFND V5 |
| Exam format | 40 multiple-choice questions, one correct answer each |
| Duration | 60 minutes (75 minutes where a non-native language allowance applies) |
| Pass mark | 65% (26/40) |
| Book | Closed book |
| Bloom levels | 40% BL1 (recall), 60% BL2 (understand/explain) |

---

*ITIL® is a registered trademark of PeopleCert Group. This document is an independent educational aid and is not affiliated with or endorsed by PeopleCert.*

**Verified:** 2026-11-23 against the official v5.0 syllabus and PeopleCert FAQ. See [docs/REFERENCES.md](docs/REFERENCES.md) for the canonical source list.

---

## How to use this guide

This file is the **hub**. It gives you the exam-facing summary of each syllabus category and links to a deep-dive document for full explanation, worked examples and applied context.

- Use this hub for a fast revision pass and for the official exam blueprint.
- Use the `docs/0x-*.md` deep-dives when you need to understand a topic properly.
- Use [docs/08-exam-preparation-and-mock-exam.md](docs/08-exam-preparation-and-mock-exam.md) for the study plan and mock exam.
- Use the [series README](README.md) to see how the applied research and implementation papers build on these concepts.

---

## Official syllabus map

| # | Syllabus category | Weighting | Deep-dive |
|---:|---|---:|---|
| 1 | Key ITIL terms and definitions | 30% | [01 — Key terms and service relationships](docs/01-key-terms-and-service-relationships.md) |
| 2 | The ITIL Four Dimensions of Product and Service Management | 10% | [02 — Four dimensions and PESTLE](docs/02-four-dimensions-and-pestle.md) |
| 3 | The ITIL Product and Service Lifecycle | 10% | [03 — Product and service lifecycle](docs/03-product-service-lifecycle.md) |
| 4 | The ITIL Value System | 40% | [04 — ITIL Value System](docs/04-itil-value-system.md) |
| 5 | Value stream identification, mapping, and management | 5% | [05 — Value streams](docs/05-value-streams.md) |
| 6 | ITIL and AI | 2.5% | [06 — AI and AI governance](docs/06-ai-and-ai-governance.md) |
| 7 | ITIL and other frameworks | 2.5% | [07 — ITIL and other frameworks](docs/07-itil-and-other-frameworks.md) |

> **Study priority:** categories 1 and 4 are 70% of the exam. Learn them first and deepest. The lifecycle is important conceptually but is only 10% of the exam.

---

## Section 1 — Key ITIL terms and definitions (30%)

You must be precise with vocabulary. High-value distinctions:

- **Output** is a deliverable of an activity; **outcome** is a result for a stakeholder enabled by an output.
- **Value** is perceived benefit, usefulness and importance. The value equation balances outcomes achieved and costs/risks removed against costs/risks imposed.
- **Service** enables value co-creation by facilitating outcomes the customer wants, without the customer having to manage specific costs and risks.
- **Product** is a configuration of resources designed to offer value; **digital product** is the same idea based on digital technology.
- **Service offering** may consist of goods, service actions, or access to resources.
- **Service consumer roles**: sponsor authorises budget, customer defines requirements and is accountable for outcomes, user consumes the service day to day.
- **Service relationships**: basic, cooperative, collaborative.
- **Service journey**: explore, engage, offer, agree, onboard, co-create, reflect.
- **Service quality** in v5 has four categories: **utility**, **warranty**, **experience** and **sustainability**.
- **SLA**: documented agreement defining service levels.

Full definitions, examples and a quick glossary: [01 — Key terms and service relationships](docs/01-key-terms-and-service-relationships.md).

**Sources & further reading**

- [PC-FND], [PC-SYL] — official scope and definitions.
- [EDGE] — unofficial worked examples for product/service and output/outcome.
- Applied: [XLA measurement framework](ITILV5-active-service-desk-paper.md).

---

## Section 2 — Four Dimensions of Product and Service Management (10%)

The four dimensions must be balanced; over-investing in one at the expense of the others is a classic exam scenario.

| Dimension | Focus |
|---|---|
| Organizations and People | Culture, leadership, structure, competencies, psychological safety; v5 adds "organizations, people and AI" |
| Information and Technology | Data, information, knowledge, tooling, architecture; includes the 6C AI Capability Model |
| Partners and Suppliers | Sourcing, contracts, supplier relationships, third-party risk |
| Value Streams and Processes | How work is organised and flows to create value |

External factors are **PESTLE**: Political, Economic, Social, Technological, Legal, Environmental.

Full detail: [02 — Four dimensions and PESTLE](docs/02-four-dimensions-and-pestle.md).

**Sources & further reading**

- [PC-SYL] — official assessment criteria.
- [PC-COMM-PSLM] — unofficial practitioner perspective.
- Applied: [four-layer monitoring architecture](ITILV5-active-service-desk-paper.md).

---

## Section 3 — Product and Service Lifecycle (10%)

The eight lifecycle activities are:

1. **Discover** — align roadmaps and offerings with needs and strategy
2. **Design** — create specifications and prototypes for functionality and experience
3. **Acquire** — secure the required resources
4. **Build** — develop, integrate and test components
5. **Transition** — move new or changed products/services into live use safely
6. **Operate** — run and monitor the live environment
7. **Deliver** — make services available, manage access and feedback
8. **Support** — resolve incidents and problems, restore normal operation

They are **iterative, not strictly sequential**. The Service Value Chain and Service Value System are retained in v5; the lifecycle does not simply delete them.

Full stage purposes, inputs, outputs, metrics and enabling practices: [03 — Product and service lifecycle](docs/03-product-service-lifecycle.md).

**Sources & further reading**

- [PC-SYL], [PC-NEW] — official lifecycle description.
- [PC-COMM-PSLM] — unofficial value-stream perspective.
- Applied: [PSLM feedback loop](ITILV5-Phase4-AI-Analytics.md).

---

## Section 4 — ITIL Value System (40%)

The Value System has five components:

1. **Guiding principles**
2. **Governance**
3. **Value chain**
4. **Management practices**
5. **Continual improvement**

The 7 guiding principles are: Focus on value; Start where you are; Progress iteratively with feedback; Collaborate and promote visibility; Think and work holistically; Keep it simple and practical; Optimize and automate.

Governance is **Evaluate, Direct, Monitor**. Management practices fall into two groups: **general management** and **product and service management**. Foundation requires knowing the groups, not memorising all 34 practices.

The Continual Improvement Model has 7 steps: vision, where are we now, where do we want to be, how do we get there, take action, are we getting there, keep improvements relevant.

Full detail and scenarios: [04 — ITIL Value System](docs/04-itil-value-system.md).

**Sources & further reading**

- [PC-SYL] — official assessment criteria and Bloom levels.
- [PC-FAQ] — qualification and exam context.
- Applied: [change governance](ITILV5-Change-Management-Policy-Alignment.md).

---

## Section 5 — Value stream identification, mapping, and management (5%)

- A **value stream** is the specific sequence of activities an organisation uses to create and deliver a product or service.
- **Core** value streams deliver directly to external consumers; **enabling** value streams support internal customers.
- **Value stream mapping** is a technique for visualising and analysing flow. **Value stream management** is the ongoing discipline of improving it.
- **Complexity thinking** means adapting the workflow to the situation rather than forcing one rigid process onto all work.

Full worked example: [05 — Value streams](docs/05-value-streams.md).

**Sources & further reading**

- [PC-SYL] — official definitions and elements of a value stream map.
- [EDGE] — unofficial "mapping is a photo, management is a movie" analogy.
- Applied: [IASD workflow](ITILV5-active-service-desk-paper.md).

---

## Section 6 — ITIL and AI (2.5%)

The **ITIL AI Capability Model (6C)** is a functional taxonomy inside the Information and Technology dimension:

| C | Capability | Meaning |
|---|---|---|
| Creation | Generate | New content, code, designs or configurations |
| Curation | Organise | Filter, maintain and improve information quality |
| Clarification | Explain | Make intent and meaning explicit from ambiguous input |
| Cognition | Reason | Analyse patterns, predict and support decisions |
| Communication | Interact | Natural-language interfaces, virtual agents, notifications |
| Coordination | Orchestrate | Coordinate AI and human actors across workflows |

It is **not** a maturity scale and it is **not** the same thing as the separate ITIL AI Governance extension module. AI adoption raises data governance, ethics, accountability and human-oversight obligations.

Full detail: [06 — AI and AI governance](docs/06-ai-and-ai-governance.md).

**Sources & further reading**

- [PC-SYL], [PC-FAQ] — official Foundation scope and extension-module status.
- [PC-COMM-AI] — unofficial 6C/governance context.
- Applied: [AI model governance](ITILV5-Phase4-AI-Analytics.md).

---

## Section 7 — ITIL and other frameworks (2.5%)

- **DevOps** and ITIL are complementary: ITIL defines the governance and control requirements; DevOps supplies technical and cultural practices to meet them quickly.
- **PRINCE2** manages temporary projects; ITIL manages ongoing service management. PRINCE2 delivers the change; ITIL runs what it creates.
- Agile, Lean and DevOps share ITIL's emphasis on value, collaboration, iterative progress and continual improvement.

Full detail: [07 — ITIL and other frameworks](docs/07-itil-and-other-frameworks.md).

**Sources & further reading**

- [PC-SYL] — official assessment criteria.
- [EDGE] — unofficial explanation of framework complementarity.
- Applied: [DevOps concepts in Build](ITIL_v5-Custom-Software-Implementation.md).

---

## Certification pathway

| Qualification | Route |
|---|---|
| ITIL Foundation (Version 5) | Entry point for all learners |
| ITIL Foundation Bridge | Upgrade route for ITIL 4 Foundation holders |
| ITIL Practice Manager | Foundation + one of MSF / PIC / CAI + Transformation |
| ITIL Managing Professional | Foundation + Product + Service + Experience + Transformation |
| ITIL Strategic Leader | Foundation + Strategy + Transformation |
| ITIL AI Governance | Extension module; no designation link |
| ITIL Master (Version 5) | Achieve PM, MP and SL |

Transformation is core to every designation and is only taken once. ITIL 4 remains available while v5 is phased in. See [PC-FAQ] and [PC-BRIDGE].

---

## Study plan

| Week | Focus | Hub sections |
|---|---|---|
| 1 | Key terms and Value System | 1 and 4 |
| 2 | Four dimensions, lifecycle, value streams | 2, 3 and 5 |
| 3 | AI, other frameworks, mock exams | 6, 7 and [exam prep](docs/08-exam-preparation-and-mock-exam.md) |

Detailed plan, question bank and answer rationales: [docs/08-exam-preparation-and-mock-exam.md](docs/08-exam-preparation-and-mock-exam.md).

---

## Applied series map

| Framework topic | Applied paper |
|---|---|
| Lifecycle and experience measurement | [Active Service Desk](ITILV5-active-service-desk-paper.md) |
| Build, supplier and asset context | [Custom Software Implementation](ITIL_v5-Custom-Software-Implementation.md) |
| Change Enablement and governance | [Change Management and Policy Alignment](ITILV5-Change-Management-Policy-Alignment.md) |
| Monitoring, incident and remediation tooling | [Jira and Intune Integration](ITILV5-Jira-Intune-Integration.md) |
| Lifecycle, XLA and AI operations | [Phase 4 AI and Analytics](ITILV5-Phase4-AI-Analytics.md) |
| Platform architecture and data governance | [Unified Platform Architecture](ITILV5-Unified-Platform-Architecture.md) |

---

## Quick glossary

| Term | Definition |
|---|---|
| **AI Capability Model (6C)** | Creation, Curation, Clarification, Cognition, Communication, Coordination |
| **Continual Improvement Model** | Seven-step structured improvement loop |
| **Core value stream** | Value stream delivering directly to an external consumer |
| **Customer** | Defines requirements and is accountable for outcomes |
| **Digital product** | Organisation resources based on digital technology, designed to offer value |
| **Enabling value stream** | Value stream supporting an internal customer |
| **Governance** | Evaluate, Direct, Monitor |
| **Incident** | Unplanned interruption or reduction in service quality |
| **Known error** | Problem with a documented root cause and workaround |
| **Outcome** | Result for a stakeholder enabled by one or more outputs |
| **Output** | Tangible or intangible deliverable of an activity |
| **PESTLE** | Political, Economic, Social, Technological, Legal, Environmental factors |
| **Problem** | Cause, or potential cause, of one or more incidents |
| **Service** | Means of enabling value co-creation by facilitating outcomes customers want |
| **Service offering** | Description of services, actions or access to resources for a consumer group |
| **SLA** | Documented agreement defining service levels |
| **Sponsor** | Authorises budget for the service |
| **User** | Consumes the service day to day |
| **Value** | Perceived benefits, usefulness and importance |
| **Value stream** | Specific set of activities used to create and deliver a product or service |
| **Warranty** | Fit for use |

---

## Global sources

Canonical source list and editorial rules: [docs/REFERENCES.md](docs/REFERENCES.md).

Primary sources:

- PeopleCert — [ITIL Foundation (Version 5)](https://www.peoplecert.org/browse-certifications/it-governance-and-service-management/ITIL-1/itil-5-foundation-version-50-4154)
- PeopleCert — [ITIL FAQ](https://www.peoplecert.org/help-and-support/faq-itil)
- PeopleCert — [New ITIL Explained](https://www.peoplecert.org/news-and-announcements/itil-version-5-explained)
- PeopleCert — [Foundation Bridge](https://www.peoplecert.org/browse-certifications/it-governance-and-service-management/ITIL-1/itil-foundation-bridge-version-5-4158)

*Verified: 2026-11-23. Framework facts in this repository must match [docs/REFERENCES.md](docs/REFERENCES.md).*
