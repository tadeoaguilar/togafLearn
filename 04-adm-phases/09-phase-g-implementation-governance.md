# Phase G: Implementation Governance

## Objective

Provide architectural oversight of the implementation. Phase G ensures that the actual solutions being
built (by delivery teams, vendors, developers) conform to the target architecture defined in Phases B–D,
via formal governance mechanisms — chiefly the **Architecture Contract**.

## Key Activities

1. **Confirm scope and priorities** for deployment with development/delivery management.
2. **Identify deployment resources and skills**.
3. **Guide development of solutions deployment** — architects support delivery teams, answering design
   questions and resolving ambiguities.
4. **Perform Architecture Compliance Reviews** — formally check that what is being built matches the
   approved architecture (or that deviations are explicitly approved).
5. **Produce/operate Architecture Contracts** — the formal agreements between the architecture function and
   those implementing it (e.g., a development team or vendor), specifying what must be delivered and the
   governance/compliance expectations.
6. **Implement business and IT operations** as needed for the new solution to go live.

## Typical Outputs

- **Architecture Contract(s)** — signed agreements binding implementation teams to the architecture.
- **Compliance Assessments** — formal reviews checking solutions against the architecture.
- Change requests raised where deviations are needed (feeding into Phase H if significant).

## Cornerstone CAT Walkthrough

The iPaaS vendor building the Integration Hub and the internal team building the DBS API Adapter each
receive an **Architecture Contract** specifying: the required API standards (REST/JSON, OAuth2, as defined
in Phase D), the mandatory use of the shared "Machine" entity key (from Phase C's Data Architecture), and
data classification handling rules for VisionLink-sourced data (from the governance principle set in the
Preliminary Phase).

During build, the Architecture Board runs a **Compliance Review** at the end of Quarter 1 (the integration
test milestone flagged back in Phase F) and finds a deviation: the iPaaS vendor's default connector caches
VisionLink fault-code data locally for 24 hours for performance reasons, which conflicts with the OEM data
handling agreement requiring near-real-time-only caching. This is:
- **Not** significant enough to trigger a full new ADM cycle (Phase H concern) — it's a **solution-level
  compliance deviation** to be resolved within Phase G by amending the Architecture Contract's
  configuration requirements and re-testing.
- Documented via a formal compliance assessment, and the fix (reducing the cache TTL and adding a
  cache-invalidation webhook) is required before the contract is considered fulfilled.

This distinction — solution-level deviations handled in Phase G vs. environment/scope changes big enough to
trigger Phase H — is a common source of confusion the exam probes directly.

## Key Terms to Memorize

- **Architecture Contract** — the formal agreement governing the relationship between the architecture
  function and an implementation team/vendor; specifies compliance requirements.
- **Compliance Assessment / Architecture Compliance Review** — formal check that a delivered solution
  conforms to the approved architecture.
- Phase G governs **implementation of already-decided architecture** — it does not redesign the
  architecture (that would trigger Phase H / a new cycle if the change is significant).

## Practice Questions

**1. What is an Architecture Contract?**
A. A synonym for the Statement of Architecture Work
B. A formal agreement between the architecture function and an implementation team/vendor specifying compliance requirements
C. A financial contract for hardware procurement
D. The employment contract of an enterprise architect
<details><summary>Answer</summary>
**B**. Architecture Contracts are the specific Phase G governance instrument binding delivery to the
approved architecture.
</details>

**2. Phase G's primary role is to:**
A. Design the target Business Architecture
B. Provide architectural oversight and governance during implementation/build
C. Identify stakeholders for the first time
D. Establish Architecture Principles
<details><summary>Answer</summary>
**B**. Phase G is about governing the build against an already-approved architecture, not designing it.
</details>

**3. At Cornerstone CAT, the iPaaS vendor's 24-hour data caching deviation is best classified as:**
A. A reason to restart the entire ADM cycle at Phase A
B. A solution-level compliance deviation, resolved within Phase G via the Architecture Contract
C. Something Requirements Management alone can fix
D. A Preliminary Phase tailoring issue
<details><summary>Answer</summary>
**B**. It's a specific implementation non-conformance, appropriately handled through Phase G's compliance
process rather than escalated to a full new cycle.
</details>

**4. What distinguishes a Phase G issue from a Phase H trigger?**
A. There is no distinction; they are the same
B. Phase G handles solution-level compliance deviations during build; Phase H handles changes significant
   enough to warrant a new architecture cycle
C. Phase G only applies to hardware; Phase H only to software
D. Phase H happens before Phase G always
<details><summary>Answer</summary>
**B**. This scale distinction (in-flight compliance fix vs. re-triggering the ADM) is a key, testable
nuance.
</details>

**5. Which of the following is a typical Phase G output?**
A. The Architecture Vision document
B. Compliance Assessments and executed Architecture Contracts
C. The Business Footprint diagram
D. The Data Entity/Business Function matrix
<details><summary>Answer</summary>
**B**. These are the defining Phase G work products; the others belong to Phases A, B, and C respectively.
</details>
