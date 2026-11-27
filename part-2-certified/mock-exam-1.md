# Mock Exam 1 — TOGAF 10 Part 2 (Practitioner)

8 scenario questions, each with 4 options scored **5 / 3 / 1 / 0** (best / second-best / third-best /
distractor). Simulate real conditions: **90 minutes, open book (the TOGAF Standard only).**
Pass mark: **24/40 (60%)**. The gradient answer key, with a rationale for **every** option, is at the end.
Don't scroll down until you have finished.

All scenarios are set at **Cornerstone CAT** ([company profile](../scenario/company-profile.md)).
If you haven't yet, read the [scenario technique guide](01-scenario-technique.md) first.

This exam focuses on: Preliminary Phase, Phase A, Phase B, Phase C (Data), Phase E, Phase G, Risk
Management, and Requirements Management. [Mock Exam 2](mock-exam-2.md) covers the rest of the syllabus.

---

## Question 1 — Establishing the Architecture Capability

**Scenario.** Cornerstone CAT has never had a formal EA function. Architecture decisions have so far been
made project by project, mostly by the DBS vendor's consultants. The CIO has secured CEO sponsorship to
create a small EA team (three architects) to support the Connected Predictive Service initiative and
future DBS modernization. The CEO wants evidence of value within six months.

Several existing practices must be respected. The company already runs a monthly IT Steering Committee
chaired by the CIO. Caterpillar Inc. imposes brand and integration standards on all dealers (for example,
mandatory SIS2 and VisionLink integration). The company's project management office uses an agile-leaning
delivery method for software work. One of the new architects proposes adopting TOGAF "in full, exactly as
written" so that nothing is missed.

**Question.** Which of the following is the best approach for setting up the architecture capability?

**A.** Run the Preliminary Phase. Define the scope of the enterprise affected and draft Architecture
Principles with the CIO. Adopt TOGAF as the method, set up a new Architecture Board to govern all
architecture work, and start Phase A for Connected Predictive Service as soon as the Board has met.

**B.** Run the Preliminary Phase, tailored to Cornerstone CAT. Define the enterprise scope and the
organizational model for EA, identify the existing governance (the IT Steering Committee) and decide how
the architecture governance role will fit into it, for example as a recurring Architecture Board agenda
inside or alongside the committee. Develop Architecture Principles with business and IT stakeholders.
Record the Caterpillar mandates as constraints and standards in the Architecture Repository. Tailor the
ADM and its deliverables to work with the PMO's agile-leaning delivery. Then use Connected Predictive
Service as the first, value-focused engagement.

**C.** Adopt TOGAF exactly as written, as the architect proposes, to make sure the framework is complete.
Produce every deliverable and artifact the Architecture Content Framework describes before starting any
engagement, so that the repository is fully populated.

**D.** Skip the Preliminary Phase because the six-month deadline is tight. Start Phase A for Connected
Predictive Service immediately and define principles and governance later, once early results have
earned credibility.

---

## Question 2 — Stakeholder Concerns in the Architecture Vision

**Scenario.** The EA team has received a Request for Architecture Work for Connected Predictive Service and
is in Phase A. The Architecture Vision must show how telematics fault codes from VisionLink will
trigger predictive maintenance work orders in the DBS, check parts availability, and push alerts to Fleet
Customers through the customer portal.

The **VP of Sales & Rental** is unenthusiastic. They believe the initiative helps only Product Support
and will take IT capacity away from a rental-financing project they care about. The **Fleet Customers**
(represented by two large mining contractors) are very interested but worried that machine-location data
could be shared with competitors. The **CEO** is the ultimate decision maker and has asked to see "one
page" on why this matters. The architect has drafted a detailed 40-page Vision document using standard
TOGAF diagrams.

**Question.** What should the architect do to get the Architecture Vision approved?

**A.** Send the 40-page Vision to all stakeholders for review and comment, with a two-week deadline, then
consolidate the feedback and submit the revised document to the CEO for approval.

**B.** Prepare a short summary of the Vision for the CEO that shows the business value of Connected
Predictive Service, and ask the CEO to approve it so that the VP of Sales & Rental has to support the
initiative.

**C.** Remove the Fleet Customer portal alerts from scope to avoid the data-privacy concern, and get the
VP of Sales & Rental's support by adding the rental-financing project to the initiative's scope.

**D.** Use stakeholder analysis to classify each stakeholder and build views for their concerns.
Give the CEO a one-page value view linked to business goals. Show the VP of Sales & Rental how
predictive maintenance also improves rental fleet availability (rental units are monitored through
telematics), and address the capacity concern in the Statement of Architecture Work's plan. Give Fleet
Customers a view showing how location data will be controlled, and record data-privacy requirements and
an initial security principle. Then seek formal approval of the Statement of Architecture Work and the
Architecture Vision.

---

## Question 3 — Business Architecture for the Service Value Stream

**Scenario.** Phase B is under way. The architecture team has documented the baseline "Repair Equipment"
value stream: customer calls → service advisor creates a DBS work order → technician dispatched →
technician diagnoses → parts ordered (often a second trip) → repair → invoice. The target vision is
proactive: fault code detected → work order created automatically → parts pre-staged → technician
dispatched with a complete kit.

The **VP of Product Support** wants Phase B to end with a list of applications to buy. The **Parts
Manager** says the target state doesn't show how parts pre-staging affects the regional warehouses. The
team has a business capability map, but it lists only the capabilities within Service.

**Question.** Which of the following best describes how the architect should complete Phase B?

**A.** Extend the capability map to cover the capabilities that cross business units, including Parts
(inventory management, warehouse fulfillment) and Telematics (fault-code monitoring). Map the target
value stream stages to those capabilities. Run gap analysis between the baseline and target Business
Architecture, including the warehouse impact the Parts Manager raised. Record the resulting business
requirements and candidate roadmap components. Explain to the VP of Product Support that application
choices will follow in Phase C and Phase E, based on these business requirements.

**B.** Finish the target value stream as drawn and run gap analysis on the Service capabilities only,
because Service is the initiative's sponsor business unit. Treat the warehouse issue as a Phase D
logistics question.

**C.** Extend the capability map to include Parts and Telematics and run gap analysis across the
value stream. Because the sponsor has asked for it, also produce an initial list of candidate Field
Service Management products to include in the Phase B outputs.

**D.** Agree with the VP of Product Support that the business problem is already well understood. Select
a Field Service Management package now and use its standard process model as the target Business
Architecture.

---

## Question 4 — Data Architecture Under OEM Constraints

**Scenario.** In Phase C (Data), the team is defining the shared data entities Machine, Work Order, Part
and Fault Code. Today the Machine entity is defined differently in the DBS (by serial number and
customer), in VisionLink (by Caterpillar asset ID), and in the Rental Fleet Management tool (by internal
rental unit number). Caterpillar Inc. owns the VisionLink and SIS2 data definitions, and Cornerstone CAT
cannot change them.

An architecture principle approved in the Preliminary Phase states: **"Machine Data Is a Shared Enterprise
Asset."** A developer on the Field Service Mobile App team suggests that the simplest fix is to make
the DBS serial number the single key and ask Caterpillar to change VisionLink to match.

**Question.** What is the best approach for the Data Architecture?

**A.** Use the DBS serial number as the enterprise key, because the DBS is the system of record for
work orders, and plan to re-key VisionLink data during a nightly batch import.

**B.** Accept the developer's suggestion and submit a formal request to Caterpillar to adopt the DBS
serial number in VisionLink, pausing Phase C until Caterpillar responds.

**C.** Define a logical enterprise Machine entity with a cross-reference (identity mapping) between the
DBS serial number, the Caterpillar asset ID and the rental unit number. Treat Caterpillar's definitions
as externally owned and fixed. Build data entity/business function and application/data matrices to
show who creates and uses each entity. Document data governance ownership (who is the steward of the
master Machine record) in line with the "shared enterprise asset" principle. Record any gaps, such as
the lack of real-time identity matching, for Phase E.

**D.** Define a logical Machine entity with an identity cross-reference between the three identifiers,
and document which applications create and read it. Leave data ownership and stewardship until Phase G,
when the implementation teams can decide.

---

## Question 5 — Choosing a Solution Approach in Phase E

**Scenario.** Phases B through D have identified the following consolidated gaps for Connected Predictive
Service: (1) no event-driven link between VisionLink fault codes and DBS work orders, (2) no real-time
SIS2 parts lookup, (3) the Field Service Mobile App requires data to be entered twice, and (4) the customer
portal has no telematics view.

Three solution options are on the table: **extend the DBS** (the vendor says it's possible but expensive
and the DBS end-of-support date is in four years), **buy a Field Service Management (FSM) package**, or
**build integration middleware** (an API/event layer). The CIO's DBS modernization program will replace
the DBS within five years. The CFO wants visible benefit within 12 months.

**Question.** Which of the following is the best approach for the architect in Phase E?

**A.** Recommend extending the DBS, because it's the system of record and the vendor already knows it.
Leave the other options out of the analysis to save time.

**B.** Consolidate the gaps and dependencies across domains, then assess the three options against the
business requirements, the five-year DBS replacement, and the 12-month benefit target, for example
favoring a reusable integration layer that survives the DBS replacement. Group the work into work
packages. Define Transition Architectures that deliver early value (for example, event-driven fault-code
to work-order integration in the first transition). Identify the building blocks that can be reused.
Review the approach with stakeholders, including the DBS modernization program, before moving to Phase
F.

**C.** Choose the FSM package because it closes the most gaps, and pass the implementation planning
directly to the selected vendor.

**D.** Consolidate the gaps and evaluate the three options against the business requirements and
the 12-month benefit target, then group the work into work packages and Transition Architectures.
Do not consider the DBS modernization program here, because it is a separate initiative.

---

## Question 6 — A Compliance Problem During Implementation

**Scenario.** Phase G is in progress. An Architecture Contract has been signed with the internal team
delivering the first Transition Architecture. One of its terms is that every system integration with the
DBS must go through the new integration layer (an Architecture Building Block defined in Phase C and
Phase D).

A compliance review finds that the Field Service Mobile App team has added direct database access to the
DBS for work-order updates to hit a field pilot date in three weeks. The team lead argues that the
integration layer's work-order API won't be ready for another two months and that the pilot is critical
for the VP of Product Support. The VP supports the team.

**Question.** What is the best course of action?

**A.** Record the non-compliance in the compliance assessment and ask the team to raise a formal request
for a dispensation, which the Architecture Board will decide. Plan to remove the direct access once the
API is available.

**B.** Allow the direct database access because the pilot has executive support. Record the deviation in
the Governance Log for later review.

**C.** Stop the pilot until the integration layer is ready, because the Architecture Contract requires
it.

**D.** Record the non-compliance in the compliance assessment and refer it to the Architecture Board.
Recommend a **time-limited dispensation** for the pilot only, with conditions: limited scope (work-order
updates only), a written removal date tied to when the API is delivered, and data integrity safeguards.
Record the decision in the Governance Log and update the Architecture Contract or delivery plan to
include the remediation. Also find out why the API is late and whether it affects the transition plan.

---

## Question 7 — Managing Risk in the Migration

**Scenario.** The team is assessing the risks of cutting over from the current nightly SIS2 batch parts
lookup to the new real-time SIS2 integration. Two main risks have been identified: (1) Caterpillar's
SIS2 API may have outages, leaving technicians in the field unable to look up parts, and (2) parts
pricing could be shown incorrectly during cutover. For risk (1), before any mitigation, the likelihood is
estimated as medium and the impact as high, because field repairs would stop.

The VP of Product Support wants the risk "removed completely" before go-live. The architect has proposed
keeping the nightly batch file as a fallback cache for 90 days after cutover.

**Question.** Which statement best describes how the architect should handle these risks?

**A.** Classify both risks, assess their initial risk using likelihood and impact, and propose mitigation
(the fallback batch cache for risk 1). Document the results in the risk register and implementation
plan.

**B.** Explain to the VP that risk can never be removed completely, so the project should go live as
planned and address problems as they arise.

**C.** Classify the risks and assess their **initial risk** (risk 1: medium likelihood, high impact).
Identify mitigations: the 90-day fallback cache and monitoring of the SIS2 API for risk 1, and
validation of pricing against the batch data during cutover for risk 2. Then reassess the **residual
risk** after mitigation and explain to the VP that it is acceptably low but not zero. Get the business
owner to formally accept the residual risk. Record the risks, mitigations and owners in the
implementation and migration planning, and monitor them through Phase G.

**D.** Since the VP wants zero risk, delay the cutover until Caterpillar guarantees 100% SIS2 API
availability in a contract amendment.

---

## Question 8 — A New Requirement Mid-Cycle

**Scenario.** The team is in Phase C (Applications) for Connected Predictive Service. Caterpillar Inc.
announces a new dealer mandate: within 18 months, all dealers must send warranty claims to
Caterpillar's new cloud warranty platform through an API, instead of the current monthly file upload.
Warranty claims start as DBS work orders, so the mandate touches the same work-order and integration
areas the team is designing.

The project manager wants to treat this as "out of scope, for a future project". The Compliance/Finance
lead is concerned because warranty cost recovery is significant revenue and the audit trail must be
preserved.

**Question.** How should the architect handle this new requirement?

**A.** Record the mandate as a new requirement in the requirements repository through the Requirements
Management process. Assess its impact on the current phase and on the phases already completed (for
example, Business Architecture for the warranty process and Data Architecture for the warranty claim
entities). Work with the sponsor and stakeholders, including Compliance/Finance, to decide whether to
bring it into the current scope, given that it overlaps with the integration layer being designed.
Update the affected architecture and the Statement of Architecture Work if the scope changes.

**B.** Add the requirement to the Phase C Application Architecture design immediately, because it's a
Caterpillar mandate, and design the warranty API integration as part of the current integration layer.

**C.** Record the mandate in the requirements repository and assess its impact on the current Application
Architecture. Recommend to the sponsor that the warranty API be included in the current integration
layer design.

**D.** Agree with the project manager and leave the mandate out. It can be handled in a future ADM
cycle when the warranty project starts.

---
---

# Answer Key (gradient scoring)

Score each question with the table, add up your points, and compare the total with the pass mark of 24/40.

| Q | 5 points | 3 points | 1 point | 0 points |
|---|---|---|---|---|
| 1 | B | A | D | C |
| 2 | D | B | A | C |
| 3 | A | C | B | D |
| 4 | C | D | A | B |
| 5 | B | D | C | A |
| 6 | D | A | B | C |
| 7 | C | A | D | B |
| 8 | A | C | B | D |

## Rationale

### Question 1 — Establishing the Architecture Capability

| Option | Score | Why |
|---|---|---|
| A | 3 | Correct phase and good activities, but it sets up a *new* Architecture Board without fitting in the existing IT Steering Committee, and it ignores the Caterpillar mandates and the PMO's agile delivery. It's a correct but generic Preliminary Phase. |
| B | 5 | A tailored Preliminary Phase. It reuses the existing governance, involves business stakeholders in the principles, records the OEM mandates as constraints and standards, adapts the ADM to agile delivery, and picks a value-focused first engagement that meets the CEO's six-month expectation. |
| C | 0 | TOGAF is meant to be tailored. Producing every artifact before any engagement contradicts that and wastes the six-month window. |
| D | 1 | It starts delivering value quickly, but skipping principles and governance creates exactly the project-by-project decision-making the CEO wants to stop. |

Review: [Preliminary Phase](../04-adm-phases/01-preliminary-phase.md) · [Architecture Capability Framework](../14-architecture-capability-framework/architecture-capability-framework.md) · [Adapting the ADM](../06-adapting-the-adm/adapting-the-adm.md)

### Question 2 — Stakeholder Concerns in the Architecture Vision

| Option | Score | Why |
|---|---|---|
| A | 1 | It involves stakeholders, but with one document that addresses nobody's specific concerns. The CEO asked for one page. Ignoring that fails the purpose of viewpoints and views. |
| B | 3 | It gives the key decision maker a view tailored to the CEO, but it uses the CEO's authority to override the VP rather than dealing with the VP's concern, and it ignores the Fleet Customers' privacy concern. |
| C | 0 | It changes scope to avoid stakeholders rather than managing them, removes part of the core business driver, and adds unrelated scope. |
| D | 5 | Proper stakeholder management. It classifies stakeholders, builds a view for each set of concerns, links the VP's interests to the initiative (rental fleet availability), records the privacy requirement and a security principle, and seeks formal approval of the Statement of Architecture Work and the Vision. |

Review: [Phase A](../04-adm-phases/02-phase-a-architecture-vision.md) · [Views, Viewpoints & Stakeholders](../08-views-viewpoints-stakeholders/views-viewpoints-stakeholders.md)

### Question 3 — Business Architecture for the Service Value Stream

| Option | Score | Why |
|---|---|---|
| A | 5 | Correct Phase B scope. It covers the capabilities that cross business units, maps the value stream to capabilities, runs gap analysis that includes the Parts concern, records requirements and roadmap components, and correctly puts application selection in later phases. |
| B | 1 | It runs gap analysis, but on too narrow a scope, and it pushes a business (warehouse process) concern to the wrong phase. |
| C | 3 | It gets most of Phase B right, but listing products in Phase B is early. Solution selection belongs in Phase E, informed by Phase C and Phase D. |
| D | 0 | It takes a product's process as the business architecture. This is technology first and skips Phase B entirely. |

Review: [Phase B](../04-adm-phases/03-phase-b-business-architecture.md) · [Key Concepts: Capability](../03-key-concepts/key-concepts.md) · [Guidelines & Techniques: Gap Analysis](../05-guidelines-and-techniques/guidelines-and-techniques.md)

### Question 4 — Data Architecture Under OEM Constraints

| Option | Score | Why |
|---|---|---|
| A | 1 | It gives an enterprise identity, but it relies on a batch re-keying workaround, keeps VisionLink data effectively separate, and misses governance of the shared asset. |
| B | 0 | It ignores the stated constraint that Caterpillar owns and won't change its definitions, and it stops the architecture work while waiting on an external party. |
| C | 5 | It respects the external constraint, applies the principle through stewardship and governance, uses the right Phase C Data artifacts (the matrices), and passes the gaps on to Phase E. |
| D | 3 | The design is technically right, but data ownership is an architecture decision that the principle requires now. Leaving it to implementation teams in Phase G is too late. |

Review: [Phase C — Data Architecture](../04-adm-phases/04-phase-c-data-architecture.md) · [Guidelines & Techniques: Architecture Principles](../05-guidelines-and-techniques/guidelines-and-techniques.md)

### Question 5 — Choosing a Solution Approach in Phase E

| Option | Score | Why |
|---|---|---|
| A | 0 | It decides before assessing the options, ignores the DBS end-of-support and replacement plans, and drops the objective comparison Phase E requires. |
| B | 5 | Correct Phase E activities (consolidating gaps, assessing options, work packages, Transition Architectures, reuse). It also deals with all the constraints: the 12-month value target and the dependency on DBS modernization. |
| C | 1 | It picks a solution, but without assessing it, and it hands migration planning to a vendor rather than keeping it in Phase F under architecture governance. |
| D | 3 | Correct activities, but it ignores a major dependency. Phase E specifically consolidates dependencies across initiatives, and the DBS replacement directly affects which option is sensible. |

Review: [Phase E](../04-adm-phases/07-phase-e-opportunities-and-solutions.md) · [Building Blocks](../09-building-blocks/building-blocks.md)

### Question 6 — A Compliance Problem During Implementation

| Option | Score | Why |
|---|---|---|
| A | 3 | Correct governance route (compliance assessment, dispensation, Architecture Board), but it lacks the conditions, the Governance Log entry, and the follow-up on the underlying delay to the API. |
| B | 1 | It at least records the deviation, but it lets executive pressure override the Architecture Contract with no formal dispensation. |
| C | 0 | An over-reaction. TOGAF provides dispensations for exactly this situation, and stopping a critical pilot without considering one ignores the business need. |
| D | 5 | Full governance. The Architecture Board decides on a conditional, time-limited dispensation, the decision is logged, the remediation is added to the contract or plan, and the root cause (the API delay) is assessed for its impact on the transition plan. |

Review: [Phase G](../04-adm-phases/09-phase-g-implementation-governance.md) · [Architecture Governance](../07-architecture-governance/architecture-governance.md)

### Question 7 — Managing Risk in the Migration

| Option | Score | Why |
|---|---|---|
| A | 3 | It follows the risk process correctly up to mitigation, but it leaves out the **residual risk** assessment and the business owner's acceptance, which is how to answer the VP's "remove completely" demand. |
| B | 0 | It's true that risk can't be zero, but this gives up on risk management altogether. |
| C | 5 | The full TOGAF risk management approach: classify, assess initial risk, mitigate, reassess residual risk, get formal acceptance, then monitor through implementation. It manages the VP's expectations with evidence. |
| D | 1 | It deals with the risk, but in an unrealistic way, and makes the plan depend on an external party. That ignores the mitigation already available. |

Review: [Guidelines & Techniques: Risk Management](../05-guidelines-and-techniques/guidelines-and-techniques.md) · [Phase F](../04-adm-phases/08-phase-f-migration-planning.md)

### Question 8 — A New Requirement Mid-Cycle

| Option | Score | Why |
|---|---|---|
| A | 5 | The full Requirements Management approach. The requirement is recorded centrally, its impact is assessed across current *and* earlier phases (the ADM is iterative), the stakeholders including Compliance/Finance decide on scope, and the Statement of Architecture Work is updated if scope changes. |
| B | 1 | It reacts to the mandate, but it changes scope without assessment or sponsor approval, and it ignores the impact on the Business and Data architectures. |
| C | 3 | It uses the requirements repository and assesses impact, but only on the current phase. It also skips the Compliance/Finance concern and the formal update to the scope. |
| D | 0 | Under-reaction. It ignores a binding OEM mandate that directly overlaps the design being done now, which means certain rework later. |

Review: [Requirements Management](../04-adm-phases/11-requirements-management.md) · [Phase C — Application Architecture](../04-adm-phases/05-phase-c-application-architecture.md)

## Interpreting your score

| Score | What it means |
|---|---|
| 32–40 | Ready. You consistently pick the most complete answer. |
| 24–31 | Passing. Review where you chose 3-point options, usually because you missed a secondary stakeholder or constraint. |
| 16–23 | Not yet. Re-read the [technique guide](01-scenario-technique.md) and the ADM phase step lists, then take [Mock Exam 2](mock-exam-2.md). |
| < 16 | Go back to the Part 1 topic files. Part 2 needs solid phase knowledge. |
