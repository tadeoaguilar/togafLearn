# 4. ADM Phases — Overview

This is the densest, highest-yield unit on the exam. Each phase gets its own file with: objectives,
key inputs/outputs, the Cornerstone CAT walkthrough, and practice questions. This file gives the map.

```mermaid
flowchart TD
    PRE[Preliminary Phase] --> A[Phase A: Architecture Vision]
    A --> B[Phase B: Business Architecture]
    B --> C1[Phase C: Data Architecture]
    C1 --> C2[Phase C: Application Architecture]
    C2 --> D[Phase D: Technology Architecture]
    D --> E[Phase E: Opportunities and Solutions]
    E --> F[Phase F: Migration Planning]
    F --> G[Phase G: Implementation Governance]
    G --> H[Phase H: Architecture Change Management]
    H --> A
    RM((Requirements Management)) -.-> PRE
    RM -.-> A
    RM -.-> B
    RM -.-> C1
    RM -.-> C2
    RM -.-> D
    RM -.-> E
    RM -.-> F
    RM -.-> G
    RM -.-> H
```

## Phase Objectives at a Glance

| Phase | Objective | Key output |
|---|---|---|
| Preliminary | Establish the architecture capability: principles, governance, tailored framework | Architecture Principles, tailored architecture framework, Request for Architecture Work (trigger) |
| A: Architecture Vision | Confirm scope, sponsorship, vision, and get approval to proceed | Statement of Architecture Work, Architecture Vision document |
| B: Business Architecture | Define target Business Architecture and gap vs. baseline | Business Architecture (catalogs, matrices, diagrams) |
| C: Data Architecture | Define target Data Architecture and gap vs. baseline | Data Architecture (data entity/component catalogs, models) |
| C: Application Architecture | Define target Application Architecture and gap vs. baseline | Application Architecture (application/interface catalogs, diagrams) |
| D: Technology Architecture | Define target Technology Architecture and gap vs. baseline | Technology Architecture (technology catalogs, platform diagrams) |
| E: Opportunities and Solutions | Identify major work packages/projects and evaluate build-vs-buy | Consolidated Gaps/Solutions matrix, initial Implementation and Migration Plan |
| F: Migration Planning | Finalize a detailed, prioritized Implementation and Migration Plan | Implementation and Migration Plan, updated Architecture Roadmap |
| G: Implementation Governance | Provide architectural oversight during build/deploy | Architecture Contracts, compliance assessments |
| H: Architecture Change Management | Monitor and govern ongoing change; decide when to re-enter the cycle | Change requests, updated architecture repository |
| Requirements Management | Continuously manage requirements across all phases | The (always-current) requirements repository |

## A Mnemonic

**P**relude **A**ll **B**usiness **C**hoices **D**etermine **E**very **F**uture **G**oal's **H**andling
— (Preliminary, A, B, C, D, E, F, G, H) — clunky, but useful for recalling phase *order*, which the exam
tests directly ("what comes immediately after Phase E?").

## How to Read the Next 11 Files

Each phase file in this folder follows: **Objective → Key Approach/Activities → Inputs/Outputs → Cornerstone
CAT Walkthrough → Key Terms → Practice Questions**. Read them in order — later phases assume the outputs of
earlier ones (e.g., Phase D's Technology Architecture decisions assume the Application Architecture from
Phase C is already defined).
