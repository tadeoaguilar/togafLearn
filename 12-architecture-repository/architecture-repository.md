# 12. Architecture Repository

## What It Is

The **Architecture Repository** is the logical (often physical too) store for all architecture-related
outputs created and used across the organization's ADM cycles — the practical, organizational
implementation of the Enterprise Continuum concept (Unit 11). Where the Enterprise Continuum is the
*conceptual model* for classifying assets from generic to specific, the Architecture Repository is *where
those assets actually live and are managed*.

## The Six Major Components (memorize the list)

| Component | Contents |
|---|---|
| **Architecture Metamodel** | The organization's tailored content metamodel — the types of building blocks and their relationships used to describe architectures (Unit 13) |
| **Architecture Capability** | Information about how the architecture practice itself operates: governance processes, roles, Architecture Board charter (Unit 14) |
| **Architecture Landscape** | Views of the building blocks in use today at various levels: Strategic, Segment, and Capability architectures |
| **Standards Information Base (SIB)** | The set of standards the organization must comply with (e.g., the REST/JSON/OAuth2 standard from Phase D) |
| **Reference Library** | Reusable guidelines, templates, patterns, and reference models (relates directly to Foundation/Common Systems Architectures from the Enterprise Continuum) |
| **Governance Log** | Records of governance activity — compliance assessments, dispensations, Architecture Board decisions (Unit 7) |

## Cornerstone CAT Walkthrough

- **Architecture Metamodel**: Cornerstone CAT's tailored metamodel (from the Preliminary Phase tailoring
  decision, Unit 4) defining exactly which entities it tracks — Machine, Work Order, Part, Fault Code
  Event, Customer — and their relationships (fully detailed in Unit 13).
- **Architecture Capability**: the charter of the Architecture Board, its membership (CIO, VPs, Parts
  Manager, rotating architect), and its meeting cadence — this is the *operating model* of doing
  architecture at Cornerstone CAT, stored as a repository asset so it survives staff turnover.
- **Architecture Landscape**: contains the Strategic-level view (the overall "Connected Predictive
  Service" vision), a Segment-level view (just the Service and Parts business units, per Phase A's scope),
  and Capability-level detail (the specific "Machine Fault Alert Processing" building block design).
- **Standards Information Base**: holds the mandated REST/JSON/OAuth2 integration standard from Phase D,
  plus the OEM-imposed data handling rules for VisionLink data — any future project checks this before
  choosing a different approach.
- **Reference Library**: holds the generic "API Gateway pattern" and the iPaaS vendor's "field service
  integration" reference architecture (the Foundation and Common Systems Architectures referenced in Unit
  11) as reusable templates for future initiatives.
- **Governance Log**: records the compliance assessment and the two-week dispensation granted over the
  caching issue (Unit 7) — a permanent audit trail, so the next architect (or the next ADM cycle after the
  acquisition) can see exactly what was decided and why, instead of relying on institutional memory.

## Relationship to the Enterprise Continuum

The Architecture Landscape and Reference Library components map directly onto the continuum's spectrum:
Reference Library assets tend to sit toward the generic (Foundation/Common Systems) end; Architecture
Landscape assets tend to sit toward the specific (Organization-Specific) end. The repository is where the
continuum's classification is *operationalized*, not just theorized.

## Key Terms to Memorize

- **Architecture Repository** — the organizational store for all architecture outputs, structured into six components.
- **Standards Information Base (SIB)** — the repository component holding mandatory standards.
- **Architecture Landscape** — Strategic, Segment, and Capability level views of current building blocks in use.
- **Governance Log** — the audit trail of governance decisions, compliance assessments, and dispensations.

## Practice Questions

**1. Which of the following is NOT one of the six major components of the Architecture Repository?**
A. Architecture Metamodel
B. Standards Information Base
C. Governance Log
D. Statement of Architecture Work
<details><summary>Answer</summary>
**D**. The Statement of Architecture Work is a Phase A deliverable, not one of the six repository
components (Metamodel, Capability, Landscape, SIB, Reference Library, Governance Log).
</details>

**2. What does the Standards Information Base (SIB) contain?**
A. Every ADM phase's diagrams
B. The set of standards the organization must comply with
C. The stakeholder map
D. Financial budgets for projects
<details><summary>Answer</summary>
**B**. The SIB specifically holds mandated standards, such as Cornerstone CAT's REST/JSON/OAuth2 requirement.
</details>

**3. At Cornerstone CAT, the record of the two-week dispensation granted over the caching compliance issue
belongs in which repository component?**
A. Reference Library
B. Governance Log
C. Architecture Metamodel
D. Architecture Landscape
<details><summary>Answer</summary>
**B**. Governance decisions, compliance assessments, and dispensations are recorded in the Governance Log.
</details>

**4. How does the Architecture Repository relate to the Enterprise Continuum?**
A. They are unrelated concepts
B. The Repository is the organizational store where continuum-classified assets (from generic to specific) actually live and are managed
C. The Repository replaces the need for a continuum
D. The continuum only applies outside the Repository
<details><summary>Answer</summary>
**B**. The Repository operationalizes the Enterprise Continuum's conceptual classification.
</details>

**5. The Architecture Landscape component's Strategic, Segment, and Capability levels correspond most
closely to which other TOGAF concept?**
A. The four Architecture Domains
B. "Levels" of ADM iteration (Unit 2)
C. Deliverables vs. Artifacts (Unit 10)
D. The ABB/SBB distinction (Unit 9)
<details><summary>Answer</summary>
**B**. These landscape levels mirror the different scopes/levels at which the ADM can be iterated,
discussed in Unit 2.
</details>
