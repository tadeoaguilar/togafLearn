# 1. Basic Concepts

## Core Definitions (memorize precisely)

- **Enterprise**: Any collection of organizations with common goals. Can be a whole company, a division,
  a government agency, or even a value chain spanning multiple companies. TOGAF deliberately uses this
  broad definition so the framework applies beyond a single legal entity.
- **Architecture**: TOGAF gives it two related meanings (this dual-meaning point is exam-testable):
  1. A formal description of a system, or a detailed plan at the component level to guide implementation.
  2. The structure of components, their inter-relationships, and the principles/guidelines governing
     their design and evolution over time.
- **Enterprise Architecture (EA)**: The practice of analyzing, designing, planning, and implementing
  enterprise change using a holistic approach at all times, addressing Business, Data, Application, and
  Technology domains together — never one in isolation.
- **Architecture Framework**: A structured set of methods, tools, and templates for developing a broad
  range of architectures within an organization. TOGAF itself is one such framework — a "framework for
  developing frameworks," since every organization customizes it.

## What TOGAF Actually Is

TOGAF is **not** a rigid methodology to be followed to the letter — it is a **framework**: a set of proven
methods (chiefly the **ADM**), a common vocabulary, recommended standards, and reusable models that an
organization *tailors* to its own needs (see `06-adapting-the-adm/`). The exam expects you to know TOGAF
is deliberately generic and must be adapted, not applied verbatim.

### The Four Architecture Domains

TOGAF organizes Enterprise Architecture into four interrelated domains — remember these cold, they map
directly onto ADM Phases B, C (split in two), and D:

| Domain | Describes | ADM Phase |
|---|---|---|
| **Business Architecture** | Business strategy, governance, organization, and key business processes | Phase B |
| **Data Architecture** | The structure of an organization's logical and physical data assets and data management resources | Phase C (Data) |
| **Application Architecture** | A blueprint for individual application systems, their interactions, and their relationships to core business processes | Phase C (Application) |
| **Technology Architecture** | The logical software/hardware capabilities needed to support business, data, and application services — includes IT infrastructure, middleware, networks, standards | Phase D |

### Why an Organization Adopts TOGAF (the business case)

- Ensures a common vocabulary between business and IT stakeholders — a huge deal at Cornerstone CAT,
  where the VP of Product Support and the CIO historically talked past each other because "architecture"
  meant a network diagram to one and a business process to the other.
- Avoids proprietary/one-off methods that leave the organization locked into a single vendor or consultant.
- Saves time and resources through reuse of existing models and best practices instead of reinventing
  architecture method from scratch for every project.
- Provides an open, industry-consensus method, backed by The Open Group, rather than a vendor's private IP.

## Cornerstone CAT Walkthrough

Before this initiative, Cornerstone CAT had no formal EA practice: the DBS was extended ad hoc for 15
years, VisionLink was bolted on by a different team, and the Field Service Mobile App was built by a
separate vendor with no reference to the others. The CIO's argument for adopting TOGAF was precisely the
"holistic, four-domain" argument above: any redesign of the service business process (Business Architecture)
has to be co-designed with what data is captured (Data Architecture), what applications capture/use it
(Application Architecture), and what infrastructure supports it (Technology Architecture) — otherwise you
get exactly the disconnected-systems problem described in the scenario file.

## Key Terms to Memorize

- **Enterprise** — broad: any purposeful collection of organizations, not necessarily one company.
- **Architecture (two meanings)** — a formal description/plan, *and* the structure + governing principles of components.
- **Enterprise Architecture** — holistic discipline spanning Business, Data, Application, Technology.
- **Architecture Framework** — structured methods/tools/templates; TOGAF is a "framework for developing frameworks," meant to be tailored.
- **Four Architecture Domains** — Business, Data, Application, Technology (BDAT).

## Practice Questions

**1. Which of the following best defines "Enterprise" as used in TOGAF?**
A. A single for-profit legal corporation
B. Any collection of organizations that has common goals
C. Only the IT department of an organization
D. A specific software product line
<details><summary>Answer</summary>
**B**. TOGAF deliberately defines Enterprise broadly — it can be a whole company, part of a company, or
a group of organizations working together, e.g., a supply chain. (A) is too narrow, (C) confuses IT with
the whole enterprise, (D) is unrelated.
</details>

**2. TOGAF is best described as:**
A. A rigid, prescriptive methodology that must be followed exactly as documented
B. A framework and method that must be tailored to the needs of the organization using it
C. A software product for modeling architectures
D. A certification body
<details><summary>Answer</summary>
**B**. TOGAF explicitly expects tailoring/adaptation (see `06-adapting-the-adm/`). It's a framework, not
a rigid checklist, a product, or a certifying organization (that's The Open Group).
</details>

**3. Which four domains make up the commonly accepted classification of Enterprise Architecture in TOGAF?**
A. Strategy, People, Process, Technology
B. Business, Data, Application, Technology
C. Governance, Risk, Compliance, Security
D. Vision, Requirements, Design, Build
<details><summary>Answer</summary>
**B**. These are the four architecture domains (BDAT), each mapped to an ADM phase (B, C-data, C-application, D).
</details>

**4. At Cornerstone CAT, redesigning only the Field Service Mobile App's data model without considering
the business process change or the DBS integration would violate which core EA principle?**
A. Boundaryless Information Flow
B. The holistic, multi-domain nature of Enterprise Architecture
C. Requirements Management
D. Architecture Governance
<details><summary>Answer</summary>
**B**. EA insists on addressing Business, Data, Application, and Technology together; changing one domain
in isolation is exactly the anti-pattern EA exists to prevent. (A), (C), (D) are related but not the
best fit for "changing one domain without considering the others.")
</details>

**5. TOGAF's two given meanings of "Architecture" include all of the following EXCEPT:**
A. A formal description of a system, or a detailed plan of a system at component level
B. The structure of components, their inter-relationships, and the principles governing their design
C. A specific vendor's proprietary product roadmap
D. Both A and B are valid meanings, so this option is the one that does NOT apply
<details><summary>Answer</summary>
**C**. TOGAF gives exactly two meanings for "architecture" (A and B); a vendor product roadmap is not
one of them.
</details>
