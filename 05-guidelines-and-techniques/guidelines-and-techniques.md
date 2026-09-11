# 5. Guidelines and Techniques

The ADM Guidelines & Techniques provide reusable tools that apply *across* multiple ADM phases, rather
than being specific to one phase. The Foundation exam expects recognition of what each technique is for
and, roughly, where it's used — not deep mastery of how to execute it.

## Architecture Principles (deep dive — introduced in the Preliminary Phase, Unit 4)

Already covered structurally in the Preliminary Phase file. Worth re-emphasizing here: principles must be
**understandable** (clear intent), **robust** (enable good decisions), **complete** (cover every situation),
**consistent** (not self-contradictory), and **stable** (don't change often). At Cornerstone CAT, "Machine
Data Is a Shared Enterprise Asset" must remain stable even as specific systems change around it.

## Stakeholder Management

A structured technique (used most heavily in Phase A, referenced throughout) for identifying stakeholders,
classifying them (e.g., by a power/interest grid), understanding their concerns, and defining an engagement/
communication approach for each. Fully detailed with the Cornerstone CAT stakeholder map in
`08-views-viewpoints-stakeholders/`.

## Business Scenarios

A technique used (primarily in Phase A, sometimes Phase B) to help discover and document business
requirements, by describing: a business process/problem, the environment, the desired outcome, and the
human/computing actors involved and their roles. Effectively a structured way to elicit the "why" and
"who" behind an architecture engagement before diving into models.

**Cornerstone CAT example**: A business scenario for "Connected Predictive Service" would narrate: a fleet
customer's excavator throws a hydraulic pressure fault code at 2 AM; today, nobody notices until the
machine breaks down mid-shift three days later; the desired outcome is that a dispatcher receives an
automated alert by 7 AM and proactively contacts the customer to schedule service before failure — with
actors being the machine (via VisionLink), the alerting system, the dispatcher, and the customer.

## Gap Analysis

Introduced in Phases B/C/D: a technique for identifying what's missing between the baseline and target
architectures. TOGAF also describes a specific gap-analysis technique using a matrix of baseline elements
(rows) against target elements (columns), marking cells as "included," "eliminated," or "new" — this is the
literal mechanic behind every gap analysis mentioned in the ADM phase files.

## Migration Planning Techniques

Includes **Implementation Factor Assessment and Deduction** (assessing which factors — technical, business,
financial, risk — most influence sequencing) and techniques for calculating relative project priority
using weighted business value and risk. Directly underlies the prioritization done in Phase F (see the
Cornerstone CAT Phase F walkthrough's Q1–Q3 sequencing).

## Risk Management

A technique for identifying, classifying, and mitigating risk throughout the ADM — not a one-time
activity. TOGAF describes assessing risk on two dimensions: the **likelihood** and the **impact/severity**
of a risk event, and tracking mitigated ("residual") risk after controls are applied.

**Cornerstone CAT example**: The dependency between the DBS API Adapter team and the iPaaS vendor (flagged
in Phase F) is a risk with moderate likelihood (different vendors, integration always carries risk) and
high impact (blocks the whole predictive service capability) — which is why Phase F assigned an explicit
integration test milestone as a mitigation, converting an unmanaged risk into a tracked, governed one.

## Capability-Based Planning

Covered in Unit 3 — the technique for structuring transformation around business capability increments
rather than pure technology delivery.

## Key Terms to Memorize

- **Business Scenario** — structured technique to elicit business requirements: process, environment,
  desired outcome, actors.
- **Gap Analysis matrix** — baseline elements vs. target elements, marked included/eliminated/new.
- **Risk Management** — ongoing assessment of likelihood × impact, with tracked mitigation (residual risk).
- **Implementation Factor Assessment and Deduction** — technique for determining what most influences
  migration sequencing.

## Practice Questions

**1. A Business Scenario technique is primarily used to:**
A. Configure network firewalls
B. Discover and document business requirements by describing the process, environment, outcome, and actors involved
C. Perform Architecture Compliance Reviews
D. Classify data entities
<details><summary>Answer</summary>
**B**. Business Scenarios are a structured requirements-elicitation technique, mainly used in Phase A.
</details>

**2. In a Gap Analysis matrix, an item that exists in the target but not the baseline is typically marked as:**
A. Eliminated
B. Included
C. New
D. Deprecated
<details><summary>Answer</summary>
**C**. "New" marks target-only items; "eliminated" marks baseline-only items being retired; "included"
marks items present in both.
</details>

**3. Risk in TOGAF's Risk Management technique is assessed along which two dimensions?**
A. Cost and schedule
B. Likelihood and impact/severity
C. Business and IT
D. Baseline and target
<details><summary>Answer</summary>
**B**. Risk is classified by likelihood and impact, with residual risk tracked after mitigation.
</details>

**4. At Cornerstone CAT, assigning an integration test milestone specifically because two different
vendors are involved is an example of:**
A. Business Scenario technique
B. Risk mitigation, converting an identified risk into a governed, tracked activity
C. Architecture Principle definition
D. Enterprise Continuum classification
<details><summary>Answer</summary>
**B**. This is a direct application of the Risk Management technique — identify a risk, then apply a
mitigating control.
</details>

**5. Which technique focuses on structuring transformation around incremental business-outcome delivery?**
A. Gap Analysis
B. Capability-Based Planning
C. Stakeholder Management
D. Risk Management
<details><summary>Answer</summary>
**B**. Capability-Based Planning (Unit 3) is the technique focused on incremental, capability-oriented
delivery.
</details>
