# Value Streams: Identification, Mapping and Management (5%)

This deep-dive covers syllabus category 5, **value stream identification, mapping, and management**, weighted at 5% of the ITIL Foundation (Version 5) exam. PeopleCert governs ITIL v5; the official syllabus [PC-SYL] is the authority. The focus is practical: how work actually flows from a request to a result a consumer values, and how organisations improve that flow without imposing inappropriate process on every situation.

---

## What this category asks you to know

| Exam-facing skill | What you should be able to do |
|---|---|
| Define a value stream | State that it is the specific sequence of activities an organisation uses to create and deliver a product or service |
| Distinguish core from enabling | Explain who receives the value: an external consumer or an internal customer |
| Interpret a value stream map | Identify activities, hand-offs, waiting, rework, decisions and measures |
| Compare mapping with management | Explain that mapping is a technique and management is the ongoing discipline |
| Apply complexity thinking | Choose a workflow that fits the situation instead of forcing one rigid process onto all work |

**Sources & further reading:** [PC-SYL] for official scope; [PC-FND] for the official Foundation page.

---

## Key definitions

### Value stream

A **value stream** is the specific sequence of activities an organisation uses to create and deliver a product or service. It is a description of real work: the activities, interactions, decisions and hand-offs that turn a need or trigger into an outcome.

A value stream is not the same as an organisation chart, a department, or a single management practice. It cuts across teams and lifecycle activities. For example, resolving a service incident may touch Discover, Design, Transition, Operate, Deliver and Support related work even though the consumer only sees "report problem, then problem fixed".

### Core and enabling value streams

| Type | Consumer of the value | Example | Exam emphasis |
|---|---|---|---|
| **Core value stream** | External consumer, such as a customer or user | Fulfilling a service request for a paying customer; restoring a live service used by customers | Directly creates and delivers the offering |
| **Enabling value stream** | Internal customer, such as another team | Hiring and onboarding staff; approving a change; maintaining the configuration database | Supports the core streams indirectly |

Both types create value. "Enabling" does not mean optional or less important; it means the beneficiary is inside the organisation. A common scenario asks which stream is being described when a facilities team provides workspace to the service desk: the beneficiary is internal, so it is enabling.

### Related concepts that are often confused

| Concept | Relationship to value streams |
|---|---|
| **Service value chain** | A generic operating model; a value stream is a specific implementation of it for a particular scenario |
| **Value Streams and Processes dimension** | One of the four dimensions; it asks whether work is organised so value can flow |
| **Process** | A set of interrelated activities transforming inputs to outputs; a value stream coordinates several processes toward a consumer outcome |
| **Management practice** | A set of organisational capabilities; practices are used within value streams but are not themselves the stream |

**Sources & further reading:** [PC-SYL] for definitions; [PC-COMM-PSLM] (unofficial) for practitioner interpretation.

---

## Value stream mapping: a snapshot of flow

**Value stream mapping** is a technique for visualising and analysing the sequence of activities used to create and deliver a product or service. It makes the current state visible so that waste, delay, unclear ownership and unnecessary hand-offs can be discussed with evidence.

### Elements to show on a map

The official syllabus treats the elements of a value stream map as examinable. In practice, a useful map makes these visible:

| Map element | Question it answers |
|---|---|
| Consumer and trigger | Who asks for what, and what event starts the work? |
| Boundary and scope | Where does the stream start and end? |
| Activities | What is actually done, in what order? |
| Actors and roles | Who performs each activity, and who approves or receives it? |
| Hand-offs | Where does work move between people, teams or systems? |
| Inputs and outputs | What information, artefacts or resources enter and leave each step? |
| Time and waiting | What is active time, and what is queue or delay time? |
| Decisions and branches | Where are choices made, escalations triggered or requests rejected? |
| Rework | Where does work return because something was incomplete or wrong? |
| Measures | What shows whether flow is effective, efficient and safe? |
| Waste | Which activities consume resources without adding value for the consumer? |

### How to create an as-is map

1. Choose one value stream with a clear consumer and trigger.
2. Agree the start and end points so the map does not expand indefinitely.
3. Walk the work with the people who perform it rather than relying only on documented procedure.
4. Record activities, hand-offs, waiting, rework and decision points.
5. Add observable measures where available, such as elapsed time, queue time or first-time-fix rate.
6. Mark anything the consumer would not be willing to pay for or wait for.
7. Agree a to-be map as a hypothesis, then test it with a small change.

### When to use value stream mapping

- When a service consistently misses expectations despite local teams meeting their targets.
- When hand-offs between teams are slow, duplicated or unclear.
- Before automating a process, so that waste is removed rather than accelerated.
- When a new offering is designed and the organisation needs to see the end-to-end flow.
- When a review follows a significant incident and the question is "how did the whole system behave?"

**Sources & further reading:** [PC-SYL] for mapping and map elements; [EDGE] (unofficial) for teaching analogies.

---

## Value stream management: the ongoing discipline

**Value stream management** is the continuing practice of understanding, measuring, improving and governing how value flows. If mapping produces a description of the current state, management keeps that description current, prioritises improvement and checks that changes actually help.

| Activity | Management question |
|---|---|
| Identify | Which value streams matter most to consumers and organisational objectives? |
| Map and measure | What does flow look like now, and where are delay, rework and risk concentrated? |
| Prioritise | Which improvement gives the best balance of value, cost, risk and effort? |
| Improve | What experiment or change will test the proposed future state? |
| Govern | Who owns the stream, who approves changes, and how are decisions monitored? |
| Review | Did the change improve outcomes, and should the map be updated? |

### Relationship between mapping and management

| Value stream mapping | Value stream management |
|---|---|
| A technique or tool | An ongoing management discipline |
| Produces a map of a moment in time | Keeps the view current and acts on it |
| Answers "what happens now?" | Answers "what are we going to change, and did it work?" |
| Diagnostic | Diagnostic plus improvement, governance and feedback |
| Can be a one-off exercise | Continuous, aligned with continual improvement |

An unofficial teaching analogy describes mapping as a photograph and management as a movie [EDGE]. That is a useful memory aid, not an official definition.

### Complexity thinking

**Complexity thinking** means recognising that different work situations need different levels of structure and control. A stable, high-volume request may suit a standard path with automation; a novel, high-impact incident may need investigation, collaboration and judgement. The exam may present a manager insisting that every request follow the same full approval route; that is usually the wrong answer.

Practical implications:

- Classify work by risk, urgency, novelty and consumer impact.
- Use standard paths where variability is low and the outcome is well understood.
- Use collaborative paths where cause and effect are unclear.
- Do not remove controls merely because they are slow; redesign them so they remain effective and proportionate.
- Expect value streams to evolve as products, consumers and technology change.

**Sources & further reading:** [PC-SYL] for management and complexity thinking; [PC-COMM-PSLM] (unofficial) for value-stream perspective.

---

## Worked example: incident to resolution at an active service desk

A user reports that a laptop Wi-Fi connection repeatedly drops during customer-facing calls. The service desk wants to understand the end-to-end flow, not just the speed of one team's response.

### As-is map

| Step | Activity | Actor | Typical problem observed |
|---|---|---|---|
| 1 | Connection drops during a call | User | Work interrupted; no automatic signal to IT |
| 2 | User finds contact details and reports the issue | User | Search time; inconsistent channel |
| 3 | Details retyped into the ticket tool | Service desk | Duplication and missing diagnostics |
| 4 | Ticket sits in a general queue | Tool/team | Queue time before triage |
| 5 | Analyst asks for device, location and error details | Service desk | Ping-pong communication |
| 6 | Ticket reassigned to network team | Service desk | Hand-off and loss of context |
| 7 | Network team requests Intune or WLAN logs | Network team | Further delay; access requests |
| 8 | Driver or profile issue identified and fixed | Engineer | Fix may work only for this device |
| 9 | User is asked whether service is restored | Service desk | Confirmation depends on user response |
| 10 | Ticket closed and coded manually | Service desk | Coding inconsistent; learning lost |

### Waste identified

| Waste | Example in the stream | Why it matters | Improvement idea |
|---|---|---|---|
| Waiting | Ticket idle before triage | Extends user disruption | Prioritise by impact and health signal |
| Rework | Details requested after logging | Adds effort for user and analyst | Capture diagnostics at the point of detection |
| Hand-off | Service desk to network team | Context is lost; ownership blurs | Use a shared device context view |
| Over-processing | Full approval path for a low-risk fix | Slows safe remediation | Pre-authorise standard low-risk actions |
| Under-using knowledge | Recurrence not linked to a problem record | Same cause appears again | Feed repeated incidents into problem analysis |
| Unclear outcome | Closure without explicit confirmation | Service may not actually be restored | Require user or telemetry confirmation |

### To-be map

1. Monitoring detects repeated disconnects from endpoint and WLAN telemetry (Detect).
2. A health signal creates an enriched incident or warning with device and location context.
3. The user receives a proactive notification with a self-help step where appropriate (Notify).
4. Low-risk remediation, such as a driver reset, runs as an approved standard change (Remediate).
5. Remediation outcomes are checked automatically; failure routes to a skilled engineer with full context.
6. The user confirms restoration, or telemetry confirms a stable connection.
7. Recurrence triggers a problem investigation and feedback into Discover and Design.
8. Dashboards show flow measures, not just ticket counts, and the map is reviewed regularly (Optimise).

This mirrors the automation ladder and end-to-end workflow described in the [IASD paper](../ITILV5-active-service-desk-paper.md). Notice that automation does not remove governance: safe actions are pre-approved, higher-risk actions remain controlled, and the improvement loop continues after resolution.

**Sources & further reading:** [PC-SYL] for examinable concepts; applied: [IASD paper](../ITILV5-active-service-desk-paper.md).

---

## Common exam traps

| Trap | Why it is wrong | Correct idea |
|---|---|---|
| Treating a value stream as a department | A stream crosses teams and practices | It is a sequence of activities that creates and delivers value |
| Assuming enabling streams are external-facing | Enabling streams serve internal customers | Core streams serve external consumers |
| Saying mapping and management are the same | Mapping is a technique; management is ongoing discipline | Map first, then manage and improve continuously |
| Calling value stream management an ITIL management practice | Management practices are a separate framework component | Value stream management is a discipline enabled by practices |
| Forcing one process onto all work | Complexity differs by situation | Adapt the workflow to risk, novelty and impact |
| Assuming waste removal means cutting staff | Waste is activity that does not add value for the consumer | Redesign flow, not simply reduce resource |
| Confusing a value stream with the service value chain | The chain is generic; the stream is specific | A stream implements a path through the chain |
| Stopping after the as-is map | A map is a diagnostic, not an improvement | Prioritise, test, measure and update |

---

## Self-check questions

1. State the definition of a value stream in one sentence.
2. Give one example of a core and one example of an enabling value stream in your organisation.
3. Name four elements that should appear on a value stream map.
4. Explain the difference between value stream mapping and value stream management.
5. A manager requires every incident, including a minor password reset, to follow the full emergency change route. Which concept does this violate, and why?
6. In the incident-to-resolution example, identify two waste items and describe how the to-be stream removes them.

---

## Applied in this repo

- [ITIL Version 5 and the Active Service Desk](../ITILV5-active-service-desk-paper.md) — the IASD workflow and Automation Maturity Ladder (Detect, Notify, Remediate, Optimise) show how an incident-to-resolution stream can be redesigned with proportionate governance.
- [Unified ITSM Web Platform: Architecture and Integration Guide](../ITILV5-Unified-Platform-Architecture.md) — the illustrated user journeys (device investigation, printer fleet morning check, POS incident response) show value streams from the consumer and operator perspective.
- [Canonical sources and editorial rules](REFERENCES.md) — resolves conflicts between applied papers and official framework facts.

---

## Sources & further reading

- [PC-SYL] — PeopleCert, *ITIL Foundation (Version 5) Syllabus v5.0*, February 2026. Official syllabus; available through the official certification page or learner account. Authority for category scope, definitions and elements of a value stream map.
- [PC-FND] — PeopleCert, *ITIL Foundation (Version 5)*: <https://www.peoplecert.org/browse-certifications/it-governance-and-service-management/ITIL-1/itil-5-foundation-version-50-4154>
- [PC-NEW] — PeopleCert, *New ITIL Explained*: <https://www.peoplecert.org/news-and-announcements/itil-version-5-explained>
- [PC-COMM-PSLM] — PeopleCert Community, *ITIL (Version 5): A Value Stream Perspective*, 2026-02-16: <https://community.peoplecert.org/public/clubs/itil/blogs/itil-version-5-a-value-stream-perspective> (unofficial practitioner context).
- [EDGE] — EdgeSet, *ITIL Foundation V5 Study Guide*: <https://www.edgeset.dev/itil-5/> (unofficial teaching examples only).
- [ITSMTOOLS] — ITSM.tools, *ITIL (Version 5) Explained*: <https://itsm.tools> (unofficial explainer material).
- Internal: [active service desk](../ITILV5-active-service-desk-paper.md), [platform architecture](../ITILV5-Unified-Platform-Architecture.md), [canonical sources](REFERENCES.md).

Verified: 2026-11-23. Framework facts must match [canonical sources](REFERENCES.md).
