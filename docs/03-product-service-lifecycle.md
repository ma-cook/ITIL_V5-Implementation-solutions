# The ITIL Product and Service Lifecycle

The Product and Service Lifecycle describes the work needed to take an idea from a real need to a live offering and its ongoing support. In Version 5 it is presented as eight iterative activities, not a one-way waterfall, and it sits alongside the Service Value Chain (SVC) and the ITIL Value System rather than replacing them.

## Exam context

| Item | Detail |
|---|---|
| Syllabus category | 3 — The ITIL Product and Service Lifecycle |
| Weighting | 10% of ITIL Foundation (Version 5) |
| Bloom balance | Across the exam: 40% BL1 recall, 60% BL2 understand/explain |
| Governing body | PeopleCert; the official v5.0 syllabus is the only authority for exam facts |

Concentrate on the purpose of each activity, what flows between activities, and why iteration matters. You are not expected to memorise a fixed sub-process list for every stage.

Revise the lifecycle as a map of decisions and hand-offs, not as a list of names to recite.

## The eight activities at a glance

| # | Activity | Core purpose | Typical orientation |
|---:|---|---|---|
| 1 | Discover | Find real needs and decide what is worth pursuing | Product-leaning |
| 2 | Design | Turn needs into specifications and prototypes | Product-leaning |
| 3 | Acquire | Obtain the resources needed to build and run the offering | Product-leaning |
| 4 | Build | Develop, integrate and test components | Product-leaning |
| 5 | Transition | Move the new or changed offering into live use safely | Bridge between product and service |
| 6 | Operate | Run and monitor the live environment | Service-leaning |
| 7 | Deliver | Make the offering available and fulfil consumer requests | Service-leaning |
| 8 | Support | Restore normal operation and handle demand from consumers | Service-leaning |

The orientation column describes a tendency, not a rule. Service considerations must be designed in early, and product changes continue after go-live.

## Lifecycle flow and feedback loops

```mermaid
flowchart LR
    D[Discover] --> DE[Design] --> A[Acquire] --> B[Build]
    B --> T[Transition] --> O[Operate] --> L[Deliver] --> S[Support]
    S -. demand, incidents, experience .-> D
    S -. recurring faults, known errors .-> B
    O -. performance and capacity data .-> DE
    L -. usage and XLA results .-> D
    T -. release lessons .-> B
```

Read the straight arrows as the usual direction of work and the dotted arrows as feedback. A stage can be revisited at any point: monitoring may reopen Design, a failed release may reopen Build, and support trends may reopen Discover. That is why the model is iterative rather than strictly linear.

## Product and service duality

| Earlier stages | Later stages |
|---|---|
| Emphasis on the product: specification, prototype, components, licences and architecture | Emphasis on the service: availability, access, fulfilment, incidents and experience |
| Value is being shaped and promises are being defined | Promises are being kept, measured and adjusted |
| Decisions are forward-looking and scenario-based | Decisions are evidence-based, using live data and feedback |

A digital product and the service built around it are managed together. A defect found in Support may require a product change in Build; a service-level goal set in Discover constrains the design. Treating the two sides as separate worlds is a common source of poor outcomes.

## Activity detail

The practices named below are examples of enablers, not a compulsory checklist. Foundation requires knowing the two practice groups (general management and product and service management), not memorising a roster; see [04 — ITIL Value System](04-itil-value-system.md).

### 1. Discover

| Aspect | Detail |
|---|---|
| Purpose | Identify real needs, opportunities and constraints, and decide which offerings and roadmaps align with strategy and create value. |
| Typical inputs | Business strategy, customer and user feedback, market and PESTLE analysis, current performance and XLA data, portfolio and demand information, supplier capabilities, risk appetite. |
| Typical outputs | Validated needs, business cases, prioritised opportunities, roadmap hypotheses, draft value and experience measures, decision to proceed, change or stop. |
| Key success considerations | Evidence over assumption; sponsor and customer agreement; explicit constraints and risks; value expressed as outcomes rather than feature lists. |
| Enabling practices (examples) | Business Analysis, Strategy Management, Portfolio Management, Relationship Management, Service Level Management, Risk Management, Continual Improvement. |

### 2. Design

| Aspect | Detail |
|---|---|
| Purpose | Translate needs into a specification and prototype that define functionality, experience, architecture and constraints before large-scale commitment. |
| Typical inputs | Validated requirements, early product specification, architecture standards, PESTLE and compliance constraints, user feedback, SLA and XLA targets. |
| Typical outputs | Product specification, product prototype, service and experience design, interface design, acceptance criteria, transition and test considerations. |
| Key success considerations | Requirements are testable; users validate the prototype; all four dimensions are considered; security and accessibility are designed in, not bolted on. |
| Enabling practices (examples) | Business Analysis, Architecture Management, Service Level Management, Information Security Management, Knowledge Management, Measurement and Reporting. |

### 3. Acquire

| Aspect | Detail |
|---|---|
| Purpose | Obtain the resources needed to build and run the offering: people, partners, technology, data, facilities and rights. |
| Typical inputs | Approved design and business case, make-or-buy analysis, supplier market information, budget and contracting rules, security and compliance requirements. |
| Typical outputs | Contracted suppliers and agreements, licensed software and hardware, provisioned environments and data, onboarded roles, acquired knowledge and intellectual property. |
| Key success considerations | Total cost and risk considered, not just purchase price; exit and continuity planned; licences and data rights verified; acquisition timing matches Build. |
| Enabling practices (examples) | Supplier Management, Service Financial Management, IT Asset Management, Risk Management, Information Security Management, Workforce and Talent Management. |

### 4. Build

| Aspect | Detail |
|---|---|
| Purpose | Develop, integrate and test the components so the offering is demonstrably fit for purpose and fit for use. |
| Typical inputs | Approved specification and prototype, acquired resources, architecture and coding standards, test strategy, CI/CD pipeline definitions, acceptance criteria. |
| Typical outputs | Working components, release candidates, test results and traceability, build and deployment scripts, documentation, known defects and limitations. |
| Key success considerations | Quality gates and test coverage are explicit; security testing is embedded; fast CI/CD feedback catches defects early; supportability is designed alongside functionality. |
| Enabling practices (examples) | Software development and management, Release Management, Deployment Management, Change Enablement, testing activities, Configuration Management, Knowledge Management. |

### 5. Transition

| Aspect | Detail |
|---|---|
| Purpose | Move the new or changed offering into live use in a controlled way, with deployment, adoption and readiness managed together. |
| Typical inputs | Release candidates and test evidence, change and release schedules, deployment plans, training and communications, rollback plans, readiness assessments. |
| Typical outputs | Authorised changes, deployed releases, updated configuration records and documentation, trained users and support staff, transition review, accepted residual issues. |
| Key success considerations | Change authority is clear; cutover and rollback are rehearsed; affected consumers are communicated with; avoidable incidents are prevented; lessons feed back into Build and Design. |
| Enabling practices (examples) | Change Enablement, Release Management, Deployment Management, Configuration Management, Organizational Change Management, Knowledge Management, Monitoring and Event Management. |

### 6. Operate

| Aspect | Detail |
|---|---|
| Purpose | Run and monitor the live environment so the offering performs reliably and within agreed levels. |
| Typical inputs | Live services and infrastructure, monitoring data and events, SLAs, OLAs and XLAs, capacity and performance baselines, operating model and runbooks. |
| Typical outputs | Stable operations, event and incident records, availability and performance reports, capacity plans, patching and maintenance, operational improvements. |
| Key success considerations | Reliability targets are defined and measured; monitoring and observability are proactive; runbooks and escalation are clear; cost, risk and performance are balanced. |
| Enabling practices (examples) | Monitoring and Event Management, Availability Management, Capacity and Performance Management, IT Asset Management, Information Security Management, Continual Improvement. |

### 7. Deliver

| Aspect | Detail |
|---|---|
| Purpose | Make the offering available to consumers and fulfil agreed requests, enabling value co-creation through access and experience. |
| Typical inputs | Service catalogue and offerings, identity and access information, service requests, demand forecasts, agreed service levels and XLAs, experience feedback. |
| Typical outputs | Provisioned access, fulfilled service requests, usage and consumption data, consumer communications, experience reports, billing or chargeback data where applicable. |
| Key success considerations | Access uses least privilege and proper approval; fulfilment is repeatable and timely; experience is measured, not assumed; demand and capacity stay aligned; hand-off to Support is seamless. |
| Enabling practices (examples) | Service Request Management, Service Desk, Access Management, Service Catalogue Management, Service Level Management, Service Financial Management, Relationship Management. |

### 8. Support

| Aspect | Detail |
|---|---|
| Purpose | Handle incidents and service requests, address underlying causes and restore normal operation with minimal business impact. |
| Typical inputs | Incidents, events and service requests, known errors and workarounds, diagnostics and monitoring data, knowledge articles, supplier escalation paths. |
| Typical outputs | Restored services, resolved requests, problem and known error records, updated knowledge, supplier outcomes, lessons fed into improvement and earlier stages. |
| Key success considerations | Restore service before perfecting the root cause; prioritise by impact and urgency; turn recurrence into problem work; capture knowledge once and reuse it; feed evidence into Design, Build and Discover. |
| Enabling practices (examples) | Incident Management, Problem Management including known-error handling, Service Request Management, Service Desk, Knowledge Management, Monitoring and Event Management, Supplier Management. |

## Relationship to value streams and the Service Value Chain

The lifecycle is a model of *what* work must happen; a value stream is the specific sequence of activities an organisation actually uses to create and deliver a particular product or service. Several value streams will cut across the same lifecycle activities, and one value stream will usually touch multiple stages.

The Service Value Chain remains part of Version 5, as does the wider Value System. The SVC describes the organisation's operating "engine" — plan, improve, engage, design and transition, obtain/build, deliver and support — while the lifecycle gives a product-and-service view of the same journey. Do not treat them as competing models or assume the lifecycle deleted the SVC.

| Model | Question it answers |
|---|---|
| Product and Service Lifecycle | What work must happen across the life of an offering? |
| Value stream | In what order does this organisation actually do that work for a given request? |
| Service Value Chain | What is our overall operating engine for creating value? |
| ITIL Value System | What principles, governance, practices and improvement make that engine effective? |

When a question asks you to identify a stage, look at the verb and the artefact. Evidence gathering and prioritisation point to Discover; a specification or prototype points to Design; contracting points to Acquire; code and tests point to Build; authorisation and cutover point to Transition; monitoring points to Operate; access and fulfilment point to Deliver; restoration and request handling point to Support.

The lifecycle is a teaching and planning structure. Real work rarely respects stage boundaries, so use the model to find gaps and hand-offs rather than to enforce a queue of approvals.

## Common exam traps

- Treating the eight activities as a rigid waterfall; they are iterative and may be revisited in any order.
- Assuming the lifecycle replaced the SVC or the Value System; both are retained.
- Confusing Operate with Deliver: Operate manages the live environment; Deliver makes the offering available and fulfils consumer requests.
- Confusing Build with Transition: Build develops and tests; Transition moves the result into live use safely.
- Thinking Acquire only means buying software; it covers people, partners, infrastructure, data, facilities and rights.
- Treating Support as incident handling alone; it also includes service requests, problem work, known errors and knowledge capture.
- Assuming early stages ignore service concerns or later stages exclude product change; the duality runs throughout.
- Repeating outputs where exam answers ask for outcomes, or the reverse.
- Believing every feedback signal requires restarting at Discover; many loops return to a nearer stage.

## Self-check questions

1. Name the eight lifecycle activities in order.
2. Why is the lifecycle described as iterative rather than strictly linear?
3. Which three activities are most clearly product-leaning, and which three are service-leaning?
4. What is the difference between Build and Transition?
5. What is the difference between Operate and Deliver?
6. Give two typical inputs and two typical outputs for Discover.
7. How does a known error found in Support create a feedback loop into earlier stages?
8. How does a value stream differ from the lifecycle, and what is the status of the SVC in v5?

Answer key: 1 Discover, Design, Acquire, Build, Transition, Operate, Deliver, Support; 2 feedback and rework; 3 Discover/Design/Acquire (Build also product-leaning), Operate/Deliver/Support; 4 develop and test versus move into live use; 5 run the environment versus make it available and fulfil requests; 6 see the Discover table; 7 recurrence becomes problem work, defect data informs Build; 8 specific sequence versus general model, SVC retained.

## Applied in this repo

| Paper | How it applies |
|---|---|
| [Active Service Desk (PSLM and IASD)](../ITILV5-active-service-desk-paper.md) | Shows the lifecycle used as the Product and Service Lifecycle Model behind the Integrated Active Service Desk, including experience measurement. |
| [Phase 4 AI and Analytics](../ITILV5-Phase4-AI-Analytics.md) | Demonstrates the feedback loop from live analytics and experience data into earlier lifecycle decisions. |
| [Custom Software Implementation](../ITIL_v5-Custom-Software-Implementation.md) | Grounds the Build activity in real development, integration, monitoring and test patterns. |

## Sources & further reading

- [PC-SYL] — official syllabus: activity names, category weighting and assessment criteria.
- [PC-NEW] — official overview of what changed in Version 5. Available at <https://www.peoplecert.org/news-and-announcements/itil-version-5-explained>.
- [PC-FND] — official Foundation scope and eBook: <https://www.peoplecert.org/browse-certifications/it-governance-and-service-management/ITIL-1/itil-5-foundation-version-50-4154>.
- [PC-COMM-PSLM] — unofficial practitioner perspective on lifecycle and value streams.
- [EDGE] — unofficial worked examples and practice questions.
- Canonical rules and full source list: [REFERENCES.md](REFERENCES.md).

Verified: 2026-11-23. Framework facts must match [canonical sources](REFERENCES.md).
