# Phase C: Application Architecture

## Objective

Develop the target Application Architecture — a blueprint for the individual application systems to be
deployed, their interactions, and their relationships to the core business processes — needed to support
the target Business and Data Architectures, and analyze the gap versus baseline.

## Key Activities

1. **Develop Baseline Application Architecture** — the current application portfolio and how applications
   relate to each other and to business functions.
2. **Develop Target Application Architecture** — what applications (existing, modified, new, or
   packaged/COTS) are needed.
3. **Perform Gap Analysis**.
4. Consider application **interoperability, interfaces, and packaging strategy** (build vs. buy vs. extend
   is finalized later in Phase E, but Phase C identifies the *architectural* application boundaries).
5. Produce relevant viewpoints/views, e.g., an Application/Data matrix, Application Communication diagram.

## Typical Application Architecture Artifacts

- **Application Portfolio catalog** — the inventory of applications.
- **Application/Data matrix** — shows which applications read/write which data entities (pairs with the
  Data Entity/Business Function matrix from the Data Architecture).
- **Application Communication diagram** — shows the interfaces/data flows between applications.
- **Application Interaction matrix** — dependencies between applications.

## Inputs / Outputs

- **Inputs**: target Business Architecture, target Data Architecture, existing application inventory.
- **Outputs**: Application Architecture (catalogs/matrices/diagrams above), Application Architecture Gap
  Analysis Results, updated Requirements and Roadmap.

## Cornerstone CAT Walkthrough

**Baseline Application Portfolio**: DBS (sales/work orders/parts/accounting), Cat SIS2 (external, OEM-owned
parts catalog), VisionLink (external, OEM-owned telematics), Field Service Mobile App (internal, weakly
integrated), Customer Portal (internal), Rental Fleet Management SaaS (third-party).

**Application Communication diagram (baseline)** would show mostly **one-way, batch, point-to-point**
connections: VisionLink → (manual export) → nobody; DBS ↔ SIS2 via nightly batch file; Field Service Mobile
App → DBS via manual re-entry. This tangle of one-off integrations is the direct application-level cause of
the business problem identified in Phase B.

**Target Application Architecture** introduces a new architectural component: an **Integration
Layer / API Gateway** ("Cornerstone Integration Hub") that:
- Consumes real-time VisionLink fault-code events via API (replacing the manual export).
- Exposes a unified "Machine 360" API combining VisionLink + DBS + SIS2 data, consumed by both the Field
  Service Mobile App and the Customer Portal.
- Lets the DBS remain the system of record for work orders and parts inventory — Phase C decides the DBS is
  *extended* with new integration capability rather than replaced outright (a decision refined with real
  build-vs-buy analysis in Phase E).

**Application/Data matrix** would show, e.g., that the new "Machine 360" capability **reads** the Machine,
Fault Code Event, and Work Order data entities (defined in the Data Architecture) and that the Field
Service Mobile App now reads from the Integration Hub instead of duplicating data entry into the DBS.

## Key Terms to Memorize

- **Application Architecture** — a blueprint for individual application systems, their interactions, and
  relationships to business processes.
- **Application Portfolio catalog** — inventory of applications, baseline and/or target.
- **Application Communication diagram** — shows interfaces and data flows between applications.
- Phase C's application-level work identifies architectural boundaries; **build vs. buy** decisions are
  finalized in Phase E, not Phase C.

## Practice Questions

**1. Phase C's Application Architecture work is primarily concerned with:**
A. Selecting a specific vendor contract
B. A blueprint of application systems, their interactions, and relationship to business processes
C. Physical data center cooling requirements
D. Employee training schedules
<details><summary>Answer</summary>
**B**. This is the definition of Application Architecture; vendor/contract decisions come later
(Opportunities and Solutions, Phase E).
</details>

**2. What does an Application Communication diagram show?**
A. The org chart of the application development team
B. The interfaces and data flows between applications
C. The financial ROI of an application
D. The ADM phase sequence
<details><summary>Answer</summary>
**B**. It's specifically about inter-application interfaces/data flow, an Application Architecture artifact.
</details>

**3. At Cornerstone CAT, introducing an "Integration Hub" that exposes a unified "Machine 360" API is an
example of what kind of Phase C decision?**
A. A Technology Architecture platform selection (Phase D)
B. An architectural application boundary/component decision within Application Architecture
C. A Phase G compliance review outcome
D. A Requirements Management artifact
<details><summary>Answer</summary>
**B**. Defining what application components exist and how they relate is exactly Phase C's Application
Architecture scope, even though the specific technology platform for it is chosen in Phase D and the
build-vs-buy sourcing decision is finalized in Phase E.
</details>

**4. When does TOGAF finalize the "build vs. buy vs. extend" decision for a given application?**
A. In Phase C, Application Architecture
B. In Phase E, Opportunities and Solutions
C. In the Preliminary Phase
D. In Phase H, Architecture Change Management
<details><summary>Answer</summary>
**B**. Phase C defines architectural boundaries/components; Phase E evaluates and decides sourcing
options (build, buy, reuse) for realizing them.
</details>

**5. Which artifact pairs an application with the data entities it reads/writes?**
A. Business Footprint diagram
B. Application/Data matrix
C. Technology Portfolio catalog
D. Architecture Vision document
<details><summary>Answer</summary>
**B**. The Application/Data matrix explicitly cross-references applications against data entities.
</details>
