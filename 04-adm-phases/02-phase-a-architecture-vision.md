# Phase A: Architecture Vision

## Objective

Develop a high-level, aspirational view of the value that the architecture project will deliver, and
secure formal approval to proceed. Phase A is where a business need becomes a *chartered architecture
project* — it answers "what are we doing, why, for whom, and who has authorized it?"

## Key Activities

1. **Establish the project** and confirm/receive the **Request for Architecture Work** (the formal trigger
   document, typically issued by the sponsoring organization).
2. **Identify stakeholders, concerns, and business requirements** at a high level (detailed stakeholder
   analysis technique is in `05-guidelines-and-techniques/` and `08-views-viewpoints-stakeholders/`).
3. **Confirm business goals, drivers, and constraints**.
4. **Evaluate business capabilities** relevant to the initiative (Capability-Based Planning, `03-key-concepts/`).
5. **Assess readiness for business transformation** — an org's ability to absorb the coming change.
6. **Define scope** and identify/prioritize the risks.
7. **Develop the Architecture Vision** — a high-level, "elevator pitch" description of the baseline and
   target environments, from a business, data, application, and technology perspective, framed by a
   headline diagram (often the "Architecture Vision" one-page storyboard).
8. **Secure formal approval** — get sign-off from sponsors to proceed to Phase B.

## Inputs / Outputs

- **Key input**: Request for Architecture Work.
- **Key outputs**: **Statement of Architecture Work** (the scope/approach/plan document — effectively the
  charter for the whole engagement), the **Architecture Vision** document itself, refined statements of
  business goals/drivers, initial stakeholder map, and initial risk register.

## Cornerstone CAT Walkthrough

The CEO issues a **Request for Architecture Work**: "Reduce unplanned equipment downtime for our top
fleet customers by enabling predictive maintenance." The architecture team runs Phase A:
- **Stakeholders**: CEO (sponsor), VP Product Support, CIO, Parts Manager, field technicians, and — as an
  external stakeholder — fleet customers' Equipment Managers.
- **Business goals/drivers**: differentiate against independent repair shops, protect high-margin parts
  and service revenue, and meet a growing customer expectation (set by Caterpillar's own VisionLink
  marketing) that "the dealer should know about a problem before I do."
- **Constraints**: must integrate with Caterpillar-owned SIS2 and VisionLink under OEM data agreements;
  limited capital budget (favors phased delivery over a big-bang DBS replacement).
- **Architecture Vision statement**: "Cornerstone CAT will deliver Connected Predictive Service: a single,
  integrated view of machine health, parts availability, and work orders that lets us schedule maintenance
  before failure, for at least our top 100 fleet accounts within 18 months."
- The **Statement of Architecture Work** formally scopes Phases B–D to cover the Service and Parts business
  units first (not Sales, Rental, or Power Systems — explicitly out of scope for this iteration), and is
  signed off by the CEO before Phase B begins.

## Key Terms to Memorize

- **Request for Architecture Work** — the formal trigger document that initiates an architecture engagement.
- **Statement of Architecture Work** — the Phase A output defining scope, approach, roles, and the plan; the "charter."
- **Architecture Vision** — the high-level, approved description of baseline/target across all four domains, used to secure buy-in.

## Practice Questions

**1. What document formally triggers the start of an ADM cycle at Phase A?**
A. The Architecture Roadmap
B. The Request for Architecture Work
C. An Architecture Contract
D. The Solution Building Block catalog
<details><summary>Answer</summary>
**B**. The Request for Architecture Work is the formal input that starts Phase A.
</details>

**2. What is the primary purpose of the Statement of Architecture Work?**
A. To list every data entity in the enterprise
B. To define the scope, approach, roles, and plan for the architecture engagement, and secure approval to proceed
C. To document network topology
D. To record compliance assessments from Phase G
<details><summary>Answer</summary>
**B**. It functions as the project charter for the engagement, produced and approved in Phase A.
</details>

**3. In the Cornerstone CAT scenario, why does Phase A explicitly scope OUT the Sales, Rental, and Power
Systems business units?**
A. Because TOGAF forbids more than one business unit per engagement
B. Because Phase A defines the scope of the specific architecture initiative, and this one is chartered
   narrowly around Service and Parts
C. Because those units have no stakeholders
D. Because Requirements Management does not apply to them
<details><summary>Answer</summary>
**B**. Defining and constraining scope is a core Phase A activity; nothing prevents future ADM cycles from
covering the other units later.
</details>

**4. The Architecture Vision produced in Phase A is best described as:**
A. A fully detailed technical design ready for implementation
B. A high-level, aspirational description of baseline and target states across all four architecture domains, used to gain stakeholder buy-in
C. A finished Data Architecture
D. A legal contract with Caterpillar
<details><summary>Answer</summary>
**B**. It is intentionally high-level ("elevator pitch") — detailed domain architectures come in Phases B–D.
</details>

**5. Which of these is NOT a typical Phase A activity?**
A. Identifying stakeholders and their concerns
B. Assessing business transformation readiness
C. Producing the detailed target Data Architecture data entity model
D. Securing formal sponsor approval to proceed
<details><summary>Answer</summary>
**C**. Detailed Data Architecture modeling happens in Phase C, not Phase A.
</details>
