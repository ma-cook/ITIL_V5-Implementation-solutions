# Key ITIL Terms and Service Relationships

This deep-dive covers syllabus category 1, **Key ITIL terms and definitions**, which carries 30% of the Foundation exam weighting. It establishes the vocabulary used by every other part of the framework and explains how providers and consumers co-create value. Use it alongside the [hub guide](../ITIL_Version5_Training_Document.md) and the canonical [source list](REFERENCES.md).

---

## Why this category matters

Foundation questions in this category are mostly BL1 (recall a definition) and BL2 (apply a definition to a short scenario). You are not expected to memorise practice names or counts; you are expected to distinguish terms that are easy to confuse, such as output and outcome, or customer and user.

PeopleCert governs ITIL v5. The official syllabus is the only authority for exam facts, so when a training site and the syllabus disagree, follow the syllabus.

### How definitions are examined

| Question style | What it tests | Approach |
|---|---|---|
| "Which term describes a deliverable of an activity?" | Direct recall of a definition | Match the exact wording, not a related idea |
| "What is the outcome in this scenario?" | Application of a distinction | Identify what the consumer can now do |
| "Which role is accountable for outcomes?" | Separation of similar roles | Check who specified the requirement, not who pays |

Read the scenario for the relationship between things. A question that names a ticket, a report or a restored device is usually asking you to move from an output to the outcome it enables.

## Core vocabulary

### Digital product and service management

ITIL v5 frames its subject as **product and service management**: the coordinated activities, governance and practices used to create, deliver and support offerings that enable value for consumers. The word *digital* qualifies this when the underlying resources and the interactions with consumers are based on digital technology.

In practice this means managing an offering across its whole life: understanding needs, designing and building it, moving it into use, operating and delivering it, supporting it, and improving it. The eight lifecycle activities are iterative rather than a one-way sequence, and they are covered in detail in the [lifecycle deep-dive](03-product-service-lifecycle.md).

### Product, service, digital product and digital service

| Term | Working definition | Exam focus |
|---|---|---|
| **Product** | A configuration of resources designed to offer value to consumers | It is a set of resources, not the benefit itself |
| **Service** | A means of enabling value co-creation by facilitating the outcomes customers want, without the customer having to manage specific costs and risks | Value is co-created; the provider does not simply "deliver" it at the customer |
| **Digital product** | Organisation resources based on digital technology, designed to offer value | The "digital" prefix describes the resource base |
| **Digital service** | A service whose resources and delivery mechanisms are based on digital technology, so the provider facilitates outcomes through digital channels | Still a service: the test is whether outcomes are facilitated, not whether software is involved |

The product/service distinction is a favourite exam topic. A collaboration platform is a product; the service is the facilitated outcome, such as teams completing work without managing the platform's costs and risks.

### Outputs and outcomes

An **output** is a tangible or intangible deliverable of an activity. An **outcome** is a result for a stakeholder enabled by one or more outputs.

| Output | Enabled outcome |
|---|---|
| A restored print queue | Staff dispatch orders on time |
| A closed incident ticket | The user resumes work with minimal disruption |
| A monthly XLA report | The service owner can justify investment in monitoring |

Outputs are what the provider controls and measures directly. Outcomes are what the consumer values. Producing outputs without checking outcomes is a common cause of "successful" projects that deliver no perceived value.

### Value and the value equation

ITIL treats **value** as the perceived benefits, usefulness and importance of something to a stakeholder. Value is not a number the provider owns; it is perceived by the consumer.

The v5 value equation is:

**Value = outcomes achieved + costs removed + risks removed - costs imposed - risks imposed**

The practical reading is that a service creates value in two ways: by helping the consumer achieve desired outcomes, and by removing costs and risks the consumer would otherwise have to manage. It destroys value when it imposes new costs or new risks that outweigh those benefits. Exam scenarios often hinge on one removed cost plus one imposed risk, so work through the signs rather than choosing the optimistic answer.

### Cost and risk

**Cost** is the amount of money or resources spent on an activity or resource. **Risk** is a possible event that could cause harm or loss, or affect the ability to achieve objectives.

In the value equation, the same category can appear on either side. Moving monitoring to a managed service removes the consumer's staffing cost but may impose a new dependency risk. Automation removes manual effort but can impose configuration-error risk if change control is weak.

### Service quality: utility, warranty, experience and sustainability

Service quality in v5 is described through four categories:

| Category | Meaning | Typical evidence |
|---|---|---|
| **Utility** | Fit for purpose: the offering has the functionality needed to support the outcome | Feature coverage, throughput, supported workflows |
| **Warranty** | Fit for use: the offering is available, reliable and performant enough to be used | Availability, response and resolution times, capacity |
| **Experience** | How the service is perceived by the people who consume and use it | Experience scores, effort measures, feedback themes |
| **Sustainability** | The ability of the offering to keep delivering value over time without unacceptable long-term impact | Lifecycle cost, resilience, environmental and social considerations |

Utility without warranty fails in use; warranty without utility is reliable but useless. Experience and sustainability were brought to the foreground in v5, so a technically correct answer that ignores how the consumer feels, or whether the arrangement can endure, is often the wrong answer.

## Service offerings

A **service offering** describes the services, actions or access to resources made available to a target consumer group. It may combine three kinds of component:

| Component | Meaning | Service desk example |
|---|---|---|
| **Goods** | Tangible items transferred to the consumer | A laptop or a point-of-sale terminal |
| **Service actions** | Work performed for the consumer | Diagnosing and resolving an incident, or installing a device |
| **Access to resources** | Use of a resource without transferring ownership | Access to Microsoft 365, a printer fleet or a knowledge base |

A single offering commonly bundles all three. The exam tends to ask which component is being described in a scenario, not to recall the list in isolation.

## Service relationships and roles

### Organizations in a service relationship

A service relationship exists between a service provider and a service consumer. Both are **organizations**: a person or group with defined roles and responsibilities, such as a business unit, a supplier or a whole company.

| Role | Responsibility |
|---|---|
| **Organization** | Any party with defined roles and responsibilities in the relationship |
| **Service provider** | The organization supplying the service |
| **Service consumer** | The organization receiving the service |
| **Digital product vendor** | The organization supplying a digital product consumed by the provider or consumer, such as a software or platform supplier |
| **Sponsor** | Authorises the budget for the service |
| **Customer** | Defines requirements and is accountable for the outcomes of service consumption |
| **User** | Consumes the service day to day |

The digital product vendor matters in v5 because the provider may depend on a vendor's product while remaining accountable to the customer for the service outcome. "The vendor's fault" is not a valid reason to stop managing the relationship with the customer.

Sponsor, customer and user are distinct roles and can be held by different people. The sponsor funds, the customer specifies and owns outcomes, and the user experiences the service. One person may hold several roles, but exam questions often separate them deliberately.

### Basic, cooperative and collaborative relationships

| Type | Characteristics | Example |
|---|---|---|
| **Basic** | Simple exchange with limited interaction and clearly separated responsibilities | Buying a standard software licence from a catalogue |
| **Cooperative** | Some interaction; parties agree responsibilities and share information | A service desk working with a facilities team on desk moves |
| **Collaborative** | High interaction, shared goals and joint co-creation of value | Provider and customer jointly designing an XLA and monitoring approach |

The type is not a judgement of maturity. A basic relationship can be the right choice for a commodity purchase; a collaborative relationship is justified when outcomes depend on both parties changing how they work.

## The service journey

The service journey describes the stages a consumer and provider move through around a service:

| Stage | What happens |
|---|---|
| **Explore** | Needs, context and possible value are identified |
| **Engage** | The parties interact to clarify requirements and constraints |
| **Offer** | The provider proposes a service offering |
| **Agree** | Expectations, responsibilities and service levels are agreed |
| **Onboard** | Access, identities and ways of working are put in place |
| **Co-create** | Value is realised as the consumer uses the service |
| **Reflect** | Performance and experience are reviewed and improvements are identified |

Use the journey as a way to locate a problem: a complaint about slow onboarding is different from a complaint during co-creation. Treat it as a description of the consumer's experience rather than seven separate departments.

## Service quality agreements: SLA and XLA

A **service level agreement (SLA)** is a documented agreement that defines service levels, such as availability or response times. SLAs support the *agree* stage and give both parties a clear, measurable commitment. They are strongest on utility and warranty measures.

An **experience level agreement (XLA)** focuses on the consumer's experience of the service. Because v5 highlights experience as a service-quality category, an SLA that is technically met while users report high effort is a signal to look at experience measures rather than to loosen the SLA. The repository's applied paper shows how this is operationalised with experience metrics and proactive monitoring: [../ITILV5-active-service-desk-paper.md](../ITILV5-active-service-desk-paper.md).

## Common exam traps

- Confusing an **output** with an **outcome**: the ticket is the output; the user working normally is the outcome.
- Assuming a **service** is the same as a **product** or that a digital service must be a software product.
- Treating **value** as synonymous with price or with provider-side revenue.
- Forgetting that costs and risks **removed** add to value, while those **imposed** subtract from it.
- Swapping **customer** and **user**, or assuming the **sponsor** defines requirements.
- Believing the **service provider** must own every resource; a digital product vendor can supply the product while the provider remains accountable.
- Assuming every service relationship should be **collaborative**; the right type depends on the situation.
- Expecting an **SLA** to prove a good experience. It defines levels; experience needs experience-focused measurement.
- Trying to memorise exact counts of management practices. Foundation requires the groups, not the membership lists.

## Applied in this repo

- [Active Service Desk paper](../ITILV5-active-service-desk-paper.md) — XLA measurement framework, experience metrics and proactive monitoring applied to utility, warranty and experience.
- [Foundation hub guide](../ITIL_Version5_Training_Document.md) — exam blueprint and quick glossary for cross-checking definitions.
- [Canonical sources and editorial rules](REFERENCES.md) — resolves conflicts between repository papers and framework facts.

## Self-check questions

1. Give one example each of an output and an outcome from a service desk scenario.
2. What is the difference between a product and a service?
3. How does a digital product differ from a digital service?
4. Write the v5 value equation from memory.
5. Which role authorises budget, and which role is accountable for outcomes?
6. When is a basic service relationship more appropriate than a collaborative one?
7. Name the seven stages of the service journey in order.
8. Why might a service that meets its SLA still score poorly on experience?

## Sources & further reading

- [PC-SYL] — official ITIL Foundation (Version 5) Syllabus v5.0, February 2026, available through the official [PeopleCert certification page](https://www.peoplecert.org/browse-certifications/it-governance-and-service-management/ITIL-1/itil-5-foundation-version-50-4154). This is the authority for exam facts.
- [PC-FND] — PeopleCert Foundation page for official scope and terminology.
- [PC-NEW] — [New ITIL Explained](https://www.peoplecert.org/news-and-announcements/itil-version-5-explained) for the v5 context around value and experience.
- [EDGE] — unofficial worked examples for practice only; never an authority for exam facts.
- [ITSMTOOLS] — unofficial general explainer material.
- Canonical list and editorial rules: [REFERENCES.md](REFERENCES.md).

Verified: 2026-11-23. Framework facts must match [canonical sources](REFERENCES.md).
