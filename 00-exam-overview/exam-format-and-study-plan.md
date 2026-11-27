# TOGAF 10 Part 1 — Exam Format & Study Plan

## Exam Format

- **Exam code**: OGA-031 (TOGAF 10 Foundation, Part 1) — or bundled as OGA-032 combined Part 1 + Part 2.
- **Questions**: 40, multiple choice, single correct answer ("simple multiple choice" — not the
  scenario/gap-fill style used in Part 2).
- **Duration**: 60 minutes.
- **Pass mark**: 55% (22 out of 40 correct).
- **Open/closed book**: Closed book. No reference materials allowed.
- **Delivery**: Proctored, online or test center, via Pearson VUE.
- **Question style**: Direct recall and comprehension — "What is the primary objective of Phase B?",
  "Which of the following is NOT an ADM phase?", "What best describes a Solution Building Block?" Precise
  terminology matters far more than it would in a typical certification exam — TOGAF distinguishes between
  many similar-sounding terms (e.g., *deliverable* vs. *artifact* vs. *building block*; *viewpoint* vs.
  *view*) and the exam tests exactly those distinctions.

## Syllabus-to-Repo Map

The Open Group's official Part 1 syllabus has 14 learning units. This repo's numbered folders map 1:1:

| # | Official Unit | Repo Folder |
|---|---|---|
| 1 | Basic Concepts | `01-basic-concepts/` |
| 2 | Introduction to the ADM | `02-introduction-to-adm/` |
| 3 | Key Concepts | `03-key-concepts/` |
| 4 | TOGAF ADM Phases | `04-adm-phases/` |
| 5 | Guidelines & Techniques | `05-guidelines-and-techniques/` |
| 6 | Adapting the ADM | `06-adapting-the-adm/` |
| 7 | Architecture Governance | `07-architecture-governance/` |
| 8 | Architecture Views, Viewpoints, and Stakeholders | `08-views-viewpoints-stakeholders/` |
| 9 | Building Blocks | `09-building-blocks/` |
| 10 | ADM Deliverables | `10-adm-deliverables/` |
| 11 | Enterprise Continuum | `11-enterprise-continuum/` |
| 12 | Architecture Repository | `12-architecture-repository/` |
| 13 | Architecture Content Framework | `13-content-framework-metamodel/` |
| 14 | Architecture Capability Framework | `14-architecture-capability-framework/` |

## Suggested Study Plan (10 days, ~1–1.5 hrs/day)

| Day | Focus |
|---|---|
| 1 | `scenario/company-profile.md`, `00-exam-overview/`, `01-basic-concepts/`, `02-introduction-to-adm/` |
| 2 | `03-key-concepts/`, `04-adm-phases/00-overview.md` through `03-phase-b...` |
| 3 | `04-adm-phases/04-phase-c...` through `06-phase-d...` (Data, Application, Technology — the densest phases) |
| 4 | `04-adm-phases/07...` through `11-requirements-management.md` (E, F, G, H, Req Mgmt) |
| 5 | `05-guidelines-and-techniques/`, `06-adapting-the-adm/` |
| 6 | `07-architecture-governance/`, `08-views-viewpoints-stakeholders/` |
| 7 | `09-building-blocks/`, `10-adm-deliverables/` |
| 8 | `11-enterprise-continuum/`, `12-architecture-repository/`, `13-content-framework-metamodel/` |
| 9 | `14-architecture-capability-framework/`, `glossary.md` full read-through |
| 10 | `practice-exams/mock-exam-1.md` timed, review misses, `practice-exams/mock-exam-2.md` timed |

## High-Yield Exam Traps (why the ADM-phase and metamodel files go deep)

- Confusing which activity belongs to which ADM phase (e.g., gap analysis happens in *every* architecture
  phase B/C/D, not just once).
- Mixing up **Architecture Building Block (ABB)** vs. **Solution Building Block (SBB)** — ABBs are
  logical/technology-agnostic, SBBs are physical/product-specific implementations.
- Confusing **Artifact** (a specific work product, e.g., a matrix, diagram, or catalog) vs. **Deliverable**
  (a formally reviewed/approved work product, a contractual output) vs. **Building Block** (a reusable
  component of capability).
- Mixing up **Viewpoint** (the specification/template for a view) vs. **View** (the actual representation
  built for a specific stakeholder using that viewpoint).
- Enterprise Continuum ordering: Foundation Architectures → Common Systems Architectures → Industry
  Architectures → Organization-Specific Architectures (general/reusable → specific).
- The Requirements Management phase sits in the **center** of the ADM cycle and is active throughout —
  not a phase you pass through once.

## After Part 1: the Part 2 track

Once you pass Part 1, continue with [`../part-2-certified/00-exam-overview.md`](../part-2-certified/00-exam-overview.md).
Part 2 uses 8 scenario questions with gradient scoring, is open book, and builds directly on the topic
files in this repo.
