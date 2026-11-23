# ITIL (Version 5) and Other Frameworks

## 1. Scope and exam relevance

| Item | Detail |
|---|---|
| Syllabus category | 7. ITIL and other frameworks |
| Official weighting | 2.5% of the Foundation exam (1 mark of 40) |
| Governing body | PeopleCert governs ITIL v5 |
| AXELOS | Earlier trademark and publishing lineage, not the governing body of ITIL v5 |
| Expected depth | Understand how ITIL relates to neighbouring frameworks; detailed PRINCE2, Agile or Lean method knowledge is not examined |
| Primary source | [PC-SYL] and [PC-FND] |

This category is small but conceptually useful. It checks that you can place ITIL (Version 5) alongside the methods used around it, rather than treating the frameworks as rivals. The exam asks about relationships, handoffs and shared principles; it does not ask you to recall another framework's document names, roles or certification levels.

PeopleCert is the authority for ITIL v5. If a source describes AXELOS as the governing body of ITIL v5, that source is out of date. See [REFERENCES.md](REFERENCES.md) for the canonical correction table.

## 2. What each framework is for

| Framework | Primary purpose | Typical question it answers | Natural scope |
|---|---|---|---|
| ITIL (Version 5) | Guidance for product and service management that enables value co-creation | How do we create, deliver, support and continually improve products and services? | Ongoing products and services |
| DevOps | Cultural and technical practices that unite development and operations | How do we deliver small changes quickly and reliably with fast feedback? | Software delivery and operations |
| PRINCE2 | A structured, stage-controlled project management method | Is this temporary venture still justified and under control? | Temporary projects with a defined start and end |
| Agile | An iterative, incremental approach to developing products | How do we adapt to changing needs through short feedback cycles? | Product development |
| Lean | A way of thinking about flow, waste and value | How do we maximise value while removing waste from a value stream? | Any value stream or process |

ITIL is guidance, not a law or a tool. It describes what good product and service management should achieve and offers practices, principles and governance to help. Other frameworks can be used to implement parts of that guidance without changing the ITIL concepts or terminology used in the exam.

## 3. ITIL and DevOps

### 3.1 The relationship

DevOps brings development and operations together through shared ownership, automation, continuous integration and delivery, and rapid feedback. ITIL defines the governance, control and value focus; DevOps supplies technical and cultural practices that satisfy those requirements at speed. The two are **complementary**, not alternatives.

A useful exam sentence: ITIL says *what* must be governed and *why*; DevOps describes *how* teams can move quickly while keeping control.

### 3.2 Where the practices meet

| ITIL v5 concept | DevOps counterpart | Exam-safe interpretation |
|---|---|---|
| Focus on value | Customer-centred delivery, fast feedback | Both judge work by outcomes, not by activity volume |
| Progress iteratively with feedback | Small batches, continuous integration and delivery | Frequent feedback reduces risk and rework |
| Change Enablement | Peer review, automated testing, standard changes | Control can be built into the pipeline rather than bypassed |
| Monitoring and Event Management | Telemetry, alerting, observability | Reliable information is needed to detect and respond to problems |
| Incident resolution and continual improvement | Shared ownership, blameless learning, remediation | Restore service, then learn and prevent recurrence |
| Optimize and automate | Infrastructure as code, automated deployment | Automation removes toil when the process is already sound |

### 3.3 What ITIL does not require

- ITIL does not mandate a particular tool, pipeline or deployment technology.
- ITIL does not require heavy approval bodies for every change; risk-proportionate control is the intent.
- ITIL does not reject iterative or automated working.
- DevOps is not simply the name of a team, and adopting a tool is not the same as adopting DevOps.

## 4. ITIL and PRINCE2

### 4.1 The relationship

PRINCE2 (PRojects IN Controlled Environments) manages **temporary** endeavours with a defined start and end. ITIL manages the **ongoing** products and services that result. The standard exam phrasing is: PRINCE2 delivers the change; ITIL runs what it creates.

The boundary matters because a successfully closed project can still result in a poorly run service if operability, knowledge and support arrangements were not planned early.

### 4.2 The project-to-service handoff

| Project side | Service management side | What must be carried across | Risk if missed |
|---|---|---|---|
| Business case and benefits rationale | Value and outcome definition | Why the product or service exists and how success will be judged | The service is run with no clear purpose or success measure |
| Agreed requirements and acceptance criteria | Design and Build; service quality | Utility, warranty, experience and sustainability expectations | The delivered product cannot meet user or customer needs |
| Authorised change to production | Transition; Change Enablement | Approval, scheduling and rollback arrangements | Uncontrolled go-live and avoidable incidents |
| Configuration and asset information | Configuration and asset records | Accurate records of what has been delivered | Incidents are harder to diagnose and changes riskier |
| Operational knowledge, skills and support model | Operate, Deliver and Support | Runbooks, monitoring, escalation routes and support ownership | Repeated incidents and dependence on project staff |
| Benefits and lessons review | Continual improvement | Feedback on outcomes and known issues | The organisation repeats the same mistakes |

### 4.3 The practical rule

Plan the handoff during Design and Build, not at go-live. Transition is the lifecycle bridge: it validates that the new or changed product or service can be operated, supported and measured before project closure transfers responsibility to ongoing service management.

## 5. Agile and Lean complementarity

Agile and Lean are not separate exam categories, but they reinforce ITIL thinking. Foundation candidates only need the high-level links shown below.

| Approach | Core idea | ITIL connection |
|---|---|---|
| Agile | Iterative and incremental delivery with frequent feedback | Progress iteratively with feedback; Focus on value |
| Agile | Self-organising, cross-functional teams | Collaborate and promote visibility; Organizations and People dimension |
| Lean | Maximise value and remove waste | Focus on value; Keep it simple and practical |
| Lean | Optimise flow and see the whole system | Value stream mapping; Think and work holistically |

Both approaches support the view that work should be examined end to end, improved continuously and judged by the value it creates. That is consistent with the ITIL Value System and with value stream management.

## 6. Shared principles across frameworks

| Shared principle | How ITIL expresses it | How neighbouring frameworks express it |
|---|---|---|
| Value first | Focus on value | Customer-centric delivery; waste reduction |
| Iteration | Progress iteratively with feedback | Sprints, increments, short feedback loops |
| Visibility | Collaborate and promote visibility | Shared backlogs, boards and dashboards |
| Flow | Value Streams and Processes dimension | Value stream mapping; pull-based flow |
| Continuous learning | Continual improvement | Retrospectives and kaizen-style improvement |

No conflict needs to be resolved in the exam. If a question offers "ITIL versus DevOps" or "ITIL replaces Agile", the correct answer is usually the complementary one.

## 7. Common exam traps

| Trap | Correction |
|---|---|
| "PeopleCert does not govern ITIL v5." | PeopleCert governs ITIL v5; AXELOS is the earlier lineage |
| "DevOps replaces ITIL." | They are complementary: control requirements plus fast delivery practices |
| "ITIL is inherently bureaucratic and slow." | ITIL promotes proportionate control, simplicity and automation |
| "PRINCE2 manages ongoing services." | PRINCE2 manages temporary projects; ITIL manages ongoing services |
| "The project is finished, so the handoff can wait." | Operability and support must be designed in before transition and closure |
| "Agile and Lean conflict with ITIL." | They share value, iteration, flow and improvement emphases |
| "This category is large and needs deep PRINCE2 revision." | It is 2.5%, about one mark, and only tests relationships |
| "A specific tool is required for DevOps." | DevOps is a set of practices and cultural patterns, not a product |

## 8. Self-check questions

1. Which organisation governs ITIL Version 5?
2. In one sentence, state the difference between the scope of PRINCE2 and the scope of ITIL.
3. Give two examples of how DevOps practices can help meet ITIL control requirements.
4. Name three items that should cross the project-to-service handoff.
5. Which two ITIL guiding principles are most strongly echoed by Agile and Lean thinking?

### Self-check answers

| # | Answer |
|---:|---|
| 1 | PeopleCert. |
| 2 | PRINCE2 manages temporary projects with defined start and end; ITIL manages ongoing products and services. |
| 3 | Automated testing and peer review for Change Enablement; telemetry and monitoring for incident detection and learning. |
| 4 | Any three of: business rationale, requirements and acceptance criteria, change authorisation, configuration information, operational knowledge, benefits and lessons feedback. |
| 5 | Progress iteratively with feedback, and Focus on value; Keep it simple and practical and Think and work holistically are also acceptable. |

## 9. Applied in this repo

- [Custom Software for Recurring Issue Tracking](../ITIL_v5-Custom-Software-Implementation.md) — build-stage automation, monitoring hooks and tooling choices.
- [Jira Service Management and Microsoft Intune Integration](../ITILV5-Jira-Intune-Integration.md) — operational handoff into incidents, problems and remediation.
- [Foundation hub](../ITIL_Version5_Training_Document.md) — official syllabus map and Section 7 summary.
- [Product and service lifecycle](03-product-service-lifecycle.md) — the Transition activity as the project-to-service bridge.
- [ITIL Value System](04-itil-value-system.md) — principles and continual improvement behind the shared-principles table.
- [Value streams](05-value-streams.md) — Lean flow concepts in an ITIL context.

## 10. Sources & further reading

- [PC-SYL] — official syllabus v5.0 (February 2026), category 7 assessment criteria. Available via the official certification page: <https://www.peoplecert.org/browse-certifications/it-governance-and-service-management/ITIL-1/itil-5-foundation-version-50-4154>
- [PC-FND] — PeopleCert ITIL Foundation (Version 5): <https://www.peoplecert.org/browse-certifications/it-governance-and-service-management/ITIL-1/itil-5-foundation-version-50-4154>
- [PC-NEW] — PeopleCert, New ITIL Explained: <https://www.peoplecert.org/news-and-announcements/itil-version-5-explained>
- [EDGE] — *unofficial* pedagogical explanation of framework complementarity: <https://www.edgeset.dev/itil-5/>
- [ITSMTOOLS] — *unofficial* general explainer: <https://itsm.tools>
- Canonical corrections and source hierarchy: [REFERENCES.md](REFERENCES.md)

Verified: 2026-11-23. Framework facts must match [canonical sources](REFERENCES.md).
