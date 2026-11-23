# The ITIL Value System

The ITIL Value System is the organising model for how an organisation creates, delivers and sustains value. It is the largest Foundation topic at 40% of the exam, and it explains how strategy, control, people, practices and improvement work together. This guide follows the official Version 5 syllabus; the syllabus is the only authority for exam facts.

## Exam context

| Item | Detail |
|---|---|
| Syllabus category | 4 — The ITIL Value System |
| Weighting | 40% of ITIL Foundation (Version 5), the highest-weighted category |
| Bloom balance | Across the exam: 40% BL1 recall, 60% BL2 understand/explain |
| Governing body | PeopleCert; AXELOS is the earlier publishing lineage, not the v5 governing body |

Expect scenario questions: which principle applies, whether an action is governance or management, which term fits an incident record, or which improvement step is being performed. Definitions alone are not enough.

Practical revision approach:

- Learn the five component names and the seven principle names first; these are reliable BL1 marks.
- Spend most of your time on BL2 scenarios: match the situation to the principle, governance activity, term or improvement step.
- When two options look plausible, prefer the one that protects value, uses evidence and keeps the system simple.

## The five components

| Component | Role in the Value System | What exam questions test |
|---|---|---|
| Guiding principles | General guidance for decisions and behaviour in every situation | Recognising the intent of each principle and applying it to a scenario |
| Governance | The mechanisms by which an organisation is directed and controlled | Evaluate, Direct, Monitor; governance versus management |
| Value chain | The set of activities that converts inputs into value | Definition, key terms and relationship to value streams |
| Management practices | The reusable organisational capabilities that put the other components into action | The two groups, their purpose, measures and interconnections |
| Continual improvement | The structured loop that keeps the whole system relevant and effective | All seven steps of the Continual Improvement Model |

No component works in isolation. Principles shape governance decisions; governance sets direction for the value chain; practices execute the work; improvement uses evidence from that work to reset direction.

## Guiding principles

A guiding principle is a recommendation that guides an organisation in all types of situations. Principles are not rigid rules, they are applied together, and they must be adapted to context.

| # | Principle | One-line intent | Short scenario |
|---:|---|---|---|
| 1 | Focus on value | Judge every decision by the value it creates for the organisation and its customers. | Choose the patching change that reduces user downtime over a new dashboard that only looks impressive. |
| 2 | Start where you are | Assess and build on existing capabilities, processes and tools rather than discarding them. | Improve the current incident form and CMDB before proposing a new ITSM platform. |
| 3 | Progress iteratively with feedback | Work in small, inspectable increments and use real feedback to adjust direction. | Pilot automated printer remediation on one floor, review incident data, then expand. |
| 4 | Collaborate and promote visibility | Work across teams and make work, status and risks visible to those who need them. | Run a shared daily stand-up with the service desk, endpoint team and supplier using one open board. |
| 5 | Think and work holistically | Consider the whole system, all four dimensions and the full service journey. | Investigate recurring point-of-sale failures across hardware, network, process and supplier terms together. |
| 6 | Keep it simple and practical | Use the smallest amount of process and tooling that achieves the outcome; remove waste. | Replace a twelve-step approval chain with a pre-approved standard change for a low-risk update. |
| 7 | Optimize and automate | Streamline the work first, then automate what is repeatable, with suitable human oversight. | Standardise the access request form, then automate provisioning with defined approvals and audit trails. |

## Governance

Governance is how an organisation is directed and controlled. It operates at every level, from the whole enterprise down to a service or team, and it is expressed through three activities: **Evaluate, Direct and Monitor (EDM)**.

| Activity | Question it answers | Typical example |
|---|---|---|
| Evaluate | Where are we, what is working, and what risks or opportunities exist? | Audit findings, performance and XLA reviews, compliance assessments, risk registers. |
| Direct | What should we do, and who is empowered to decide? | Strategy, policies, priorities, budgets, change authority and escalation routes. |
| Monitor | Are we following the direction and achieving the intended results? | Dashboards, service reviews, control checks, variance reports and corrective action. |

Governance and management are different. Governance decides whether the organisation is doing the right things and sets the boundaries; management delivers the work within those boundaries. Monitor detects variance and triggers Evaluate and Direct again, so EDM is a loop, not a one-off event. Organisational change management and change enablement are management activities that operate inside the governance framework.

Governance arrangements are usually visible in policies, decision matrices, delegations of authority and assurance reports. Their purpose is to make authority explicit and to close the loop when performance or risk drifts away from the intended direction.

## Value chain

A value chain is the set of activities an organisation performs to create and deliver products and services and realise value. In Version 5 the **Service Value Chain is retained** as the organisation's operating engine within the Value System; it does not disappear in favour of the lifecycle.

A value chain is the general model of activities; a **value stream** is the specific sequence of activities an organisation uses to create and deliver a particular product or service. Many value streams can use the same value-chain activities in different orders.

### Key terms from the syllabus

| Term | Meaning | Watch for |
|---|---|---|
| Event | A change of state that has significance for the management of a service or configuration item. | Normal, warning and exception events all exist; an event is not automatically an incident. |
| Incident | An unplanned interruption to a service or a reduction in its quality. | The goal is rapid restoration of normal operation. |
| Event versus incident | An event is a change of state; an incident is a specific unplanned negative impact on service. | Do not label every alert as an incident. |
| Service request | A formal user request for access, information, a standard change or other agreed provision. | It is planned demand, not a failure; handle it through a different flow from incidents. |
| Problem | The cause, or potential cause, of one or more incidents. | It is the cause, not the symptom the user experiences. |
| Error | A fault, defect or mistake in a product, component, data or process that can lead to an incident. | An error may exist before any incident is raised. |
| Known error | A problem with a documented root cause and a documented workaround. | A permanent fix may still be pending; it remains a problem. |
| Release | One or more changes to a product or service that are designed to be deployed together. | Release is what is made available; deployment is the act of putting it into an environment. |
| Test | An activity that checks whether an item meets its specified requirements and is fit for use. | Test evidence supports release and change decisions. |
| CI/CD | Continuous integration merges code frequently with automated builds and tests; continuous delivery or deployment automates preparation or release of validated changes. | "CD" may mean delivery or deployment; check the context, and simplify before automating. |
| Reliability | The ability of a product or service to perform its required functions without failure under stated conditions for an agreed period. | Commonly expressed through availability, failure rate or mean-time-between-failure measures. |
| SRE | Site Reliability Engineering: applying software engineering to operations using reliability targets, error budgets and automation. | Complementary to ITIL; not a replacement for service management. |
| Observability | The ability to infer the internal state of a system from its external outputs such as logs, metrics and traces. | Broader than monitoring: it lets teams ask new questions of a system. |
| Disaster | A sudden unplanned event causing significant damage, loss or disruption that needs recovery beyond normal incident handling. | Triggers continuity and disaster recovery arrangements. |
| Operating model | How the organisation structures and delivers its products and services: the arrangement of people, processes, technology, suppliers and governance. | Use it to clarify who does what and where decisions are made. |
| Product specification | A documented description of a product's requirements, features, constraints and acceptance criteria. | The bridge from Discover and Design into Build. |
| Product prototype | An early, often simplified model or example of a product used to validate requirements, usability and experience. | Supports feedback before full-scale build. |

### Problem, error and known error distinguished

| Term | What it is | Relationship to the others |
|---|---|---|
| Incident | Unplanned interruption or reduction in service quality | The symptom that users notice |
| Error | A fault or defect in a component, data or process | May cause one or more incidents; may be found without any incident |
| Problem | The cause, or potential cause, of one or more incidents | The investigated cause behind incidents |
| Known error | A problem whose root cause is documented and which has a workaround | A problem at a mature stage of understanding |

An error is not automatically a problem record, a problem may not have a single error, and a known error is still a problem. Workarounds restore service; the permanent fix is managed later through normal change and release paths.

## Management practices

### The two groups

Management practices are organisational capabilities that turn principles, governance decisions and value-chain design into repeatable action. Version 5 recognises two groups only.

| Group | Focus | Illustrative examples |
|---|---|---|
| General management practices | Broad management disciplines used across the whole organisation | Strategy Management, Portfolio Management, Risk Management, Information Security Management, Knowledge Management, Measurement and Reporting, Organizational Change Management, Supplier Management, Workforce and Talent Management |
| Product and service management practices | Disciplines directly involved in creating, delivering and supporting offerings | Service Desk, Incident Management, Problem Management, Change Enablement, Release Management, Deployment Management, Service Request Management, Service Level Management, Availability Management, Capacity and Performance Management, IT Asset Management |

The examples are illustrative. Foundation requires knowing the two groups, not memorising a full roster or an exact number of practices in either group.

### Role in the Value System

Practices execute the work of the value chain and the lifecycle, provide the control points that governance relies on, and generate the evidence used by continual improvement. They interface with one another: incident data feeds problem work, problem decisions feed change enablement, and change outcomes feed monitoring and service level review. No single practice creates value on its own.

### Practice guide structure and benefits

The official practice guides are the authority for detailed content. In general, a practice guide sets out:

- **Purpose and scope:** why the practice exists and what it covers.
- **Activities and methods:** the work performed and how it is carried out.
- **Roles and responsibilities:** who is accountable, who contributes and who approves.
- **Inputs, outputs and value:** what the practice consumes and what it delivers.
- **Measures:** metrics, KPIs and critical success factors used to manage it.
- **Interfaces:** hand-offs and dependencies with other practices.
- **Challenges and risks:** common pitfalls and the controls that address them.

Benefits include a shared vocabulary, consistent execution, clearer accountability, faster onboarding, easier integration across teams and tools, and a stable baseline for improvement.

### Metrics and critical success factors

A **metric** is a measure used to manage and demonstrate performance. A **KPI** is a metric linked to a specific goal or target. A **critical success factor (CSF)** is something that must be in place for an objective or practice to succeed.

| Practice | Example CSF | Example metric or KPI |
|---|---|---|
| Incident Management | Restore service quickly with minimal business impact | Mean time to restore; percentage resolved within SLA |
| Problem Management | Remove recurrence and reduce repeat impact | Number of recurring incidents; known errors with documented workarounds |
| Change Enablement | Control change without unnecessary delay | Change failure rate; standard changes completed without incident |
| Service Request Management | Fulfil agreed, repeatable demand predictably | Fulfilment time against target; percentage auto-approved within policy |
| Supplier Management | Third parties deliver agreed value and continuity | Supplier SLA attainment; supplier-related major incident count |

## Continual Improvement Model

The Continual Improvement Model is a seven-step loop used at organisational, team and practice level. It is not a one-off project plan and it does not have to be entered at step 1 every time.

| Step | Guiding question | Practical check |
|---:|---|---|
| 1. What is the vision? | What outcome are we trying to achieve, and why does it matter? | Vision linked to business value and customer experience. |
| 2. Where are we now? | What is the current state, and what evidence do we have? | Honest baseline from metrics, reviews, audits and feedback. |
| 3. Where do we want to be? | What measurable improvement will show that we succeeded? | Targets with scope, measures and a time frame. |
| 4. How do we get there? | What initiatives, priorities, owners and resources will close the gap? | Prioritised plan with risks, dependencies and change authority. |
| 5. Take action. | What happens next, and who owns it? | Assigned actions, dates, communication, training and authorised changes. |
| 6. Are we getting there? | Are the measures moving, and did we create new problems? | Compare with the baseline; review feedback and unintended consequences. |
| 7. How do we keep the improvements relevant? | How do we sustain and adapt the improvement as context changes? | Standardise, embed in practices and metrics, and schedule review. |

Steps 6 and 7 feed back into the earlier steps, closing the loop. Improvement is therefore both a Value System component and an ongoing property of every other component.

## Common exam traps

- Treating guiding principles as rules to quote rather than guidance to adapt; "Start where you are" does not mean never change, and "Optimize and automate" does not mean automate before simplifying.
- Assuming governance means day-to-day management; governance is Evaluate, Direct, Monitor.
- Forgetting that Monitor feeds back into Evaluate and Direct.
- Confusing a value chain with a value stream: the chain is the general model, the stream is a specific sequence for a scenario.
- Assuming the Service Value Chain was removed in v5; it is retained.
- Confusing event with incident, or service request with incident.
- Mixing up problem, error and known error: problem is the cause, error is the defect, known error has a documented cause and workaround.
- Thinking SRE or observability replaces ITIL practices; they complement them.
- Claiming an exact number of management practices; Foundation requires the two groups, not counts.
- Treating the 6C AI Capability Model as a Value System component. It is Creation, Curation, Clarification, Cognition, Communication, Coordination, and it sits inside the Information and Technology dimension.
- Reading the seven improvement steps as a strictly linear plan with a final end.
- Forgetting that PeopleCert, not AXELOS, governs ITIL v5.

## Self-check questions

1. Name all five components of the ITIL Value System.
2. List all seven guiding principles and give one scenario for any three of them.
3. What question does each of Evaluate, Direct and Monitor answer?
4. Why is governance not the same as management?
5. Distinguish a value chain from a value stream.
6. Define event, incident and service request, and explain how they differ.
7. Distinguish problem, error and known error with a short example.
8. Name the two groups of management practices and explain why practice counts should not be memorised.
9. What would you expect to find in a practice guide, and what is a critical success factor?
10. State all seven steps of the Continual Improvement Model and explain why step 7 matters.

Answer key: 1 principles, governance, value chain, practices, continual improvement; 2 see the guiding principles table; 3 where are we/what do we do/are we on track; 4 direction and control versus execution; 5 general model versus specific sequence; 6 state change versus unplanned impact versus planned demand; 7 cause versus defect versus documented cause plus workaround; 8 general management and product and service management; 9 purpose, activities, roles, measures, interfaces, challenges; 10 see the model table, step 7 sustains relevance.

## Applied in this repo

| Paper | How it applies |
|---|---|
| [Change Management and Policy Alignment](../ITILV5-Change-Management-Policy-Alignment.md) | Shows governance in action through policy gap analysis, change authority, standard changes and phased control gates. |
| [Jira and Intune Integration](../ITILV5-Jira-Intune-Integration.md) | Demonstrates practices working together: event and incident handling, problem records, remediation and monitoring evidence. |

## Sources & further reading

- [PC-SYL] — official syllabus: five components, principle names, EDM, value-chain terms, practice groups and the seven-step model.
- [PC-FND] — official Foundation scope and eBook: <https://www.peoplecert.org/browse-certifications/it-governance-and-service-management/ITIL-1/itil-5-foundation-version-50-4154>.
- [PC-FAQ] — official qualification and exam context: <https://www.peoplecert.org/help-and-support/faq-itil>.
- [PC-NEW] — official explanation of Version 5 innovations: <https://www.peoplecert.org/news-and-announcements/itil-version-5-explained>.
- [PC-COMM-AI] — unofficial Community context for the 6C AI Capability Model.
- [EDGE] — unofficial worked examples and practice questions.
- Canonical rules and full source list: [REFERENCES.md](REFERENCES.md).

Verified: 2026-11-23. Framework facts must match [canonical sources](REFERENCES.md).
