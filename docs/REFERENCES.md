# Canonical Sources and Editorial Rules

This file is the single source of truth for factual claims about ITIL (Version 5) in this repository. It was verified on **2026-11-23**.

If any paper in this repository conflicts with this file, the paper is wrong and should be corrected.

---

## 1. Source hierarchy

| Priority | Source type | Use for | Examples |
|---|---|---|---|
| 1 | PeopleCert official publications and pages | Exam format, syllabus, qualification scheme, official terminology | ITIL Foundation (Version 5) certification page; ITIL FAQ; official syllabus v5.0 (February 2026); "New ITIL Explained" |
| 2 | PeopleCert Community articles | Interpretation and practitioner context only; label as unofficial | Community blogs and event pages by named authors |
| 3 | Reputable third-party training/explainer sites | Pedagogical explanation and worked examples only; never as authority for exam facts | ITSM.tools, EdgeSet, other accredited-provider material |
| 4 | This repository's applied papers | Implementation context only; never as authority for framework facts | `ITILV5-active-service-desk-paper.md`, `ITILV5-Phase4-AI-Analytics.md`, etc. |

Do **not** link to third-party hosted copies of the official syllabus PDF. The PDF is copyrighted and marked "view only – not for redistribution". Link to the official PeopleCert product page instead.

---

## 2. Primary sources

| Ref | Source | URL | Used for |
|---|---|---|---|
| [PC-FND] | PeopleCert — ITIL Foundation (Version 5) certification page | <https://www.peoplecert.org/browse-certifications/it-governance-and-service-management/ITIL-1/itil-5-foundation-version-50-4154> | Exam entry point, Foundation scope, Foundation Bridge, official eBook |
| [PC-FAQ] | PeopleCert — ITIL FAQ | <https://www.peoplecert.org/help-and-support/faq-itil> | Qualification scheme, exam formats, self-study rules, non-native speaker extra time |
| [PC-NEW] | PeopleCert — New ITIL Explained for Certified Professionals | <https://www.peoplecert.org/news-and-announcements/itil-version-5-explained> | Key innovations, phased release, continuity from ITIL 4 |
| [PC-BRIDGE] | PeopleCert — ITIL Foundation Bridge (Version 5) | <https://www.peoplecert.org/browse-certifications/it-governance-and-service-management/ITIL-1/itil-foundation-bridge-version-5-4158> | Upgrade route for ITIL 4 Foundation holders |
| [PC-SYL] | PeopleCert — ITIL Foundation (Version 5) Syllabus v5.0, February 2026 | Available from the official certification page / learner account | Syllabus categories, assessment criteria, Bloom levels, exam weighting |

---

## 3. Secondary sources (clearly labelled unofficial)

| Ref | Source | URL | Used for |
|---|---|---|---|
| [PC-COMM-AI] | PeopleCert Community — AI Governance in Service Management (2026-05-12) | <https://community.peoplecert.org/public/clubs/itil/blogs/ai-governance-in-service-management> | 6C model and AI governance context |
| [PC-COMM-PSLM] | PeopleCert Community — ITIL (Version 5): A Value Stream Perspective (2026-02-16) | <https://community.peoplecert.org/public/clubs/itil/blogs/itil-version-5-a-value-stream-perspective> | Lifecycle and value stream interpretation |
| [EDGE] | EdgeSet — ITIL Foundation V5 Study Guide | <https://www.edgeset.dev/itil-5/> | Pedagogical explanation, worked examples, practice questions |
| [ITSMTOOLS] | ITSM.tools — ITIL (Version 5) Explained | <https://itsm.tools> | General explainer material |

---

## 4. Canonical facts

### 4.1 Exam

- 40 multiple-choice questions, one correct answer each.
- 60 minutes; 25% extra time for candidates sitting in a non-native language (75 minutes in English for eligible candidates) [PC-FAQ].
- Closed book; pass mark 65% (26/40).
- Exam code: ITILFND V5.

### 4.2 Official syllabus categories and weighting [PC-SYL]

| Category | Weighting |
|---|---:|
| 1. Key ITIL terms and definitions | 30.0% |
| 2. The ITIL Four Dimensions of Product and Service Management | 10.0% |
| 3. The ITIL Product and Service Lifecycle | 10.0% |
| 4. The ITIL Value System | 40.0% |
| 5. Value stream identification, mapping, and management | 5.0% |
| 6. ITIL and AI | 2.5% |
| 7. ITIL and other frameworks | 2.5% |

Bloom level split: 40% BL1 (recall/define), 60% BL2 (understand/explain).

### 4.3 Qualification scheme [PC-FAQ]

- Entry: ITIL Foundation (Version 5); ITIL 4 Foundation holders can take Foundation Bridge.
- ITIL Practice Manager: Foundation + one Practice Manager module + Transformation. Modules are:
  - **MSF** — Monitor, Support and Fulfil
  - **PIC** — Plan, Implement and Control
  - **CAI** — Collaborate, Assure and Improve
- ITIL Managing Professional: Foundation + Product + Service + Experience + Transformation.
- ITIL Strategic Leader: Foundation + Strategy + Transformation.
- Transformation is core to every designation and only needs to be taken once.
- ITIL AI Governance (Version 5) is an extension module, not linked to any designation.
- Achieving PM, MP and SL leads to ITIL Master (Version 5).
- ITIL 4 extension modules are no longer part of the v5 scheme; ITIL 4 remains available while the v5 rollout continues.

### 4.4 Models and terminology

- **Product and Service Lifecycle** (also called the unified lifecycle / PSLM in this repo): eight iterative activities — Discover, Design, Acquire, Build, Transition, Operate, Deliver, Support. They are not strictly sequential. The Service Value Chain and Service Value System remain part of the framework.
- **Four Dimensions of Product and Service Management**: Organizations and People; Partners and Suppliers; Information and Technology; Value Streams and Processes. External influences: PESTLE (Political, Economic, Social, Technological, Legal, Environmental).
- **ITIL Value System components**: guiding principles, governance, value chain, management practices, continual improvement.
- **Governance activities**: Evaluate, Direct, Monitor.
- **7 guiding principles**: Focus on value; Start where you are; Progress iteratively with feedback; Collaborate and promote visibility; Think and work holistically; Keep it simple and practical; Optimize and automate.
- **Continual Improvement Model**: 7 steps — What is the vision? Where are we now? Where do we want to be? How do we get there? Take action. Are we getting there? How do we keep the improvements relevant?
- **6C AI Capability Model** (inside the Information and Technology dimension): **Creation, Curation, Clarification, Cognition, Communication, Coordination**. It is a functional taxonomy, not a maturity ladder. Do not confuse it with the separate ITIL AI Governance extension.
- **Practice groups**: general management practices and product and service management practices. Foundation requires knowing the two groups, not memorising individual practices. Do not assert exact group counts unless quoting the official book.

### 4.5 Incorrect terminology to remove from this repository

| Incorrect | Correct |
|---|---|
| "6C = Control, Compliance, Culture, Competence, Communication, Continual Improvement" | 6C = Creation, Curation, Clarification, Cognition, Communication, Coordination |
| "6C AI Governance Model" when referring to the capability taxonomy | "ITIL AI Capability Model (6C)" |
| "five-stage PSLM with Improve" | Eight-stage Product and Service Lifecycle |
| "SVX" as an official Practice Manager module | CAI (Collaborate, Assure and Improve) |
| "Axelos is the governing body of ITIL v5" | PeopleCert; AXELOS is the earlier trademark/publishing lineage |
| Exam weighting 20/30/15/20/10/5 | Official 30/10/10/40/5/2.5/2.5 |

---

## 5. Editorial rules for new and updated documents

1. Every section that makes framework claims ends with a short **Sources & further reading** block: official source first, then secondary, then internal repo links.
2. Label unofficial sources explicitly.
3. Use relative Markdown links for internal documents and `<URL>` for external sources.
4. Include a "Verified: YYYY-MM-DD" line in the document footer.
5. Prefer "official syllabus" over numbers remembered from training sites.
6. When a concept is applied rather than defined, link to the relevant repo paper instead of duplicating implementation detail.
