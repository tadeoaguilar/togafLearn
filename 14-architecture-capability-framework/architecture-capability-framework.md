# 14. Architecture Capability Framework

## What It Is

The **Architecture Capability Framework** is the part of TOGAF that helps an organization stand up and
operate enterprise architecture *as an ongoing organizational function/discipline* — not just as a
one-time project method (the ADM). It addresses questions like: What roles do we need? What skills? How is
architecture governed structurally? How mature is our practice, and how do we grow it? This is the "meat"
behind the Preliminary Phase's "Determine the Architecture Capability desired" activity (Unit 4).

## Key Areas Covered

1. **Architecture Governance** — the structures (Architecture Board, etc.) already covered in Unit 7,
   formally defined here as part of standing up the capability.
2. **Architecture Organization Structure & Roles** — defining roles like Enterprise Architect, Business/
   Data/Application/Technology Architect, Architecture Sponsor, and how they fit the org chart. TOGAF
   describes typical role responsibilities but expects tailoring to the specific organization's size.
3. **Architecture Skills Framework** — the competencies/skills needed by each role (e.g., business
   process modeling for a Business Architect, requirements analysis, stakeholder management skills
   broadly needed by all roles).
4. **Architecture Maturity Models** — assessing how mature the organization's architecture practice is
   (e.g., informal/ad hoc vs. managed vs. optimizing), to plan capability growth deliberately rather than
   assuming full maturity on day one.
5. **Architecture Compliance & the Architecture Contract mechanism** — reiterated here as part of the
   overall capability's governance muscle (ties back to Unit 7).

## Cornerstone CAT Walkthrough

- **Organization structure**: Cornerstone CAT does not have (and doesn't need) a large, formal Enterprise
  Architecture department. Instead, it defines a **lightweight, part-time architecture capability**: the
  CIO acts as Chief Architect part-time, a single dedicated integration architect is hired for the
  duration of the initiative, and business-domain "architecture liaisons" (the VP Product Support, Parts
  Manager) participate in the Architecture Board without being full-time architects themselves. This is a
  deliberate, tailored answer to "what capability do we need," appropriate to a mid-sized dealership rather
  than a large enterprise's dedicated EA department.

- **Skills gap identified**: the maturity assessment reveals that nobody at Cornerstone CAT has experience
  with API/integration architecture (a Technology Architecture skill gap) — this directly justifies hiring
  the dedicated integration architect rather than assuming an existing DBS administrator could absorb the
  role. This is the Skills Framework in action: identifying a *specific* competency gap tied to a
  *specific* role need.

- **Maturity assessment**: Cornerstone CAT self-assesses as roughly "ad hoc" maturity before this
  initiative (no formal principles, no board, inconsistent documentation) and sets a deliberate target of
  reaching "managed" maturity (defined principles, an active board, a maintained Architecture Repository)
  by the end of the initiative — not aiming for full "optimizing" maturity immediately, which would be
  unrealistic and unnecessary for its size.

- **Why this matters beyond the one initiative**: the Architecture Capability Framework is what ensures
  that when the acquisition happens (Phase H's re-architecting trigger, Unit 4), Cornerstone CAT already
  has a *functioning governance structure and skilled architect* in place to run the new ADM cycle —
  rather than needing to invent the entire capability from scratch under time pressure.

## Key Terms to Memorize

- **Architecture Capability** — the organizational ability (structure, roles, skills, governance, maturity)
  to perform enterprise architecture on an ongoing basis, as opposed to a one-off project.
- **Architecture Skills Framework** — maps roles to required competencies.
- **Architecture Maturity Model** — assesses how mature/formal an organization's EA practice is, to guide
  deliberate capability growth.
- The Architecture Capability Framework operationalizes the Preliminary Phase's "Determine the Architecture
  Capability desired" activity.

## Practice Questions

**1. What is the primary purpose of the Architecture Capability Framework?**
A. To describe a specific ADM phase's deliverables
B. To help an organization stand up and operate enterprise architecture as an ongoing organizational function — roles, skills, governance, maturity
C. To define the Content Metamodel's entities
D. To classify architecture assets from generic to specific
<details><summary>Answer</summary>
**B**. This is the defining purpose; the Content Metamodel (Unit 13) and Enterprise Continuum (Unit 11) are
separate concepts.
</details>

**2. Why does Cornerstone CAT choose a lightweight, part-time architecture capability rather than a full
dedicated EA department?**
A. Because TOGAF forbids small architecture teams
B. Because the Architecture Capability Framework expects tailoring the capability structure to the organization's actual size and needs
C. Because the Preliminary Phase is optional
D. Because Requirements Management replaces the need for an architecture team
<details><summary>Answer</summary>
**B**. Tailoring the capability structure to organizational context is exactly what this framework
supports.
</details>

**3. Identifying that nobody at Cornerstone CAT has API/integration architecture experience, and hiring
specifically for that gap, is an example of using:**
A. The Enterprise Continuum
B. The Architecture Skills Framework
C. The Content Metamodel's Core entities
D. The Solutions Continuum
<details><summary>Answer</summary>
**B**. Mapping roles to required competencies, and identifying gaps, is the Skills Framework's function.
</details>

**4. An Architecture Maturity Model is used to:**
A. Rank stakeholders by power and interest
B. Assess how mature/formal an organization's architecture practice is, to plan deliberate capability growth
C. Classify data entities
D. Determine ADM phase sequencing
<details><summary>Answer</summary>
**B**. Maturity models specifically assess practice maturity to guide realistic capability development.
</details>

**5. Why does having an established Architecture Capability Framework benefit Cornerstone CAT when the
acquisition later triggers a new ADM cycle?**
A. It doesn't provide any benefit — capability must be rebuilt each time
B. A functioning governance structure and skilled architect are already in place, so the new cycle doesn't start from zero
C. It eliminates the need for a new Request for Architecture Work
D. It automatically merges the acquired company's systems without further architecture work
<details><summary>Answer</summary>
**B**. An established, ongoing capability is precisely what enables a faster, more effective response to
new architecture-triggering events.
</details>
