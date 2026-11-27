# TOGAF 10 Part 2 (Certified / Practitioner) — Exam Format & Study Plan

Part 1 checked whether you *know* TOGAF. Part 2 checks whether you can *apply* it. The exam gives you a
realistic organization with a problem and asks what a competent architect should do next. Every option
looks plausible, and you are graded on how close your choice is to the best answer. This track reuses
everything you learned for Part 1 and the same **Cornerstone CAT** scenario
([`../scenario/company-profile.md`](../scenario/company-profile.md)). Only the style of question changes.

> **Check the current details.** Exam codes, prices and delivery rules change from time to time. Check
> The Open Group's certification pages before you book. The format below is the TOGAF 10
> Practitioner format as generally published (the TOGAF 10 Part 2 exam is commonly listed as OGEA-102,
> and the combined Part 1 + Part 2 exam as OGEA-103).

## Exam Format

| | Part 1 (Foundation) | **Part 2 (Practitioner)** |
|---|---|---|
| Questions | 40 simple multiple choice | **8 complex scenario questions** |
| Answer options | 1 correct, 3 wrong | **4 options, all graded: 5 / 3 / 1 / 0 points** |
| Duration | 60 minutes | **90 minutes** (about 11 minutes per scenario) |
| Book | Closed | **Open book**: an electronic copy of the TOGAF Standard is provided |
| Pass mark | See the Part 1 overview | **60%, i.e. 24 out of 40 points** |
| Prerequisite | None | Part 1 passed (or the combined exam) |

### How gradient scoring works

Each question has four options:

- **Best answer (5 points)**: the most complete and correct application of TOGAF to this specific
  situation.
- **Second-best answer (3 points)**: a good answer that leaves something out, is slightly out of
  sequence, or is less tailored to the scenario.
- **Third-best answer (1 point)**: technically TOGAF-flavored, but it misses the point of the scenario
  or the requirements.
- **Distractor (0 points)**: wrong. It contradicts TOGAF, acts in the wrong phase, or ignores the
  constraints in the scenario.

**What this means for passing:** you need 24/40. If you get the second-best answer on all 8 questions,
you score exactly 24 and pass. Each best answer above that gives you room for a 1-point answer
elsewhere. One 0 means you need at least one 5 to make up for it. The usual way to fail is to keep
picking the "1-point" option, which sounds like TOGAF but doesn't answer what the question asked.

## What Part 2 Tests (and where you studied it)

The Practitioner exam covers *applying* the same TOGAF Standard you studied for Part 1. Scenario
questions usually center on one of these areas:

| Area tested in scenarios | What you must be able to *do* | Review in |
|---|---|---|
| Preliminary Phase & establishing the EA capability | Tailor the framework, set principles, set up governance and the Architecture Board | [Preliminary Phase](../04-adm-phases/01-preliminary-phase.md), [Architecture Capability Framework](../14-architecture-capability-framework/architecture-capability-framework.md) |
| Phase A & stakeholder management | Identify stakeholders and concerns, build the Architecture Vision, get approval | [Phase A](../04-adm-phases/02-phase-a-architecture-vision.md), [Views, Viewpoints & Stakeholders](../08-views-viewpoints-stakeholders/views-viewpoints-stakeholders.md) |
| Phases B, C, D (developing the architecture) | Pick viewpoints, define baseline and target, run gap analysis, define building blocks | [Phase B](../04-adm-phases/03-phase-b-business-architecture.md), [Phase C Data](../04-adm-phases/04-phase-c-data-architecture.md), [Phase C Apps](../04-adm-phases/05-phase-c-application-architecture.md), [Phase D](../04-adm-phases/06-phase-d-technology-architecture.md) |
| Phases E & F (planning the change) | Consolidate gaps, define Transition Architectures, prioritize work packages, plan migration | [Phase E](../04-adm-phases/07-phase-e-opportunities-and-solutions.md), [Phase F](../04-adm-phases/08-phase-f-migration-planning.md) |
| Phase G & architecture governance | Run compliance reviews, Architecture Contracts, dispensations | [Phase G](../04-adm-phases/09-phase-g-implementation-governance.md), [Architecture Governance](../07-architecture-governance/architecture-governance.md) |
| Phase H & Requirements Management | Classify a change, decide whether it needs a new ADM cycle, manage changing requirements | [Phase H](../04-adm-phases/10-phase-h-architecture-change-management.md), [Requirements Management](../04-adm-phases/11-requirements-management.md) |
| Techniques | Principles, business scenarios, gap analysis, risk management, capability-based planning | [Guidelines & Techniques](../05-guidelines-and-techniques/guidelines-and-techniques.md) |
| Adapting the ADM | Agile delivery, security, segmented and federated architectures, iteration | [Adapting the ADM](../06-adapting-the-adm/adapting-the-adm.md) |
| Content & reuse | Deliverables vs. artifacts, building blocks, Enterprise Continuum, Architecture Repository | [Building Blocks](../09-building-blocks/building-blocks.md), [ADM Deliverables](../10-adm-deliverables/adm-deliverables.md), [Enterprise Continuum](../11-enterprise-continuum/enterprise-continuum.md), [Architecture Repository](../12-architecture-repository/architecture-repository.md), [Content Metamodel](../13-content-framework-metamodel/content-framework-metamodel.md) |

## Suggested Study Plan (about 2–3 weeks after passing Part 1, ~1 hour/day)

| Days | Focus |
|---|---|
| 1 | This file, then [`01-scenario-technique.md`](01-scenario-technique.md). Work through its example with the answer hidden. |
| 2–4 | Re-read the [ADM phase files](../04-adm-phases/00-overview.md). For each phase, write down its **objectives, inputs, steps and outputs**. Part 2 options are often wrong because they do a step in the wrong phase. |
| 5–6 | [Guidelines & Techniques](../05-guidelines-and-techniques/guidelines-and-techniques.md) and [Adapting the ADM](../06-adapting-the-adm/adapting-the-adm.md), focusing on stakeholder management, risk, gap analysis, migration planning, agile and security. |
| 7–8 | [Architecture Governance](../07-architecture-governance/architecture-governance.md), [Phase G](../04-adm-phases/09-phase-g-implementation-governance.md), [Phase H](../04-adm-phases/10-phase-h-architecture-change-management.md) and [Requirements Management](../04-adm-phases/11-requirements-management.md). Governance appears in many Part 2 scenarios. |
| 9 | Learn your way around the TOGAF Standard itself (the open-book copy): where the ADM phase chapters are, the step lists, and the stakeholder, risk and governance sections. Being able to find a step list in under a minute is worth points. |
| 10 | [`mock-exam-1.md`](mock-exam-1.md) under timed conditions (90 minutes, using only the standard). Score it with the gradient key. |
| 11–12 | Review **every** option in the key, not just the ones you got wrong. Learn *why* the 3-point answer is worse than the 5-point answer. |
| 13 | [`mock-exam-2.md`](mock-exam-2.md), timed. |
| 14 | Review, then re-read the "elimination patterns" in the technique guide. |

## What changes between Part 1 and Part 2 thinking

- **Part 1:** "Which phase produces the Architecture Roadmap?" You recall a fact.
- **Part 2:** "Cornerstone CAT's CFO refuses to fund wave 2 until… What should the architect do?" You
  have to recognize that this is a Phase F prioritization and stakeholder problem, then pick the option that
  follows the TOGAF steps *and* deals with the stakeholder concern.
- In Part 2, the **sequence** matters and so does **who is involved**. TOGAF almost never wants the
  architect to act alone, skip governance, or jump straight to building a solution.
