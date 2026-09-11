# 2. Introduction to the ADM

## What the ADM Is

The **Architecture Development Method (ADM)** is the core of TOGAF: a step-by-step, iterative approach for
developing and managing the lifecycle of an enterprise architecture. It is the "how" that operationalizes
everything else in the standard (governance, content framework, continuum). Every TOGAF-based engagement
is, in essence, one or more trips around the ADM cycle.

## The ADM Cycle

```mermaid
flowchart TD
    PRE[Preliminary Phase] --> A[Phase A: Architecture Vision]
    A --> B[Phase B: Business Architecture]
    B --> C[Phase C: Information Systems Architectures]
    C --> D[Phase D: Technology Architecture]
    D --> E[Phase E: Opportunities and Solutions]
    E --> F[Phase F: Migration Planning]
    F --> G[Phase G: Implementation Governance]
    G --> H[Phase H: Architecture Change Management]
    H --> A
    RM((Requirements Management)) -.-> A
    RM -.-> B
    RM -.-> C
    RM -.-> D
    RM -.-> E
    RM -.-> F
    RM -.-> G
    RM -.-> H
```

Key structural facts the exam tests directly:
- The ADM is depicted as a **circle/cycle**, not a straight line — architecture work is continuous, not
  "done once."
- **Requirements Management** sits in the **center** of the cycle. It is not a phase you complete and move
  past — it is a continuous, always-active process that every other phase feeds into and draws from.
- The Preliminary Phase happens once (or is revisited when scope/governance changes materially), and sets
  up the organization's capability to do architecture at all (principles, governance, tailoring the
  framework itself) *before* any specific architecture project starts.
- Phase H, Architecture Change Management, is what triggers the *next* iteration back into Phase A (or a
  lower phase) when the business or technology environment changes materially.

## The Nine ADM Phases at a Glance

| Phase | One-line objective |
|---|---|
| Preliminary | Establish architecture capability: principles, governance, tailored framework |
| A: Architecture Vision | Define scope, stakeholders, vision, and get formal approval to proceed |
| B: Business Architecture | Develop target Business Architecture describing how the enterprise needs to operate |
| C: Information Systems Architectures | Develop target Data and Application Architectures |
| D: Technology Architecture | Develop target Technology Architecture |
| E: Opportunities and Solutions | Identify major implementation projects/work packages and evaluate build-vs-buy options |
| F: Migration Planning | Sequence projects, prioritize, and produce a detailed implementation/migration plan |
| G: Implementation Governance | Provide architectural oversight of the implementation |
| H: Architecture Change Management | Monitor changes and determine whether to trigger a new ADM cycle |
| Requirements Management (center) | Continuously identify, store, and feed requirements to/from every phase |

Full detail on each phase, with the Cornerstone CAT walkthrough, is in `04-adm-phases/`.

## Iteration

TOGAF explicitly does not mandate a single linear pass through the ADM. Organizations iterate:
- **Across the entire cycle** — completing a full ADM pass, then starting a new one for the next change.
- **Between phases within a cycle** — e.g., discovering in Phase C that the Phase B business process
  redesign was incomplete, and looping back before proceeding to Phase D.
- **At different levels of detail** — see "Levels" below.

TOGAF defines four iteration styles that can be combined across a single engagement (detailed further in
`06-adapting-the-adm/`):
1. **Architecture Capability iteration** — establishing/evolving the ability to do architecture (roughly:
   Preliminary Phase activity).
2. **Architecture Development iteration** — Phases A through D, developing the actual target architecture.
3. **Transition Planning iteration** — Phases E and F, planning the move from baseline to target.
4. **Architecture Governance iteration** — Phases G and H, governing the implementation and managing change.

## Levels

The ADM can be applied at different levels of the enterprise simultaneously — e.g., a broad enterprise-wide
pass to set direction, and a narrower, more detailed pass for a specific segment or capability. TOGAF calls
these iterations **at different levels** (e.g., Strategic Architecture, Segment Architecture, Capability
Architecture), so multiple ADM cycles can be running concurrently at different scopes, all governed
consistently through the shared Architecture Repository (see `12-architecture-repository/`).

## Cornerstone CAT Walkthrough

Cornerstone CAT's "Connected Predictive Service" initiative is not a one-and-done project — it is run as
a full ADM cycle:
- **Preliminary**: The CIO first has to get the Architecture Board chartered and architecture principles
  agreed (e.g., "customer machine data is a shared enterprise asset, not owned by one department").
- **Phase A** scopes "Connected Predictive Service" as the vision, with the CEO as sponsor.
- **Phases B/C/D** design the target service value stream, the shared Machine/Work Order/Part data model,
  and the technology (cloud, API gateway, IoT).
- **Phases E/F** decide whether to buy a Field Service Management package or extend the DBS, and sequence
  the rollout by region.
- **Phases G/H** govern the rollout and later trigger a new cycle when, say, Caterpillar changes its
  VisionLink API or the company acquires a competing dealership with different systems.

Note also that Requirements Management runs throughout: a requirement captured in Phase B ("technicians
need real-time parts availability") directly shapes the Application Architecture decision in Phase C and
the technology choice in Phase D — it isn't re-elicited from scratch in each phase.

## Key Terms to Memorize

- **ADM** — Architecture Development Method; the core, iterative process of TOGAF.
- **Requirements Management** — the central, continuously-active process feeding all ADM phases.
- **Iteration** — repeating the cycle, or parts of it, rather than a single linear pass.
- **Levels** — applying the ADM at different scopes (enterprise-wide, segment, capability) concurrently.

## Practice Questions

**1. Where does Requirements Management sit in the ADM diagram, and what does this signify?**
A. Before Phase A only — it is a one-time upfront activity
B. In the center of the cycle — it is continuously active across all phases
C. After Phase H only — it wraps up the cycle
D. It is not part of the ADM diagram at all
<details><summary>Answer</summary>
**B**. Requirements Management is depicted at the center of the ADM and operates continuously, feeding
and receiving requirements from every phase.
</details>

**2. Which ADM phase is responsible for establishing architecture principles and governance BEFORE a
specific architecture project begins?**
A. Phase A: Architecture Vision
B. The Preliminary Phase
C. Phase H: Architecture Change Management
D. Phase G: Implementation Governance
<details><summary>Answer</summary>
**B**. The Preliminary Phase sets up the organization's capability to do architecture at all (principles,
tailoring, governance) before Phase A scopes a specific initiative.
</details>

**3. What typically triggers a new pass through the ADM cycle?**
A. Completion of Phase B only
B. Outcomes of Phase H, Architecture Change Management, identifying the need for change
C. The Preliminary Phase, run every year regardless of change
D. Only a change in Caterpillar's corporate ownership
<details><summary>Answer</summary>
**B**. Phase H monitors the environment and governance metrics and determines whether change is
significant enough to trigger a new cycle (often re-entering at Phase A or a lower phase).
</details>

**4. Which of the following is an example of iterating the ADM "at different levels" as TOGAF defines it?**
A. Running Phase C twice for the same project because a diagram was drawn incorrectly
B. Running a broad enterprise-wide strategic architecture pass while also running a detailed
   capability-level architecture pass for the Service business unit
C. Skipping Phase D entirely
D. Repeating the entire ADM cycle exactly the same way every year
<details><summary>Answer</summary>
**B**. "Levels" refers to concurrently applying the ADM at different scopes (e.g., strategic vs. segment
vs. capability), not simply redoing a phase due to a mistake.
</details>

**5. The four ADM iteration styles TOGAF describes are grouped around which sets of phases?**
A. Architecture Capability; Architecture Development (A–D); Transition Planning (E–F); Architecture
   Governance (G–H)
B. Business; Data; Application; Technology
C. Vision; Solutions; Migration; Retirement
D. Strategic; Tactical; Operational; Retired
<details><summary>Answer</summary>
**A**. These are TOGAF's four defined iteration cycles, each covering a logical grouping of ADM phases.
</details>
