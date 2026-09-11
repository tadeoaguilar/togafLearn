# 10. ADM Deliverables

## The Three-Way Distinction (a favorite exam trap)

TOGAF's Content Metamodel (fully detailed in Unit 13) distinguishes three related-but-different concepts.
Getting this triad precise is one of the single highest-value things to memorize for the exam:

| Term | Definition | Example |
|---|---|---|
| **Deliverable** | A formally reviewed, agreed, and signed-off work product — the output of a project that is contractually or formally specified, often required by the governance process | The Statement of Architecture Work; the Architecture Definition Document; the Implementation and Migration Plan |
| **Artifact** | A more granular architectural work product describing an aspect of the architecture (a specific catalog, matrix, or diagram) — Artifacts are the building materials that get consolidated into Deliverables | The Business Footprint diagram; the Data Entity/Business Function matrix; the Application Communication diagram |
| **Building Block** | A reusable package of functionality (ABB/SBB, Unit 9) — a *component of the architecture itself*, not a document about it | "Machine Fault Alert Processing" (ABB); the iPaaS vendor's connector module (SBB) |

**Memory aid**: Deliverables are *formally contracted outputs* (think: "what the sponsor signs off on").
Artifacts are the *detailed content pieces* inside deliverables (think: "what actually fills up the
document — diagrams, matrices, catalogs"). Building Blocks are *pieces of the architecture/solution
itself* — not documents at all, but the actual reusable capability/component.

## How They Relate

A **Deliverable** (e.g., the Architecture Definition Document) is typically composed of, and references,
multiple **Artifacts** (catalogs, matrices, diagrams). Artifacts, in turn, often describe or catalog
**Building Blocks** (e.g., a catalog artifact lists the ABBs/SBBs relevant to a domain). So the flow is
roughly: Building Blocks are described BY Artifacts, which are consolidated INTO Deliverables.

## Key Deliverables by Phase (recap across Unit 4, consolidated here)

| Phase | Key Deliverable(s) |
|---|---|
| Preliminary | Organizational Model for EA, Architecture Principles, tailored framework |
| A | Statement of Architecture Work, Architecture Vision |
| B, C, D | Architecture Definition Document (progressively built up), Architecture Requirements Specification |
| E | Consolidated Gaps/Solutions/Dependencies matrix, initial Implementation and Migration Plan |
| F | Finalized Implementation and Migration Plan, Architecture Roadmap |
| G | Architecture Contract(s), Compliance Assessments |
| H | Change requests, updated Architecture Repository entries |

Two deliverables span (and get progressively enriched across) multiple phases and deserve special
attention:
- **Architecture Definition Document** — the master document consolidating the Business, Data, Application,
  and Technology Architecture content, built incrementally across Phases B, C, and D.
- **Architecture Requirements Specification** — the formally agreed set of architecture requirements
  (distinct from, but populated via, the ongoing Requirements Management process, Unit 4).

## Cornerstone CAT Walkthrough

- **Deliverable**: The **Architecture Definition Document** for "Connected Predictive Service," signed off
  by the Architecture Board at the end of Phase D — this is the formal, reviewed package.
- **Artifacts inside it**: the Business Footprint diagram (Phase B), the Data Entity/Business Function
  matrix (Phase C), the Application Communication diagram (Phase C), and the Platform Decomposition
  diagram (Phase D) — each a specific, granular work product contributing to the overall Deliverable.
- **Building Blocks referenced by those artifacts**: the Application Portfolio catalog artifact lists
  Architecture Building Blocks like "Machine Fault Alert Processing," and later (Phase E onward) the
  Solution Building Block chosen to realize it (the iPaaS vendor's module).
- A common exam trap in this exact scenario: asking whether the "Data Entity/Business Function matrix" is
  a Deliverable or an Artifact. It is an **Artifact** — it's a specific, granular work product, not itself
  a formally contracted, signed-off package (that role belongs to the Architecture Definition Document it
  feeds into).

## Key Terms to Memorize

- **Deliverable** — formally reviewed, agreed, contractually/governance-specified work product.
- **Artifact** — a granular work product (catalog, matrix, diagram) describing one aspect of the architecture.
- **Building Block** — a reusable component of the architecture/solution itself (ABB/SBB), not a document.
- **Architecture Definition Document** — the master deliverable consolidating Business/Data/Application/Technology content across Phases B–D.

## Practice Questions

**1. Which best describes the relationship between Deliverables, Artifacts, and Building Blocks?**
A. They are all synonyms
B. Artifacts are consolidated into Deliverables; Artifacts often describe or catalog Building Blocks, which are components of the architecture itself
C. Building Blocks are consolidated into Artifacts, which are consolidated into nothing further
D. Deliverables are a type of Building Block
<details><summary>Answer</summary>
**B**. This is the correct hierarchy/relationship among the three concepts.
</details>

**2. A Data Entity/Business Function matrix is best classified as:**
A. A Deliverable
B. An Artifact
C. A Building Block
D. An Architecture Contract
<details><summary>Answer</summary>
**B**. It's a specific, granular work product (a matrix) — an Artifact, not itself a formally
signed-off Deliverable.
</details>

**3. The Statement of Architecture Work is best classified as:**
A. An Artifact
B. A Deliverable
C. A Building Block
D. An Architecture Principle
<details><summary>Answer</summary>
**B**. It's a formally reviewed, approved, contractually significant output — a Deliverable.
</details>

**4. Which document is progressively built up across Phases B, C, and D, consolidating Business, Data,
Application, and Technology Architecture content?**
A. The Architecture Vision
B. The Architecture Definition Document
C. The Statement of Architecture Work
D. The Request for Architecture Work
<details><summary>Answer</summary>
**B**. The Architecture Definition Document is the incrementally-built master deliverable across B–D.
</details>

**5. "Machine Fault Alert Processing," as an Architecture Building Block, is:**
A. A document reviewed and signed off by the Architecture Board
B. A component of the architecture itself — a logical capability, not a document
C. Identical in meaning to an Artifact
D. Identical in meaning to a Deliverable
<details><summary>Answer</summary>
**B**. Building Blocks are pieces of the architecture/solution itself, distinct from the documents
(Artifacts/Deliverables) that describe them.
</details>
