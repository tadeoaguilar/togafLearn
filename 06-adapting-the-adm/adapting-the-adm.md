# 6. Adapting the ADM

## Why Adaptation Is Necessary

TOGAF's ADM is generic by design. The standard explicitly expects organizations to adapt it for different
purposes: different sizes of organization, different styles of iteration, different specialty concerns
(security, SOA), and different delivery approaches (e.g., agile). The Foundation exam tests recognition of
*that adaptation is expected and structured*, not memorizing every adaptation variant in depth.

## Adapting for Different Architecture Styles / Purposes

TOGAF calls out that the ADM should be adapted for things like:
- **Security** — security concerns and considerations should be integrated into every phase (not bolted on
  at the end); TOGAF discusses this as a pervasive concern needing its own set of principles/viewpoints
  threaded through the whole cycle.
- **SOA (Service-Oriented Architecture)** — when the target style is service-oriented, the ADM's generic
  guidance is supplemented with SOA-specific considerations (identifying services, service contracts,
  service levels).

## Iterating for Different Purposes (recap and extension of Unit 2)

Recall the four iteration cycles: Architecture Capability, Architecture Development (A–D), Transition
Planning (E–F), Architecture Governance (G–H). Adapting the ADM often means choosing **which** of these
iteration cycles to run, in what order, and at what depth, for a given engagement — not always the full A
through H.

## Adapting the ADM for Agile / Iterative Delivery

Where an organization delivers via agile sprints, TOGAF's guidance is to run *lightweight, frequent, small*
iterations of the relevant ADM phases (rather than one heavyweight annual pass), keeping the Architecture
Vision and Principles stable while re-visiting Business/Data/Application/Technology architecture
incrementally alongside each sprint or release train. The key adaptation is *frequency and granularity*,
not abandoning the ADM's structure.

## Segmented / Federated Architecture

For large organizations, a single enterprise-wide ADM pass is often impractical. TOGAF supports **segmented
architecture**: running the ADM at the level of a business segment or capability, governed consistently by
an overarching enterprise architecture (this connects to "Levels," Unit 2, and to the Architecture
Capability Framework, Unit 14, which discusses federated governance structures).

## Cornerstone CAT Walkthrough

Cornerstone CAT is mid-sized, so its adaptation choices are modest but real:
- It **skips a full, heavyweight Architecture Capability iteration** for this initiative — the Preliminary
  Phase work was lightweight (a small Architecture Board, a handful of principles) rather than the
  elaborate governance structure a Fortune 500 company might stand up.
- It **runs Architecture Development (Phases A–D) once, broadly**, then **iterates Transition Planning and
  Governance (E–H) three times** — once per rollout wave (pilot, regional, full) — rather than repeating
  the full A–H cycle for each wave. This is a deliberate choice of *which* iteration cycles to repeat and
  which to treat as stable.
- Because the Field Service Mobile App team delivers via two-week sprints, the architecture team adapts by
  reviewing Application/Technology Architecture compliance **every sprint** (a lightweight, frequent Phase
  G governance touchpoint) instead of one large compliance review at the end — an agile adaptation of Phase
  G's governance cadence.
- If Cornerstone CAT later grows through further acquisitions, it may adopt a **segmented architecture**
  approach: an overarching enterprise Architecture Vision and shared principles, with each acquired
  dealership running its own ADM cycle for its local Business/Application/Technology architecture, governed
  consistently from the center.

## Key Terms to Memorize

- **Adapting the ADM** — tailoring the method (not just the content) for organization size, delivery style
  (agile), and specialty concern (security, SOA).
- **Segmented/Federated Architecture** — running the ADM at a business-segment level under an overarching
  enterprise governance structure.
- Security is treated as a **pervasive, cross-phase concern**, not a single phase or artifact.

## Practice Questions

**1. TOGAF's guidance on adapting the ADM for security suggests that security should be:**
A. Addressed only in Phase D
B. Integrated as a pervasive concern across all phases, not bolted on at the end
C. Ignored until Phase G
D. The sole responsibility of the CIO with no architectural input
<details><summary>Answer</summary>
**B**. Security is explicitly called out as a cross-cutting concern threaded through the whole cycle.
</details>

**2. When an organization delivers via agile sprints, TOGAF's recommended adaptation is to:**
A. Abandon the ADM entirely in favor of pure agile practices
B. Run lightweight, frequent, smaller iterations of relevant ADM phases aligned to the delivery cadence
C. Run one enormous ADM cycle once every five years regardless of sprint cadence
D. Skip Requirements Management since it conflicts with agile
<details><summary>Answer</summary>
**B**. The adaptation is about frequency/granularity, keeping the ADM's structure but running it in smaller,
more frequent cycles.
</details>

**3. At Cornerstone CAT, running Architecture Development (A–D) once but iterating Transition Planning
and Governance (E–H) three times is an example of:**
A. A violation of TOGAF's rules
B. Deliberately adapting which ADM iteration cycles are repeated based on the engagement's actual needs
C. Ignoring the Preliminary Phase
D. Segmented architecture
<details><summary>Answer</summary>
**B**. Choosing which of the four iteration cycles to repeat, and how often, is exactly what "adapting the
ADM" means in practice.
</details>

**4. Segmented (federated) architecture is most appropriate when:**
A. An organization is small enough that one ADM pass covers everything
B. A large or multi-unit organization needs to run the ADM at a business-segment level under overarching enterprise governance
C. Requirements Management should be disabled
D. Only Phase A is ever needed
<details><summary>Answer</summary>
**B**. Segmented architecture addresses scale by distributing ADM execution across segments/units while
maintaining coherent central governance.
</details>

**5. Which best describes why TOGAF's ADM is deliberately generic?**
A. Because The Open Group could not agree on a specific method
B. So it can be adapted/tailored to organizations of different sizes, delivery styles, and specialty needs
C. Because it is meant to be replaced entirely by other frameworks
D. Because only Phase A is mandatory
<details><summary>Answer</summary>
**B**. Genericity by design is the whole point of "adapting the ADM" — one method, many valid tailorings.
</details>
