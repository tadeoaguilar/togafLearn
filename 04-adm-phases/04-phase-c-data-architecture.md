# Phase C: Data Architecture

## Objective

Develop the target Data Architecture — the structure of the organization's logical and physical data
assets and data management resources — needed to support the target Business Architecture, and analyze
the gap versus the baseline.

Phase C is officially one phase ("Information Systems Architectures") covering **both** Data and
Application Architecture, but the syllabus and most training materials treat them separately because the
concerns and artifacts differ substantially. This file covers Data; the next file covers Application.

## Key Activities

1. **Develop Baseline Data Architecture** — what data exists today, where, in what quality/format.
2. **Develop Target Data Architecture** — the data entities needed, their relationships, quality/
   management requirements, driven by the target Business Architecture's needs.
3. **Perform Gap Analysis** between baseline and target.
4. Consider **data management** concerns: data governance, data quality, master data management, data
   security/privacy classification.
5. Select viewpoints and produce views (e.g., a Data Entity/Business Function matrix for showing which
   business functions create/read/update/delete which data entities — a "CRUD matrix").

## Typical Data Architecture Artifacts

- **Data Entity/Data Component catalog** — the list of logical data entities and the physical data
  components that implement them.
- **Data Entity/Business Function matrix** — CRUD relationships between data entities and business functions.
- **Class diagrams / Conceptual data models** — the entities and their relationships.
- **Data Dissemination diagram** — shows how data is distributed across the application/technology landscape.

## Inputs / Outputs

- **Inputs**: target Business Architecture, existing data models, data management policies.
- **Outputs**: Data Architecture (catalogs/matrices/diagrams above), Data Architecture Gap Analysis
  Results, updated Requirements and Architecture Roadmap.

## Cornerstone CAT Walkthrough

**Baseline**: Machine data lives in VisionLink (owned by Caterpillar, accessed via API); work order data
lives in the DBS; parts data is split between the DBS's local parts master and Cat's SIS2 catalog; none of
these share a common identifier for "which machine is this about," so cross-referencing is manual.

**Target Data Entities** (conceptual, feeding the Content Metamodel in Unit 13):
- **Machine** — serial number (the shared key across all systems), model, warranty status, current owner/customer.
- **Fault Code Event** — timestamp, machine, code, severity — sourced from VisionLink.
- **Work Order** — machine, technician, status, linked fault code events, linked parts used.
- **Part** — SKU, on-hand quantity by warehouse, SIS2 cross-reference number.
- **Customer** — the fleet account, linked to one or more Machines.

**Data Entity/Business Function matrix** would show, e.g., that the "Predictive Maintenance Triage"
business function (from Phase B) **Creates** Work Orders, **Reads** Fault Code Events and Machine records,
and **Reads** Part availability — clarifying exactly which systems must expose which data to which function.

**Gap Analysis** surfaces the central data problem directly: there is no master **Machine** entity today
that both VisionLink data and DBS work orders reference by the same key — this becomes a top-priority
target for Phase C's Application Architecture and Phase D's integration technology decisions.

**Data governance implication**: because VisionLink data originates from Caterpillar's platform under an
OEM data-sharing agreement, the Data Architecture must classify it appropriately (who's allowed to see raw
telemetry vs. derived alerts) — an example of a data management concern layered on top of the pure
structural model.

## Key Terms to Memorize

- **Data Architecture** — the structure of logical/physical data assets and data management resources.
- **Data Entity** — a logical unit of data with meaning to the business (e.g., "Machine," "Work Order").
- **Data Entity/Business Function matrix** — a CRUD-style mapping showing which functions act on which entities.
- **Data Dissemination diagram** — shows how data entities are distributed across applications/technology.

## Practice Questions

**1. Phase C's Data Architecture activities focus primarily on:**
A. Physical server rack layout
B. The structure of logical and physical data assets and data management resources needed by the business
C. Selecting a CRM vendor
D. Network firewall rules
<details><summary>Answer</summary>
**B**. Data Architecture is about the organization's data structure and management, not infrastructure or
vendor selection (those are Technology Architecture / Opportunities & Solutions concerns).
</details>

**2. What does a Data Entity/Business Function matrix show?**
A. Server-to-application mappings
B. Which business functions Create, Read, Update, or Delete which data entities
C. The org chart of the data governance team
D. Network latency between data centers
<details><summary>Answer</summary>
**B**. It's the CRUD-style matrix relating business functions to data entities.
</details>

**3. At Cornerstone CAT, the lack of a shared "Machine" entity/key across VisionLink and the DBS is
identified during which activity?**
A. Phase G Implementation Governance
B. Data Architecture Gap Analysis in Phase C
C. The Preliminary Phase's tailoring activity
D. Phase F Migration Planning sequencing
<details><summary>Answer</summary>
**B**. Comparing the baseline (siloed, no shared key) to the target (unified Machine entity) is exactly
what Gap Analysis in the Data Architecture sub-phase reveals.
</details>

**4. Why must the Data Architecture classify VisionLink-sourced data for governance purposes?**
A. Because TOGAF requires all data to be public
B. Because it originates under an OEM (Caterpillar) data-sharing agreement with its own access constraints
C. Because Requirements Management forbids external data sources
D. Because Phase D always deletes external data
<details><summary>Answer</summary>
**B**. Data management concerns (governance, classification, ownership) are part of Data Architecture,
especially for data sourced from an external partner under contractual terms.
</details>

**5. A Data Dissemination diagram is used to show:**
A. How data entities are distributed across the application and technology landscape
B. The financial cost of data storage
C. The org chart of the Parts department
D. The sequence of ADM phases
<details><summary>Answer</summary>
**A**. It's a Data Architecture artifact specifically about distribution of data across systems/locations.
</details>
