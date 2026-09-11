# Phase F: Migration Planning

## Objective

Finalize a detailed, prioritized **Implementation and Migration Plan**, coordinating with the enterprise's
change/portfolio management processes. Phase F takes the work packages and transition architectures from
Phase E and turns them into a concrete, sequenced, resourced, risk-assessed plan.

## Key Activities

1. **Assign business value to each work package** — often using a defined business-value assessment
   technique, so projects can be prioritized objectively rather than politically.
2. **Prioritize work packages/projects** by value, risk, dependency, and cost.
3. **Finalize the Architecture Roadmap and Implementation and Migration Plan** — the schedule of which
   Transition Architecture is delivered when, by which project.
4. **Confirm architecture governance** for the implementation phase (sets up Phase G).
5. Ensure the plan is compatible with the organization's existing **project/portfolio management** frameworks
   (Phase F is where enterprise architecture governance meets standard PM/PMO practice).

## Typical Outputs

- **Implementation and Migration Plan** — the detailed, sequenced, resourced plan.
- Finalized **Architecture Roadmap**.
- **Transition Architecture** detail confirmed/refined (if used).
- Updated **Architecture Definition Document** and **Requirements** repository.

## Cornerstone CAT Walkthrough

Using a simple value/risk scoring, the team prioritizes:

1. **DBS API Adapter** — high business value (unblocks everything else), moderate risk (touches a legacy
   system) → scheduled first, Quarter 1.
2. **Integration Hub + Cat connectors (iPaaS)** — high value, higher risk (new vendor, new pattern) →
   Quarter 1–2, run in parallel with the adapter work since they're independent until integration testing.
3. **Field Service Mobile App Offline Mode** — medium value, low risk (existing vendor, incremental
   change) → Quarter 2, sequenced after the Integration Hub has a stable API to build against.
4. **Customer Portal Predictive Alerts** — lower urgency (internal-facing value first, customer-facing
   second) → Quarter 3, deliberately last so the underlying data pipeline is proven before it's exposed
   externally.

This directly matches the **Transition Architectures** from Phase E: Transition Architecture 1 (pilot,
top 20 accounts) is realized by the completion of work packages 1–3 in Quarters 1–2; Transition
Architecture 2 (regional rollout) and the full target follow in Quarters 3–4.

The plan also flags a dependency risk: the DBS API Adapter project and the iPaaS Integration Hub project
have different vendors, so Phase F explicitly assigns an integration test milestone at the end of Quarter
1 as a governance checkpoint — feeding directly into Phase G.

## Key Terms to Memorize

- **Implementation and Migration Plan** — the finalized, detailed, sequenced plan for realizing the target
  architecture, the primary output of Phase F.
- **Architecture Roadmap** — lists the work packages/projects over time; drafted in E, finalized in F,
  maintained through G/H.
- Phase F work must align with the organization's existing **project and portfolio management** practices —
  TOGAF doesn't replace PMO methods, it interfaces with them.

## Practice Questions

**1. What is the primary output of Phase F?**
A. The Architecture Vision document
B. A detailed, prioritized Implementation and Migration Plan
C. The Architecture Principles
D. The Data Entity catalog
<details><summary>Answer</summary>
**B**. Phase F's defining output is the finalized Implementation and Migration Plan.
</details>

**2. How does Phase F differ from Phase E regarding work packages?**
A. They are identical activities
B. Phase E identifies and groups work packages and evaluates sourcing; Phase F prioritizes, sequences, and finalizes the detailed plan for delivering them
C. Phase F identifies work packages; Phase E finalizes the plan
D. Neither phase deals with work packages
<details><summary>Answer</summary>
**B**. This is the correct division of labor between the two phases.
</details>

**3. Why does Cornerstone CAT sequence the Customer Portal Predictive Alerts feature last?**
A. Random ordering with no rationale
B. To prove the underlying data pipeline internally before exposing predictive data externally to customers, reducing risk
C. Because Phase F forbids customer-facing features
D. Because it has the highest business value
<details><summary>Answer</summary>
**B**. Sequencing by risk and dependency (validate internally first) is a deliberate Phase F migration
planning decision.
</details>

**4. Assigning business value scores to work packages in Phase F serves what purpose?**
A. To satisfy a Phase A requirement retroactively
B. To enable objective prioritization of projects by value, risk, dependency, and cost
C. To replace the need for an Architecture Roadmap
D. To eliminate the need for Phase G governance
<details><summary>Answer</summary>
**B**. Objective, defensible prioritization is exactly why Phase F includes business-value assessment.
</details>

**5. Phase F's plan must be compatible with:**
A. Only the Enterprise Continuum classification
B. The organization's existing project and portfolio management processes
C. Only Caterpillar's OEM governance
D. Nothing outside the ADM
<details><summary>Answer</summary>
**B**. TOGAF explicitly expects Phase F to interface with standard PM/PMO practice rather than replace it.
</details>
