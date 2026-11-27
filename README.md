# TOGAF 10 — Part 1 (Foundation) & Part 2 (Practitioner) Study Repository

A self-contained Markdown study repo for the TOGAF Enterprise Architecture exam, **Part 1 (Foundation
level)** and **Part 2 (Practitioner / Certified level)**, based on the **TOGAF Standard, 10th Edition**. Every concept is taught twice: once in the
standard's own terms, and once applied to a single running example — **Cornerstone CAT**, a fictional
Caterpillar heavy-equipment dealership — so abstract terminology becomes concrete and memorable.

## How to use this repo

1. Read [`scenario/company-profile.md`](scenario/company-profile.md) first. Every other file assumes you
   know this company.
2. Read [`00-exam-overview/exam-format-and-study-plan.md`](00-exam-overview/exam-format-and-study-plan.md)
   for exam logistics and a suggested study order/pace.
3. Work through folders `01` → `14` in order — they follow the official syllabus sequence, and later
   topics (e.g., Content Metamodel) build on earlier ones (e.g., Building Blocks).
4. Each topic file ends with practice questions **with answers and explanations in the same file** —
   don't skip them, TOGAF exam questions are heavily about precise definitions and phase sequencing.
5. Finish with [`glossary.md`](glossary.md) as a final memorization pass, then take both mock exams in
   [`practice-exams/`](practice-exams/) under timed, closed-book conditions.
6. **After you pass Part 1**, move on to the Part 2 track in [`part-2-certified/`](part-2-certified/):
   read the [exam overview](part-2-certified/00-exam-overview.md) and the
   [scenario technique guide](part-2-certified/01-scenario-technique.md), then take the two scenario-based
   mock exams (90 minutes each, open book, gradient scoring).

## Structure

| Folder | Topic |
|---|---|
| `scenario/` | The Cornerstone CAT case study used throughout |
| `00-exam-overview/` | Exam format, syllabus map, study plan |
| `01-basic-concepts/` | Enterprise, EA, architecture frameworks, why TOGAF exists |
| `02-introduction-to-adm/` | The Architecture Development Method (ADM) at a glance |
| `03-key-concepts/` | Capability, Boundaryless Information Flow, stakeholder management |
| `04-adm-phases/` | Deep dive on every ADM phase, Preliminary through H, plus Requirements Management |
| `05-guidelines-and-techniques/` | Principles, gap analysis, risk management, migration planning techniques |
| `06-adapting-the-adm/` | Adapting the ADM for scope, security, SOA, agile |
| `07-architecture-governance/` | Governance framework, compliance, architecture board |
| `08-views-viewpoints-stakeholders/` | Stakeholder management, viewpoints vs. views |
| `09-building-blocks/` | Architecture Building Blocks (ABBs) vs. Solution Building Blocks (SBBs) |
| `10-adm-deliverables/` | Deliverables vs. artifacts vs. building blocks; key deliverables per phase |
| `11-enterprise-continuum/` | Foundation → Common Systems → Industry → Organization continuum |
| `12-architecture-repository/` | Repository structure and its relation to the Enterprise Continuum |
| `13-content-framework-metamodel/` | Core/extension content metamodel entities and relationships |
| `14-architecture-capability-framework/` | Standing up and governing the EA function itself |
| `practice-exams/` | Two full-length, syllabus-spanning Part 1 mock exams |
| `part-2-certified/` | Part 2 track: exam overview, scenario technique, two 8-scenario gradient-scored mock exams |
| `glossary.md` | Every term/acronym the Foundation exam expects you to know |

## Exam target

TOGAF 10 Foundation (Part 1): 40 multiple-choice questions, 60 minutes, closed book, pass mark **55%**
(22/40). Part 1 must be passed before Part 2 (Certified level) can be attempted.

TOGAF 10 Practitioner (Part 2): 8 complex scenario questions with gradient scoring (5/3/1/0 points),
90 minutes, open book, pass mark **60%** (24/40). See
[`part-2-certified/00-exam-overview.md`](part-2-certified/00-exam-overview.md).
