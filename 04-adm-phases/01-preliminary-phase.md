# Preliminary Phase

## Objective

Prepare the organization to do enterprise architecture successfully. This phase happens (mostly) once,
before any specific architecture project (Phase A onward) begins, and answers: "Who is doing architecture
here, using what principles, governed by whom, and using how much of TOGAF?"

## Key Activities

1. **Determine the Architecture Capability desired** — scope, maturity level, and organizational placement
   of the EA function (this links forward to `14-architecture-capability-framework/`).
2. **Establish the Architecture Governance framework** — who approves architecture decisions, what boards
   exist (see `07-architecture-governance/`).
3. **Define and establish the Architecture Team and organization** — roles, responsibilities, RACI.
4. **Identify and establish Architecture Principles** — a small set of general rules and guidelines that
   inform and support how an organization sets about fulfilling its mission (e.g., "Data is a shared
   asset," "Technology independence"). Each principle has a defined structure: **Name, Statement,
   Rationale, Implications**.
5. **Tailor TOGAF** — select which parts of the standard, which deliverables/artifacts, and which
   terminology the organization will actually use (TOGAF is deliberately generic; this is where it becomes
   organization-specific).
6. **Select and implement supporting tools** for architecture work (modeling tools, repositories).

## Inputs / Outputs

- **Inputs**: TOGAF itself, other architecture frameworks the org may want to blend in, existing
  organizational models (business strategy, existing governance models).
- **Outputs**: Organizational Model for Enterprise Architecture, tailored Architecture Framework,
  Architecture Principles, initial Architecture Repository structure, restated business
  principles/goals/drivers.

## Cornerstone CAT Walkthrough

Before "Connected Predictive Service" is scoped in Phase A, the CIO runs a Preliminary Phase effort:
- Charters an **Architecture Board** with the CIO, VP Product Support, VP Sales & Rental, and a Caterpillar
  OEM liaison (since some data feeds — SIS2, VisionLink — are governed by the OEM's own standards).
- Agrees on **Architecture Principles**, e.g.:
  - *Name*: "Machine Data Is a Shared Enterprise Asset."
    *Statement*: Machine telematics and service history data must be accessible to any authorized business
    function that needs it, not owned or siloed by the team that first integrated it.
    *Rationale*: The core business problem (disconnected systems) is a direct violation of this principle
    today.
    *Implications*: Any new integration must publish data through a shared, governed interface, not a
    point-to-point feed.
- **Tailors TOGAF**: decides it will use the ADM phases and the Content Metamodel's core entities, but will
  skip some of the more elaborate optional artifacts (e.g., won't produce every catalog TOGAF lists,
  only the ones relevant to a mid-sized dealership).
- Picks a lightweight architecture repository tool (a shared wiki + diagramming tool) rather than a
  full enterprise architecture suite, appropriate to its size.

## Key Terms to Memorize

- **Architecture Principle** — general rule/guideline with four required parts: Name, Statement,
  Rationale, Implications.
- **Tailoring** — adapting TOGAF's generic method/content to an organization's specific needs; happens in
  the Preliminary Phase (and can be revisited).
- **Organizational Model for Enterprise Architecture** — defines the architecture team, roles, and how EA
  fits into the org's governance.

## Practice Questions

**1. When does the Preliminary Phase typically occur relative to the rest of the ADM?**
A. After Phase H, as a closing activity
B. Before Phase A, to establish the organization's capability to do architecture
C. Only during Phase C
D. It replaces Phase A entirely
<details><summary>Answer</summary>
**B**. The Preliminary Phase sets up governance, principles, and tailoring before a specific architecture
project (starting at Phase A) begins.
</details>

**2. Which four elements must every Architecture Principle include?**
A. Owner, Cost, Risk, Deadline
B. Name, Statement, Rationale, Implications
C. Title, Diagram, Stakeholder, Version
D. Scope, Budget, Sponsor, Metric
<details><summary>Answer</summary>
**B**. This is the defined, testable structure of an Architecture Principle in TOGAF.
</details>

**3. "Tailoring TOGAF" primarily means:**
A. Ignoring the ADM entirely
B. Adapting the generic framework's method, content, and terminology to an organization's specific context
C. Renaming Phase B to Phase X
D. Something only Caterpillar's OEM can authorize
<details><summary>Answer</summary>
**B**. TOGAF is intentionally generic and expects organizations to select and adapt the parts relevant to
them during (primarily) the Preliminary Phase.
</details>

**4. At Cornerstone CAT, chartering an Architecture Board with representation from Product Support,
Sales & Rental, and a Caterpillar OEM liaison is an example of which Preliminary Phase activity?**
A. Migration Planning
B. Establishing the Architecture Governance framework and Architecture Team
C. Defining the Data Architecture
D. Performing a compliance assessment in Phase G
<details><summary>Answer</summary>
**B**. Setting up who governs architecture decisions (a board) and who the architecture team/stakeholders
are is core Preliminary Phase work.
</details>

**5. Why might a mid-sized dealership like Cornerstone CAT choose NOT to produce every catalog/artifact
TOGAF describes?**
A. TOGAF forbids skipping any artifact
B. Tailoring allows selecting only the deliverables/artifacts appropriate to the organization's size and needs
C. Skipping artifacts violates Requirements Management
D. Artifacts can only be produced in Phase G
<details><summary>Answer</summary>
**B**. Tailoring explicitly includes choosing which of TOGAF's many optional artifacts/deliverables are
actually useful given the organization's scale and maturity.
</details>
