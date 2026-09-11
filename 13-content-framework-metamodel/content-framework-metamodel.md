# 13. Architecture Content Framework & Content Metamodel

## What the Content Framework Is

The **Architecture Content Framework** provides a detailed model of architectural work products: it
defines the structural kinds of things an architecture description consists of (Deliverables, Artifacts,
Building Blocks — Unit 10) and, at its core, the **Content Metamodel**: the actual entities that make up
an enterprise architecture and the relationships between them. If Unit 10 taught you the *categories* of
work product, this unit teaches you the *specific entity types* that populate the Business, Data,
Application, and Technology Architectures.

## Core Content Metamodel Entities (by domain)

| Domain | Key Entities |
|---|---|
| **Business** | Actor, Business Service, Business Function, Business Process, Organization Unit, Business Role, Value Stream |
| **Data** | Data Entity, Data Component |
| **Application** | Application Component, Application Service, Interface |
| **Technology** | Technology Component, Technology Service, Platform Service |
| **Cross-cutting** | Requirement, Constraint, Assumption, Gap, Principle |

## Core vs. Extensions

TOGAF's metamodel has a **Core** content metamodel (the minimum entities needed to support foundational
architecture) plus optional **Extensions** an organization can adopt for more specialized needs (e.g.,
Governance Extension for detailed compliance tracking, Motivation Extension for linking architecture to
drivers/goals/objectives, Services Extension for SOA detail). Tailoring the metamodel (decided in the
Preliminary Phase, Unit 4) means choosing which extensions, if any, are actually needed.

## Relationships (the "why it's a metamodel, not just a list")

The value of the metamodel isn't the entity list — it's that entities have **defined relationships** to
each other, which is what makes cross-domain traceability possible: a Business Service can be **realized
by** one or more Application Services; an Application Service can be **realized by** one or more
Application Components; an Application Component can be **deployed on** Technology Components. This
traceability chain is exactly what lets an architect answer "if I change this piece of technology, what
business capability is ultimately affected?"

```mermaid
flowchart LR
    BS[Business Service] -- realized by --> AS[Application Service]
    AS -- realized by --> AC[Application Component]
    AC -- deployed on --> TC[Technology Component]
    DE[Data Entity] -- accessed by --> AC
```

## Cornerstone CAT Walkthrough

Mapping the "Connected Predictive Service" initiative onto the Core Content Metamodel:

- **Business Service**: "Predictive Maintenance Scheduling" (a service the business offers/relies on).
- realized by → **Application Service**: "Fault Alert Generation Service" (a logical service exposed by
  software).
- realized by → **Application Component**: the iPaaS vendor's fault-processing module (the SBB from Unit 9).
- deployed on → **Technology Component**: the cloud compute platform hosting the Integration Hub (from
  Phase D).
- The Application Component **accesses** the **Data Entity** "Fault Code Event" (from Phase C's Data
  Architecture).
- **Organization Unit**: "Product Support — Dispatch" **performs** the **Business Process**: "Triage and
  Schedule Predictive Maintenance Visit," which **realizes** part of the Business Service above.
- **Requirement**: "Cache TTL for OEM-sourced fault data must not exceed 15 minutes" (from the Phase G
  compliance issue, Unit 4) is captured as a **Constraint** entity, formally linked in the metamodel to the
  Application Component it constrains — not just noted informally in a meeting summary.

**Tailoring decision**: Cornerstone CAT's Preliminary Phase tailoring decided to adopt the **Motivation
Extension** (to formally link the "Predictive Maintenance Scheduling" Business Service back to the
strategic driver "reduce unplanned downtime for top fleet accounts"), but skipped the more elaborate
Services Extension detail, since it isn't building a full internal SOA governance program — an example of
choosing extensions based on actual organizational need (Unit 6, Adapting the ADM).

**Why this matters for the exam and for real architecture work**: because the relationships are formally
defined (Business Service → Application Service → Application Component → Technology Component), when
Caterpillar deprecates the old VisionLink API version (the Phase H incremental-change example, Unit 4),
the architect can trace *exactly* which Application Component is affected, which Technology Component it
runs on, and ultimately which Business Service could be disrupted if the update isn't made in time — a
direct, structured impact analysis, rather than tribal knowledge.

## Key Terms to Memorize

- **Content Metamodel** — the specific entity types (Business Service, Application Component, Data Entity,
  Technology Component, etc.) and their relationships, underlying all architecture content.
- **Core** metamodel — the minimum required entity set; **Extensions** — optional additional entity sets
  for specialized needs (Governance, Motivation, Services extensions, etc.).
- Relationships like "realized by" and "deployed on" enable **cross-domain traceability/impact analysis**.

## Practice Questions

**1. What is the primary purpose of the Content Metamodel?**
A. To list every stakeholder in the organization
B. To define the specific entity types (Business Service, Application Component, Data Entity, etc.) and their relationships, enabling structured cross-domain traceability
C. To replace the ADM
D. To define ADM phase sequencing
<details><summary>Answer</summary>
**B**. The metamodel's value is precisely the defined entities and relationships enabling traceability.
</details>

**2. Which relationship correctly connects a Business Service to the technology that ultimately supports it?**
A. Business Service → deployed on → Technology Component (directly, skipping application layers)
B. Business Service → realized by → Application Service → realized by → Application Component → deployed on → Technology Component
C. Technology Component → realized by → Business Service
D. There is no defined relationship path between these entities
<details><summary>Answer</summary>
**B**. This is the correct, layered traceability chain from business down to technology.
</details>

**3. What is the difference between the Core content metamodel and an Extension?**
A. There is no difference
B. Core is the minimum required entity set; Extensions are optional additional entities for specialized needs like governance or motivation
C. Extensions replace the Core entirely
D. Extensions are only used in Phase A
<details><summary>Answer</summary>
**B**. Organizations tailor which extensions (if any) to adopt on top of the mandatory Core.
</details>

**4. At Cornerstone CAT, formally linking "Predictive Maintenance Scheduling" back to the strategic driver
"reduce unplanned downtime" uses which metamodel extension?**
A. Governance Extension
B. Motivation Extension
C. Services Extension
D. No extension is needed for this
<details><summary>Answer</summary>
**B**. The Motivation Extension exists specifically to link architecture entities to drivers, goals, and objectives.
</details>

**5. Why can Cornerstone CAT's architect precisely determine the business impact of Caterpillar
deprecating the VisionLink API, rather than relying on guesswork?**
A. Because Phase H forbids technical changes
B. Because the metamodel's defined relationships (Business Service → Application Service → Application Component → Technology Component) enable structured impact tracing
C. Because the Architecture Board manually re-derives this every time from scratch
D. Because the Enterprise Continuum classification alone provides this
<details><summary>Answer</summary>
**B**. This traceability is the direct, practical payoff of a well-defined Content Metamodel.
</details>
