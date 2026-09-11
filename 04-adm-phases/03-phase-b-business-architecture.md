# Phase B: Business Architecture

## Objective

Develop the target Business Architecture describing how the enterprise needs to operate to achieve the
Architecture Vision's goals, and analyze the gap between the current (baseline) and target Business
Architecture.

## Key Activities

1. **Develop the Baseline Business Architecture** — as-is business processes, organization structure,
   business functions, business services, and value streams — to the extent needed.
2. **Develop the Target Business Architecture** — the redesigned business capability, organization,
   process, and value stream to realize the Vision.
3. **Perform Gap Analysis** — identify what's missing, what must change, what can be reused (a technique
   detailed in `05-guidelines-and-techniques/`).
4. **Define Roadmap Components** at the business level, feeding the overall Architecture Roadmap.
5. **Select relevant Business Architecture viewpoints and produce views** for stakeholders (e.g., an
   organization chart view for HR, a value stream view for operations leadership).

## Typical Business Architecture Artifacts (from the Content Metamodel — see `13-content-framework-metamodel/`)

- **Business Footprint diagram** — links business goals to organization units, business functions, and
  services.
- **Business Service/Function catalog** — the enterprise's business services and functions.
- **Organization/Actor catalog** — the org units, roles, actors.
- **Value Stream map** — the end-to-end sequence of activities that deliver value to a stakeholder.
- **Process flow diagrams** — sequenced business process steps.

## Inputs / Outputs

- **Inputs**: Architecture Vision, business principles/goals/drivers, existing business models.
- **Outputs**: Business Architecture (catalogs/matrices/diagrams above), Business Architecture Gap
  Analysis Results, updated Architecture Roadmap and Requirements.

## Cornerstone CAT Walkthrough

**Baseline value stream (Service)**: Customer calls → dispatcher manually checks machine service history in
DBS → technician dispatched without knowing if a fault code was already logged in VisionLink → technician
diagnoses on-site, calls the parts counter to check availability (no real-time visibility), waits for parts
→ repair completed → paperwork re-keyed into DBS after the fact.

**Target value stream (Connected Predictive Service)**: VisionLink fault code triggers an alert →
automatically cross-checked against machine warranty/service history in one view → system pre-checks parts
availability and auto-reserves the part → dispatcher schedules a *planned* (not emergency) visit →
technician arrives with the part already in hand and full machine history on a tablet → work order closes
itself with data captured once, not re-keyed.

**Gap Analysis** identifies: no current business function for "automated fault-to-work-order triage"; no
defined business service for "parts auto-reservation"; the Technician role's responsibilities must expand
to include reviewing predictive alerts, which has training/change-management implications carried into
Phase H.

**Business Footprint diagram** (conceptual): Business Goal *"Reduce unplanned downtime for top fleet
accounts"* → Business Function *"Predictive Maintenance Triage"* → Business Service *"Automated Fault
Alert & Work Order Creation"* → Organization Unit *"Product Support — Dispatch."*

## Key Terms to Memorize

- **Business Architecture** — describes org structure, business functions/services, processes, and value streams needed to realize strategy.
- **Value Stream** — an end-to-end set of activities that delivers a specific result to a stakeholder.
- **Gap Analysis** — comparing baseline vs. target to identify what must change, be added, or be retired.
- **Business Footprint diagram** — links goals to organization units, functions, and services.

## Practice Questions

**1. What is the primary purpose of Phase B?**
A. To select a technology vendor
B. To develop the target Business Architecture and analyze the gap from the baseline
C. To govern implementation of already-built solutions
D. To define network security zones
<details><summary>Answer</summary>
**B**. Phase B is squarely about business capability/process/organization design, not technology or
governance of implementation.
</details>

**2. A "Value Stream" in TOGAF's Business Architecture is best described as:**
A. A single database table
B. An end-to-end sequence of activities that delivers a specific result to a stakeholder
C. A network diagram
D. A list of software licenses
<details><summary>Answer</summary>
**B**. Value streams are business-outcome-oriented, end-to-end activity sequences — exactly what the
Cornerstone CAT service redesign example illustrates.
</details>

**3. In the Cornerstone CAT example, discovering that no business function currently exists for "automated
fault-to-work-order triage" is the output of which activity?**
A. Requirements Management alone
B. Gap Analysis between baseline and target Business Architecture
C. Phase G compliance review
D. The Enterprise Continuum classification
<details><summary>Answer</summary>
**B**. Identifying missing/changed/reusable elements between as-is and to-be is exactly what Gap Analysis
does in Phase B.
</details>

**4. Which of the following is a typical Business Architecture artifact?**
A. Technology Portfolio catalog
B. Business Footprint diagram
C. Application Communication diagram
D. Data Dissemination diagram
<details><summary>Answer</summary>
**B**. The Business Footprint diagram is a core Business Architecture artifact; the others belong to
Technology, Application, and Data Architecture respectively.
</details>

**5. Why does the Technician role's expanded responsibility (reviewing predictive alerts) matter beyond
Phase B?**
A. It has no further relevance once Phase B ends
B. It carries change-management and training implications that must be addressed later, notably in Phase H
C. It automatically cancels the Architecture Vision
D. It is only a Technology Architecture concern
<details><summary>Answer</summary>
**B**. Business Architecture changes to roles/responsibilities ripple forward into implementation and
organizational change management, which Phase H (and governance generally) must track.
</details>
