# How to Answer Part 2 Scenario Questions

Part 2 questions are long. A typical scenario has three to five paragraphs about an organization, the
situation it is in, and a specific problem. Then comes a one-line question and four long answer options
that all sound reasonable. This guide gives you a method you can repeat on every question, and then walks
through one Cornerstone CAT example in full.

## The 6-step method (about 11 minutes per question)

1. **Read the question line first (30 seconds).** Before you read the scenario, read the actual question
   at the bottom ("Which of the following is the best approach to…?"). Then you know what to look for.
2. **Read the scenario and mark the facts that constrain the answer (3–4 minutes).** Note:
   - **Where in the ADM you are**: which phase, or a trigger that starts one (a Request for Architecture
     Work, a change request, a compliance review).
   - **Who the stakeholders are** and what each one cares about. Note especially any stakeholder who is
     blocking, worried, or has been left out.
   - **The constraints**: regulations, an OEM or franchisor mandate, budget, deadlines, principles that
     already exist, agile delivery, outsourced suppliers.
   - **The actual problem** in one sentence. Write it down.
3. **Name the TOGAF concept being tested (1 minute).** Most scenarios test one main idea: stakeholder
   management, gap analysis, compliance, change classification, risk, transition planning, and so on. If
   you're unsure, open the standard at the relevant phase's **Objectives** and **Steps**.
4. **Eliminate the distractor (1–2 minutes).** One option is usually clearly wrong. See the patterns below.
5. **Rank the remaining three (3–4 minutes).** Compare them against the constraints you marked. The best
   answer usually deals with **every** constraint you marked. The second-best deals with most of them. The
   1-point answer deals with a different problem from the one asked.
6. **Choose and move on.** Don't spend more than 15 minutes on one question. A 3-point answer on every
   question still passes.

## Distractor and low-score patterns (memorize these)

| Pattern | Why it scores low | Typical wording |
|---|---|---|
| **Wrong phase** | It does a step from a different ADM phase, e.g. choosing products in Phase B or redoing the Vision during Phase G | "Immediately select the vendor…", "Restart Phase A…" |
| **Architect acts alone** | TOGAF architecture is done *with* stakeholders and under governance | "The lead architect should decide…", "without involving…" |
| **Skips governance** | It bypasses the Architecture Board, compliance reviews, dispensations or Architecture Contracts | "Allow the project to proceed and document it later" |
| **Over-reaction** | It treats a small issue as a reason for a full new cycle, or freezes everything | "Halt all projects until a new ADM cycle completes" |
| **Under-reaction** | It treats a significant change as if no architecture work were needed | "Note it in the log and continue unchanged" |
| **Technology first** | It jumps to tools, products or infrastructure before business needs are understood | "Deploy an API gateway to solve…" |
| **Generic TOGAF** | The steps are correct but take nothing from the scenario. These are often the 1-point option | "Follow the ADM steps as written in the standard" |
| **Ignores a stated constraint** | It contradicts a regulation, mandate or principle the scenario mentions | (Read carefully: the constraint was stated for a reason) |

## How 5-point and 3-point answers usually differ

The top two options are usually both "right", so the difference is subtle:

- **Completeness:** the 5-point answer deals with *all* stakeholders and constraints. The 3-point answer
  deals with the main one and drops a secondary one, such as Compliance or the OEM.
- **Sequence:** the 5-point answer does things in the right order (understand, then analyze, then
  propose, then get approval). The 3-point answer may do the right activities in a slightly wrong order.
- **Tailoring:** the 5-point answer uses the scenario's own artifacts and principles. The 3-point answer
  describes a correct but generic process.
- **Governance:** the 5-point answer routes decisions through the right governance body. The 3-point
  answer may make a reasonable decision but leave out the formal approval.

## Using the open book efficiently

- Know where these are in the standard before exam day: each ADM phase's **Objectives / Inputs /
  Steps / Outputs**, the Stakeholder Management technique, Risk Management, Gap Analysis, Migration
  Planning Techniques, Architecture Compliance, Architecture Contracts, and the Phase H change
  classification.
- Use the search function to **confirm** an answer, not to *find* one. If you start searching before you
  have a hypothesis, you'll run out of time.
- Step lists are especially useful for "what should be done **next**?" questions. Find the step the
  scenario has reached, and the next step in the list is usually the core of the best answer.

---

## Worked Example (Cornerstone CAT)

> Try it under exam conditions (8–11 minutes) before you read the analysis.

**Scenario.** Cornerstone CAT's EA team is in **Phase A** for the Connected Predictive Service initiative.
The CIO, who is the sponsor, has received a Request for Architecture Work and wants the Architecture Vision
approved within three weeks. In early workshops the **VP of Product Support** is enthusiastic: predictive
scheduling will raise first-time-fix rates. The **Parts Manager** is worried that automated parts
reservations triggered by fault codes will tie up inventory in parts that are never used. **Compliance/
Finance** has not attended any workshop, but warranty claims for repairs triggered by predictive alerts
will be audited by **Caterpillar Inc.**, which also requires that VisionLink data be used only under its
data-sharing terms. The CIO wants to skip further stakeholder work "to keep momentum".

**Question.** Which of the following is the best approach for the architect to take?

**A.** Agree with the CIO to keep momentum. Produce the Architecture Vision from the workshop notes so far,
get the CIO's sign-off, and record the Parts Manager's concern as a risk to address in Phase B.

**B.** Carry out stakeholder analysis to complete the stakeholder map. Identify Compliance/Finance and
Caterpillar Inc. as high-power stakeholders whose concerns (the warranty audit trail and VisionLink
data-use terms) are currently missing. Engage them before the Vision is finalized. Record the Parts
Manager's inventory concern as a requirement and risk to be addressed in the Vision. Present the approved
stakeholder map, the concerns, and a draft Vision to the CIO, explaining that these early steps lower the
risk of rework later and still fit the three-week target.

**C.** Begin Phase B immediately so that business process modeling can settle the Parts Manager's concern
with evidence, and invite Compliance/Finance to the Phase B workshops.

**D.** Ask the Architecture Board to replace the CIO as sponsor, because the CIO is ignoring stakeholder
management.

### Analysis

1. **Question line:** "best approach for the architect". This is a stakeholder and Phase A process
   question.
2. **Constraints marked:** Phase A; a three-week deadline; a supportive VP of Product Support; a
   concerned Parts Manager; Compliance/Finance missing; Caterpillar has power through its audit and
   data-use terms; a sponsor who wants to cut corners.
3. **Concept:** stakeholder management in Phase A, which means identifying stakeholders and their
   concerns before the Vision is approved.
4. **Distractor:** **D** (over-reaction, and it misunderstands governance; the Architecture Board doesn't
   replace sponsors over a disagreement) → **0**.
5. **Ranking:**
   - **B → 5.** It completes stakeholder analysis, covers the missing high-power stakeholders
     *including the OEM*, turns the Parts Manager's concern into a requirement or risk, stays in Phase A,
     and respects the sponsor's deadline by explaining the benefit to them.
   - **A → 3.** It respects the sponsor and logs one concern, but it leaves out two high-power
     stakeholders and the Caterpillar data-use constraint. This is the "missed a secondary stakeholder"
     pattern.
   - **C → 1.** Phase B work is legitimate, but it skips completing Phase A (wrong phase) and ignores
     the Caterpillar constraint.

**Takeaway:** if a scenario mentions a stakeholder who "has not been involved", the best answer almost
always involves them, in the current phase, before approval.

Related reading: [Phase A](../04-adm-phases/02-phase-a-architecture-vision.md) ·
[Views, Viewpoints & Stakeholders](../08-views-viewpoints-stakeholders/views-viewpoints-stakeholders.md) ·
[Guidelines & Techniques: Stakeholder Management](../05-guidelines-and-techniques/guidelines-and-techniques.md)
