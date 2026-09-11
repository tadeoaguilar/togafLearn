# 7. Architecture Governance

## What Architecture Governance Is

The practice and orientation by which enterprise architectures are managed and controlled at an
organization-wide level. It ensures architecture decisions are made consistently, compliance is monitored,
and there's a clear escalation/exception path when reality diverges from the approved architecture.

## Core Elements

- **Architecture Board** — the governance body (people) that reviews and approves architecture decisions,
  resolves disputes, and grants exceptions. Composition typically spans business and IT senior stakeholders.
- **Architecture Compliance** — the process of reviewing solutions/projects against the approved
  architecture (executed concretely in Phase G via Compliance Assessments — Unit 4).
- **Architecture Contracts** — the formal governance agreements binding implementation teams (Unit 4,
  Phase G).
- **Dispensations** — formally approved, time-bound exceptions to a compliance requirement, when full
  compliance isn't immediately achievable, tracked so they don't become silent permanent gaps.
- **Governance Repository** — where principles, standards, contracts, and compliance records are stored
  (part of the broader Architecture Repository, Unit 12).

## Why Governance Matters (the business case)

Without governance, architecture becomes descriptive documentation nobody is bound by — every project
re-derives its own answer to "what technology/data model should I use," recreating exactly the
disconnected-systems problem in the Cornerstone CAT scenario. Governance is what turns architecture from
"advice" into "an enforced set of decisions with a clear approval and exception process."

## Cornerstone CAT Walkthrough

**Architecture Board composition**: CIO (chair), VP Product Support, VP Sales & Rental, Parts Manager, and
a rotating technical architect — deliberately mixing business and IT so governance decisions aren't purely
technical.

**Compliance in action**: Recall from Phase G that the iPaaS vendor's caching behavior violated the OEM
data handling requirement. The Architecture Board's governance process is what defines *how* that gets
resolved: a formal Compliance Assessment is filed, the vendor is required to remediate under the existing
Architecture Contract, and — because remediation will take two extra weeks — the Board grants a
**dispensation**: a time-bound, documented exception allowing the pilot to proceed with the 24-hour cache
for two weeks, with an explicit expiry date and required fix, rather than either (a) blocking the whole
pilot or (b) silently accepting a permanent violation.

**Escalation path**: If the Field Service Mobile App team wanted to use a different data format than the
REST/JSON standard (Phase D) for a legitimate technical reason (e.g., a binary protocol needed for
low-bandwidth rural sync), that request goes to the Architecture Board for a **formal exception decision** —
not a unilateral team decision — ensuring the standard isn't quietly eroded project by project.

## Key Terms to Memorize

- **Architecture Board** — the governing body approving architecture decisions and exceptions.
- **Architecture Compliance** — the ongoing process of checking solutions against approved architecture.
- **Dispensation** — a formally approved, time-bound exception to a compliance requirement.
- Governance turns architecture from documentation into an **enforced, auditable** set of decisions.

## Practice Questions

**1. What is the primary role of an Architecture Board?**
A. Writing application source code
B. Governing and approving architecture decisions, resolving disputes, and granting exceptions
C. Managing the company payroll
D. Selling equipment to customers
<details><summary>Answer</summary>
**B**. The Architecture Board is the core governance body for architecture decision-making.
</details>

**2. A "dispensation" in TOGAF governance terms is:**
A. A permanent, silent exception to a standard with no tracking
B. A formally approved, time-bound exception to a compliance requirement
C. A synonym for an Architecture Contract
D. A type of Transition Architecture
<details><summary>Answer</summary>
**B**. Dispensations are explicitly time-bound and documented, unlike an untracked silent gap.
</details>

**3. At Cornerstone CAT, why does the Architecture Board grant a dispensation rather than simply blocking
the pilot over the caching issue?**
A. Because governance always favors delaying projects indefinitely
B. Because a time-bound, documented exception lets the pilot proceed while ensuring the issue is still tracked and resolved by a set deadline
C. Because dispensations are illegal under TOGAF
D. Because the CIO has no authority to grant exceptions
<details><summary>Answer</summary>
**B**. This is precisely the purpose of a dispensation — balancing pragmatism with accountability.
</details>

**4. Why is the Architecture Board deliberately composed of both business and IT senior stakeholders?**
A. To make meetings larger for no reason
B. Because architecture governance decisions have both business and technical implications and need
   balanced representation
C. Because TOGAF requires exactly five board members
D. Because IT stakeholders are not allowed to vote
<details><summary>Answer</summary>
**B**. Mixed business/IT composition ensures governance decisions properly weigh both dimensions.
</details>

**5. Without architecture governance, what problem is most likely to recur?**
A. Excessive documentation with no other issues
B. Projects re-deriving their own technology/data answers independently, recreating siloed, inconsistent
   systems
C. Too much stakeholder engagement
D. Requirements Management becoming unnecessary
<details><summary>Answer</summary>
**B**. This is exactly the disconnected-systems problem that motivated Cornerstone CAT's EA initiative in
the first place — governance is what prevents its recurrence.
</details>
