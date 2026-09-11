# Phase E: Opportunities and Solutions

## Objective

Perform the initial implementation planning: identify the major implementation projects (work packages),
group related deliverables into transition architectures if a phased approach is needed, and evaluate the
business's sourcing/delivery options (build, buy, reuse) for realizing the target architectures defined
in Phases B–D. This is where the architecture stops being a "design" and starts becoming a "plan."

## Key Activities

1. **Confirm the enterprise's capacity for change** — realistic assessment of budget, resourcing, appetite.
2. **Review and consolidate gap analysis results** from Phases B, C, and D into one consolidated view.
3. **Identify and group work packages/projects** — logical bundles of work that deliver a coherent piece
   of the target architecture.
4. **Identify Transition Architectures** — if the change is too large for one step, define intermediate
   states between baseline and the final target architecture.
5. **Assess business/IT interdependencies** — what must happen in what order.
6. **Evaluate sourcing options**: build in-house, buy a package (COTS), outsource, or reuse an existing
   asset — this is the formal build-vs-buy decision point referenced (but not decided) back in Phase C.

## Typical Outputs

- **Consolidated Gaps, Solutions, and Dependencies matrix**.
- Draft/updated **Architecture Roadmap** (which projects/capabilities land in which increment).
- Initial **Implementation and Migration Plan** (refined into its final form in Phase F).
- **Transition Architectures**, if multiple steps are needed.

## Cornerstone CAT Walkthrough

Consolidating the gaps identified in Phases B–D, the team groups the work into distinct **work packages**:

1. **Integration Hub & Machine 360 API** (new build vs. buy decision).
2. **DBS API Adapter** (extend the existing DBS rather than replace it — a "buy vs. extend" call favoring
   extend, since full DBS replacement was judged too costly and risky given the capital constraint from
   Phase A).
3. **Field Service Mobile App Offline Mode** (extend the existing app, built by the current vendor).
4. **Customer Portal Predictive Alerts** (new feature on the existing portal).

**Build vs. buy analysis**: for the Integration Hub, the team evaluates buying an off-the-shelf **Field
Service Management (FSM)** platform (faster, but less tailored to Cat SIS2/VisionLink specifics) against
building a lightweight custom integration layer (slower, but precisely fitted, and reusable as a Common
Systems Architecture asset for future initiatives — see Unit 11). They choose to **buy an integration
platform-as-a-service (iPaaS) product** and build only the Cat-specific connectors on top — a hybrid,
which is a realistic and common real-world outcome of this phase.

**Transition Architecture**: because rolling out to all branches at once is too risky, Phase E defines two
transition steps: **Transition Architecture 1** — pilot with the top 20 fleet accounts at the main branch
only; **Transition Architecture 2** — regional rollout; **Target Architecture** — full company rollout
including eventual extension to Sales/Rental data.

This directly sets up Phase F, which will sequence and schedule these work packages and transition steps.

## Key Terms to Memorize

- **Work Package** — a logically related set of activities/deliverables that realizes a piece of the target architecture.
- **Transition Architecture** — an intermediate architecture state between baseline and target, used when
  change must be phased.
- **Build vs. Buy** — the sourcing decision (build, buy/COTS, outsource, reuse) finalized in Phase E.
- **Architecture Roadmap** (first drafted here, finalized/maintained through F–H) — lists work packages
  over time to close the gaps.

## Practice Questions

**1. Phase E's primary purpose is to:**
A. Design the target Data Architecture
B. Identify implementation work packages, evaluate sourcing options, and begin implementation planning
C. Establish architecture governance boards
D. Perform the final compliance review before go-live
<details><summary>Answer</summary>
**B**. Phase E is squarely about turning consolidated gaps into actionable projects and sourcing decisions.
</details>

**2. A "Transition Architecture" is:**
A. The final target architecture
B. An intermediate architecture state between baseline and target, used to phase a large change
C. A synonym for Architecture Vision
D. Only used in Phase H
<details><summary>Answer</summary>
**B**. Transition Architectures exist when the full change can't reasonably happen in one step.
</details>

**3. At Cornerstone CAT, choosing to buy an iPaaS product and build only Cat-specific connectors on top is
an example of:**
A. A pure "build" decision
B. A hybrid build/buy sourcing decision, evaluated in Phase E
C. A Phase B business process decision
D. A Requirements Management artifact
<details><summary>Answer</summary>
**B**. Phase E explicitly evaluates and can select hybrid sourcing strategies, not just pure build or pure buy.
</details>

**4. Why does Cornerstone CAT define a phased rollout (pilot → regional → full) rather than a single
big-bang deployment?**
A. TOGAF forbids single-step rollouts
B. The scale of change and risk warrants Transition Architectures, defined in Phase E and sequenced in Phase F
C. Phase E has no bearing on rollout sequencing
D. Because Phase G requires it retroactively
<details><summary>Answer</summary>
**B**. This is a textbook use of Transition Architectures for a change too large/risky for one step.
</details>

**5. Which of the following would be an output of Phase E?**
A. A finalized, detailed Implementation and Migration Plan with locked schedule and budget
B. An initial Implementation and Migration Plan and a consolidated Gaps/Solutions/Dependencies matrix
C. The final Architecture Change Management report
D. The Architecture Principles list
<details><summary>Answer</summary>
**B**. Phase E produces the *initial* plan and consolidated matrix; the *detailed, final* plan is a Phase
F output. Architecture Principles come from the Preliminary Phase.
</details>
