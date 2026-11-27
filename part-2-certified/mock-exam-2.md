# Mock Exam 2 — TOGAF 10 Part 2 (Practitioner)

8 scenario questions, each with 4 options scored **5 / 3 / 1 / 0** (best / second-best / third-best /
distractor). Simulate real conditions: **90 minutes, open book (the TOGAF Standard only).**
Pass mark: **24/40 (60%)**. The gradient answer key, with a rationale for **every** option, is at the end.

All scenarios are set at **Cornerstone CAT** ([company profile](../scenario/company-profile.md)).
This exam covers different areas from [Mock Exam 1](mock-exam-1.md): agile adaptation, security, Phase D,
Phase F, Phase H, the Enterprise Continuum and Architecture Repository, views and viewpoints, and
Architecture Contracts. Between them, the two exams cover the whole Part 2 syllabus.

---

## Question 1 — Using the ADM with Agile Delivery Teams

**Scenario.** Cornerstone CAT's Field Service Mobile App is being rebuilt by an internal agile team
working in two-week sprints. The team's product owner complains that "architecture is a waterfall
bottleneck": last quarter they waited six weeks for an architecture review before they could start a
feature. The EA team is in Phase E/F for Connected Predictive Service, and the mobile app is a key part
of the first Transition Architecture.

The CIO wants architecture to keep providing direction and governance without slowing teams down. An
architect proposes that agile teams should be exempt from architecture governance altogether.

**Question.** What is the best way for the EA team to work with the agile team?

**A.** Exempt the agile team from architecture governance as proposed, and rely on the team's own sprint
reviews to keep the design coherent.

**B.** Keep the existing review process, but commit to finishing architecture reviews within two weeks
so that the reviews line up with sprint boundaries.

**C.** Apply the ADM at different levels. Keep the strategic and segment architecture (the Transition
Architecture, key principles and the integration layer ABBs) stable and governed. Let the agile team
develop the detailed, capability-level architecture incrementally within those boundaries. Turn the
architecture constraints into backlog items and acceptance criteria (for example, "uses the integration
layer for all DBS access"). Replace up-front gate reviews with lighter, more frequent compliance
checkpoints (for example, an architect at sprint reviews), and escalate to the Architecture Board only
for deviations.

**D.** Embed an architect in the agile team to make all architecture decisions on the team's behalf
during each sprint, so that no formal review is needed.

---

## Question 2 — Security Across the Architecture

**Scenario.** During Phase C and Phase D for Connected Predictive Service, a security test of a prototype
finds that VisionLink machine-location data passing through the new integration layer is not encrypted
and can be accessed by any internal application. Fleet Customers (mining contractors) have contractual
confidentiality clauses about machine locations. Caterpillar Inc.'s data-sharing terms limit how
VisionLink data may be stored and redistributed.

So far no security architect has been involved, because security was planned as "a Phase G
implementation task". The CIO asks the architect how to fix this.

**Question.** What is the best approach?

**A.** Treat security as a concern that runs through every phase, not as a single implementation task.
Bring a security architect and the relevant stakeholders (Compliance/Finance, and the data-owner
representatives for Caterpillar's terms) into the current work. Identify security requirements and
classify data (for example, machine location as confidential). Assess the risk. Add security
principles and controls (encryption, access control by role, logging) to the Data, Application and
Technology architectures. Check whether earlier deliverables, such as the Architecture Vision and
Business Architecture, need updating with security concerns. Record the security requirements in the
requirements repository so that Phase G compliance reviews can check them.

**B.** Encrypt the data in the integration layer immediately as a technical fix, and continue the
architecture work as planned.

**C.** Add a security section to the Phase D Technology Architecture specifying encryption and access
control, and make sure it is tested in Phase G.

**D.** Bring in a security architect now. Classify the location data, assess the risk, and add security
requirements and controls to the Data, Application and Technology architectures in progress. Record
them in the requirements repository for Phase G compliance.

---

## Question 3 — Technology Architecture Choices

**Scenario.** In Phase D the team must decide how to host the integration layer and the predictive
analytics component. Options include on-premises servers in the existing data center (where the DBS
runs), a public cloud platform, or a hybrid. VisionLink is a Caterpillar cloud service. The field
service trucks often work in remote rural areas with poor connectivity.

The Standards Information Base (SIB) in the Architecture Repository already lists an approved public
cloud provider and an API gateway standard, adopted last year for the customer portal. One infrastructure
engineer is pushing for a different cloud provider that they consider technically better.

**Question.** What is the best approach for the architect in Phase D?

**A.** Choose the provider the engineer prefers if a technical evaluation confirms it's better, and add
it to the SIB once it's chosen.

**B.** Host everything on-premises next to the DBS to keep it simple, and leave the offline problem to
the mobile app team.

**C.** Use the approved cloud provider and API gateway from the SIB for the integration layer and
analytics, because standards already exist. Document the target Technology Architecture and the gaps.

**D.** Start from the Architecture Repository. Reuse the approved standards in the SIB (the cloud
provider and API gateway) and the existing customer-portal technology building blocks where they meet
the requirements. Define the target Technology Architecture to deal with the specific requirements:
connectivity to VisionLink in the cloud, hybrid connectivity to the on-premises DBS, and
offline-capable edge or mobile synchronization for field trucks. Run gap analysis against the baseline.
If the engineer's alternative offers material advantages, raise it through architecture governance as
a proposed change to standards, not as a project-level exception.

---

## Question 4 — Sequencing the Migration in Phase F

**Scenario.** Phase F is under way. Phase E defined three Transition Architectures:
**T1** (an event-driven link from fault codes to work orders, plus the integration layer), **T2** (real-time
SIS2 parts lookup and parts pre-staging), and **T3** (telematics alerts in the customer portal).

The CFO will fund only one transition at a time and wants each to show business value before the next
is funded. The VP of Sales & Rental now wants T3 first because a large customer has asked for it. T2 and
T3 both depend on the integration layer built in T1. The DBS team has a scheduled DBS upgrade freeze for
two months in the middle of the year.

**Question.** What should the architect do to finalize the migration plan?

**A.** Order the transitions by dependencies (T1 → T2 → T3), schedule around the DBS freeze, and
finalize the Architecture Roadmap and Implementation and Migration Plan with the project managers.

**B.** Assess the business value, dependencies, risks and resource constraints of each work package and
Transition Architecture. Confirm with stakeholders that T1 must come first because T2 and T3 depend on
the integration layer. Then consider whether a thin piece of T3 (for example, a portal alert for the one
large customer) can be included in T1 or brought forward right after T1 to meet the VP's request,
without breaking the dependencies. Schedule around the DBS freeze. Define measurable business value for
each transition to satisfy the CFO's funding gates. Finalize the Architecture Roadmap and the
Implementation and Migration Plan, and get them approved through governance.

**C.** Put T3 first, as the VP of Sales & Rental requests, because a large customer is waiting, and
build a temporary integration for the portal until the integration layer is ready.

**D.** Ask the CFO to fund all three transitions together so that sequencing is no longer a
constraint, and schedule them in parallel.

---

## Question 5 — An Acquisition Triggers Change

**Scenario.** Connected Predictive Service's first Transition Architecture is live. Cornerstone CAT then
announces the acquisition of **Ridgeway Equipment**, a smaller CAT dealer in a neighboring region with
about 300 employees. Ridgeway runs its own, differently configured DBS instance, has no telematics
integration, and has a different parts warehouse model. The CEO wants Ridgeway's service operations to
benefit from Connected Predictive Service within a year.

The project manager for the next transition says the team can "add Ridgeway's branches to the T2
deployment list" and carry on.

**Question.** How should the architect handle this in Phase H?

**A.** Agree with the project manager. Add Ridgeway's branches to the T2 deployment and handle any
issues during implementation.

**B.** Treat the acquisition as an incremental change. Update the T2 Transition Architecture to include
Ridgeway's branches, and handle the differences in the DBS configuration during Phase G.

**C.** Assess the change in Phase H. An acquisition significantly changes the scope of the enterprise,
its baseline (a second DBS instance, a different warehouse model) and possibly its business
architecture, so it is a **re-architecting change**. Recommend a new Request for Architecture Work to
start a new ADM cycle that covers integrating Ridgeway, reusing the current Connected Predictive Service
architecture and building blocks as much as possible. Meanwhile, keep the current T2 work on track for
Cornerstone CAT, and record the decision and the change request through architecture governance.

**D.** Classify the acquisition as a re-architecting change and stop all current transition work until a
new ADM cycle has produced a combined target architecture for both dealerships.

---

## Question 6 — Reuse Through the Enterprise Continuum and Repository

**Scenario.** The Power Systems business unit (generators for hospitals and data centers) wants a
remote monitoring capability similar to Connected Predictive Service: real-time generator fault alerts
and automated service scheduling. Power Systems has its own Business Architecture differences, such as
24/7 critical response SLAs for hospitals, regulatory testing logs, and different OEM data feeds.

The Architecture Repository now holds the Connected Predictive Service architecture, including the
integration layer ABBs and SBBs, the Machine and Fault Code data entities, and the principles. An
industry reference model for equipment service management is also available. The Power Systems
manager wants their own team to "start fresh so it fits our business".

**Question.** What is the best approach?

**A.** Treat this as a segment architecture engagement for Power Systems. Use the Enterprise Continuum
to classify and reuse the relevant assets in the Architecture Repository: the industry reference model,
the organization-specific Connected Predictive Service ABBs, data entities and principles, and the SBBs
where they fit. Develop only the Power Systems-specific differences (critical-response SLAs,
regulatory test logs, different OEM data feeds) in the Business, Data and Technology architectures.
Show the Power Systems manager how reuse speeds up delivery while still meeting their specific needs.
Govern the segment against the enterprise principles.

**B.** Reuse the Connected Predictive Service architecture from the repository and adapt it for Power
Systems, developing only the differences.

**C.** Let the Power Systems team start fresh, as their manager requests, so that the architecture fits
their business, and store the results in the repository when they're done.

**D.** Deploy the Connected Predictive Service solution unchanged to Power Systems, because it's already
built and proven.

---

## Question 7 — Views for Different Stakeholders

**Scenario.** The EA team needs to communicate the target architecture for Connected Predictive Service
to three audiences in the same month: (1) **Caterpillar Inc.**, which must confirm that integrations with
VisionLink and SIS2 meet its dealer integration standards; (2) **Fleet Customers**, who want to know what
they'll see in the portal and how their data is protected; and (3) **Service Technicians**, who want to
know how their daily work order workflow will change.

The lead architect plans to present the same full set of Data, Application and Technology models to all
three groups "to be transparent".

**Question.** What is the best approach to communicating the architecture?

**A.** Present the full model set to all three groups as planned, because transparency builds trust and
the architecture is the same for everyone.

**B.** Create a separate view for each group, tailored to their concerns, and make sure the views are
consistent with the underlying architecture.

**C.** Create one summary slide deck with simplified diagrams that suits all three audiences, and offer
the detailed models on request.

**D.** For each stakeholder group, identify its concerns and select or define a viewpoint that addresses
them. For Caterpillar, an integration/interface viewpoint showing the VisionLink and SIS2 interfaces
against the dealer standards. For Fleet Customers, a portal and data-protection viewpoint. For
Technicians, a process or user-journey viewpoint of the new work-order workflow. Build each view from the
same underlying architecture models in the repository so that they stay consistent, and check each view
with representatives of its audience.

---

## Question 8 — Governing an Outsourced Implementation

**Scenario.** For the second Transition Architecture, Cornerstone CAT has outsourced building the
real-time SIS2 integration and parts pre-staging to a **systems integrator (SI)**. The SI's proposal
includes a proprietary middleware product instead of the company's standard integration layer, arguing
that it will be faster. The procurement team wants to sign the commercial contract this week.

No Architecture Contract has been agreed with the SI. The Architecture Board meets in ten days.

**Question.** What should the architect do?

**A.** Let procurement sign the commercial contract this week. Review the SI's architecture after the
work has started and raise any concerns at the next Architecture Board.

**B.** Make sure an **Architecture Contract** is agreed with the SI as part of, or a condition of, the
commercial agreement. It should state the architecture requirements, the mandated standards and building
blocks (the standard integration layer), the compliance review checkpoints, and the process for
requesting a dispensation. Assess the SI's proprietary middleware proposal against the architecture.
If there's a real benefit, take it to the Architecture Board as a proposed dispensation or change to
standards. Ask procurement to align the signing date with the Board's decision, or to include a clause
making the contract conditional on architecture approval.

**C.** Draft an Architecture Contract that requires the standard integration layer and ask procurement
to include it in the commercial contract before signing.

**D.** Accept the SI's proprietary middleware because the SI is responsible for delivery, and update
the standards in the SIB to include it.

---
---

# Answer Key (gradient scoring)

| Q | 5 points | 3 points | 1 point | 0 points |
|---|---|---|---|---|
| 1 | C | B | D | A |
| 2 | A | D | C | B |
| 3 | D | C | A | B |
| 4 | B | A | D | C |
| 5 | C | D | B | A |
| 6 | A | B | D | C |
| 7 | D | B | C | A |
| 8 | B | C | A | D |

## Rationale

### Question 1 — Using the ADM with Agile Delivery Teams

| Option | Score | Why |
|---|---|---|
| A | 0 | It removes governance altogether, which contradicts TOGAF and the CIO's goal of keeping architectural direction. |
| B | 3 | It keeps governance and reduces the delay, but it's still a gate-style process. It doesn't adapt the ADM's levels or put architecture into the backlog. |
| C | 5 | It adapts the ADM properly for agile delivery. Strategic and segment architecture stay governed, detailed architecture evolves within those boundaries, constraints go into the backlog and acceptance criteria, compliance checks are lighter and more frequent, and the Architecture Board handles exceptions. |
| D | 1 | It moves the architect closer to the team, but it puts all decisions in one person, skips governance and records nothing. |

Review: [Adapting the ADM](../06-adapting-the-adm/adapting-the-adm.md) · [Introduction to the ADM: levels and iteration](../02-introduction-to-adm/introduction-to-adm.md)

### Question 2 — Security Across the Architecture

| Option | Score | Why |
|---|---|---|
| A | 5 | It treats security as running through every phase. It involves the right stakeholders including the OEM's terms, classifies data, assesses risk, adds controls across domains, checks earlier deliverables (iteration), and makes the requirements traceable for Phase G compliance. |
| B | 0 | A quick technical fix that leaves the underlying architecture problem untouched. It ignores the contractual and OEM constraints and the access-control problem. |
| C | 1 | It addresses security in only one domain, so data classification and application access are missed. It still treats security as mostly an implementation concern. |
| D | 3 | Good. It covers the current phases and makes the requirements traceable, but it doesn't involve Compliance or the Caterpillar terms, and it doesn't revisit the earlier deliverables. |

Review: [Adapting the ADM: security](../06-adapting-the-adm/adapting-the-adm.md) · [Guidelines & Techniques: Risk Management](../05-guidelines-and-techniques/guidelines-and-techniques.md) · [Requirements Management](../04-adm-phases/11-requirements-management.md)

### Question 3 — Technology Architecture Choices

| Option | Score | Why |
|---|---|---|
| A | 1 | It evaluates the alternative, but it bypasses the approved standards and changes the SIB after the fact rather than through governance. |
| B | 0 | It ignores the cloud-based VisionLink, the existing standards, and the connectivity requirement, which is a key technology requirement, not a matter for the mobile team. |
| C | 3 | It reuses the standards correctly, but it doesn't deal with the requirements specific to this scenario (hybrid DBS connectivity, offline field use) or say how to handle the engineer's alternative. |
| D | 5 | It reuses the repository and SIB, designs for the real requirements (cloud VisionLink, on-premises DBS, poor field connectivity), runs gap analysis, and sends any proposed change to standards through governance. |

Review: [Phase D](../04-adm-phases/06-phase-d-technology-architecture.md) · [Architecture Repository](../12-architecture-repository/architecture-repository.md)

### Question 4 — Sequencing the Migration in Phase F

| Option | Score | Why |
|---|---|---|
| A | 3 | Correct sequencing by dependencies, and the right deliverables, but it doesn't deal with the VP's request or define value measures for the CFO's funding gates. |
| B | 5 | It uses the full Phase F prioritization: value, dependencies, risk and resources. It meets the VP's need without breaking the dependency on T1, schedules around the freeze, defines a value measure for each transition, and gets the roadmap and plan approved through governance. |
| C | 0 | It reverses the dependencies and creates throw-away integration, which contradicts the Phase E design. |
| D | 1 | It tries to remove the constraint rather than plan within it, and it ignores the CFO's stated funding approach. |

Review: [Phase F](../04-adm-phases/08-phase-f-migration-planning.md) · [Guidelines & Techniques: Migration Planning](../05-guidelines-and-techniques/guidelines-and-techniques.md)

### Question 5 — An Acquisition Triggers Change

| Option | Score | Why |
|---|---|---|
| A | 0 | Under-reaction. A change to the enterprise's scope and baseline is treated as a deployment task. |
| B | 1 | It recognizes that the architecture must change, but it misclassifies a change of this size and leaves architectural differences to Phase G. |
| C | 5 | It classifies the change correctly as re-architecting, triggers a new cycle with a Request for Architecture Work, reuses existing assets, avoids disrupting work in progress, and records everything through governance. |
| D | 3 | It classifies the change correctly, but stopping all current work is an over-reaction that throws away value already being delivered. |

Review: [Phase H](../04-adm-phases/10-phase-h-architecture-change-management.md)

### Question 6 — Reuse Through the Enterprise Continuum and Repository

| Option | Score | Why |
|---|---|---|
| A | 5 | Segment architecture with reuse classified through the Enterprise Continuum (industry → organization-specific, ABBs → SBBs). It develops only the real differences, manages the stakeholder's concern, and governs against enterprise principles. |
| B | 3 | It has the right idea about reuse, but it doesn't use the industry model, doesn't address the manager's concern, and doesn't mention governance. |
| C | 0 | It ignores the repository and continuum, duplicates effort, and risks inconsistent architectures across business units. |
| D | 1 | Reuse taken too far. It ignores real business differences, such as critical SLAs and regulatory logs. |

Review: [Enterprise Continuum](../11-enterprise-continuum/enterprise-continuum.md) · [Architecture Repository](../12-architecture-repository/architecture-repository.md) · [Adapting the ADM: segment architecture](../06-adapting-the-adm/adapting-the-adm.md) · [Building Blocks](../09-building-blocks/building-blocks.md)

### Question 7 — Views for Different Stakeholders

| Option | Score | Why |
|---|---|---|
| A | 0 | It confuses transparency with communication. The same models for every audience address nobody's concerns, which is the problem viewpoints exist to solve. |
| B | 3 | Correct principle (a tailored, consistent view for each audience), but it doesn't go through concerns to viewpoints or validate the views with each audience. |
| C | 1 | It simplifies, but a single deck for everyone still ignores the very different concerns of the three groups. |
| D | 5 | The full method: concerns → viewpoint → view, each built from the same repository models for consistency, and validated with representatives of each audience. |

Review: [Views, Viewpoints & Stakeholders](../08-views-viewpoints-stakeholders/views-viewpoints-stakeholders.md) · [Content Metamodel](../13-content-framework-metamodel/content-framework-metamodel.md)

### Question 8 — Governing an Outsourced Implementation

| Option | Score | Why |
|---|---|---|
| A | 1 | It involves the Board eventually, but only after the commitments are made, which leaves little leverage. |
| B | 5 | A full Architecture Contract covering requirements, standards, checkpoints and dispensations. The deviation is assessed on its merits and routed to the Architecture Board, and the commercial timing is aligned with the architecture decision. |
| C | 3 | It gets an Architecture Contract in place, but it rejects the SI's proposal without assessing it and doesn't involve the Board. |
| D | 0 | It hands architecture decisions to the supplier and changes standards with no governance. |

Review: [Architecture Governance](../07-architecture-governance/architecture-governance.md) · [Phase G](../04-adm-phases/09-phase-g-implementation-governance.md)

## Interpreting your score

| Score | What it means |
|---|---|
| 32–40 | Ready to book the exam. |
| 24–31 | Passing. Review every 3-point choice and find the constraint or stakeholder you missed. |
| 16–23 | Not yet. Re-read the [technique guide](01-scenario-technique.md), then retake [Mock Exam 1](mock-exam-1.md) after a week. |
| < 16 | Go back to the Part 1 topic files and the ADM phase step lists. |
