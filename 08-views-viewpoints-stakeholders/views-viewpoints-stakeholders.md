# 8. Architecture Views, Viewpoints, and Stakeholders

This is one of the highest-value units for exam terminology precision — the Viewpoint/View distinction is
a classic trap question.

## Stakeholders and Concerns

- **Stakeholder** — an individual, team, or organization with interests in, or concerns relative to, the
  outcome of the architecture.
- **Concern** — a key interest that is crucially important to a stakeholder, and will strongly influence
  how they judge the architecture's acceptability (e.g., "will this be secure," "will this be affordable,"
  "will my job change").

## Stakeholder Management Technique

1. **Identify stakeholders**.
2. **Classify their positions** — a common tool is a **power/interest grid**, plotting stakeholders by how
   much influence they have versus how much interest they have in the outcome, to decide engagement
   strategy (manage closely, keep satisfied, keep informed, monitor).
3. **Determine stakeholder concerns**.
4. **Determine the appropriate Viewpoints** to address those concerns.
5. **Generate Views** for each stakeholder group, and use them to secure buy-in/engagement.

## Viewpoint vs. View — THE Key Distinction

- **Viewpoint** — a specification, template, or model of the kinds of information that should appear in a
  view, and the conventions/notation for representing it. It is *generic and reusable* — think of it as
  the "lens" or "template" (analogous to a camera lens type).
- **View** — the actual representation of a specific architecture, constructed by applying a viewpoint,
  relevant to a specific set of stakeholder concerns. It is *specific* — the actual "photograph" taken
  using that lens.

**Memory aid**: Viewpoint = the *template/lens* (generic, reusable). View = the *result* (specific,
concrete, built for a stakeholder). Every View is built *from* a Viewpoint.

## Cornerstone CAT Walkthrough

- **Stakeholder**: the **Parts Manager**. **Concern**: "Will this change reduce my inventory accuracy or
  create parts stockouts?" **Viewpoint chosen**: a Data Entity/Business Function matrix viewpoint, focused
  on Part and Work Order entities. **View produced**: a specific matrix showing exactly which new business
  functions (e.g., "Auto-Reserve Part") will read/write Part inventory data, and what controls prevent
  double-reservation — addressing the Parts Manager's concern directly, without showing them the full
  technical Application Communication diagram they don't need.

- **Stakeholder**: the **CEO**. **Concern**: "Will this differentiate us competitively and pay for itself?"
  **Viewpoint chosen**: a Business Footprint viewpoint tied to strategic goals. **View produced**: a
  one-page diagram tracing "Reduce unplanned downtime" → "Predictive Maintenance Triage" capability →
  competitive differentiation vs. independent repair shops — deliberately omitting technical detail
  irrelevant to this stakeholder.

- **Stakeholder**: **Field Technicians**. **Concern**: "Will I actually have what I need on-site, and will
  this add work for me?" **Viewpoint chosen**: a Process Flow viewpoint at the task level. **View
  produced**: a simple before/after value-stream comparison (from Phase B) showing the technician's actual
  day-to-day workflow change.

- **Power/Interest grid placement**: The **CEO** is high power/high interest → managed closely (frequent
  briefings). The **Caterpillar OEM liaison** is high power/moderate interest (they care about compliance
  with data agreements more than the initiative's business outcomes) → kept satisfied (compliance
  checkpoints, not day-to-day involvement). **Field Technicians** are low power/high interest (their daily
  work changes a lot, but they don't set strategy) → kept informed and consulted, since their buy-in
  determines whether the change actually sticks operationally.

## Key Terms to Memorize

- **Stakeholder** — party with interest/concern in the architecture outcome.
- **Concern** — a key interest strongly influencing a stakeholder's judgment of acceptability.
- **Viewpoint** — the generic template/specification for a kind of view (the "lens").
- **View** — the specific representation built using a viewpoint for a stakeholder's concerns (the
  "photograph").
- **Power/Interest grid** — a stakeholder classification tool guiding engagement strategy.

## Practice Questions

**1. Which best describes the relationship between a Viewpoint and a View?**
A. They are synonyms
B. A Viewpoint is the generic template/specification; a View is the specific representation built from it for a stakeholder
C. A View is more generic than a Viewpoint
D. Viewpoints are only used in Phase D
<details><summary>Answer</summary>
**B**. This is the core, frequently-tested distinction: template (Viewpoint) vs. specific output (View).
</details>

**2. A "Concern" in TOGAF's stakeholder model is:**
A. A synonym for a data entity
B. A key interest that strongly influences how a stakeholder judges the architecture's acceptability
C. A type of Architecture Contract
D. A synonym for a risk
<details><summary>Answer</summary>
**B**. Concerns are stakeholder-specific interests, not entities, contracts, or risks per se (though a
concern can relate to risk).
</details>

**3. On a power/interest grid, a stakeholder with high power and low interest is typically managed by:**
A. Ignoring them entirely
B. Keeping them satisfied, without necessarily involving them in day-to-day detail
C. Managing them closely with daily briefings
D. Only informing them after the project ends
<details><summary>Answer</summary>
**B**. High power/low interest stakeholders are classically managed via "keep satisfied" — enough
engagement to maintain their support without overloading them with detail. (Note: the file's OEM liaison
example is high power/*moderate* interest, still landing in "keep satisfied.")
</details>

**4. Why does Cornerstone CAT produce a different view for the Parts Manager than for the CEO?**
A. Because TOGAF forbids reusing viewpoints
B. Because each stakeholder has different concerns, and a view must be tailored to address a specific
   stakeholder's concerns using an appropriate viewpoint
C. Because the CEO is not a legitimate stakeholder
D. Because views can only be produced once per project
<details><summary>Answer</summary>
**B**. Different concerns require different, appropriately-scoped views — the whole rationale behind the
viewpoint/view model.
</details>

**5. Which of these is an example of a Viewpoint, as opposed to a View?**
A. The specific diagram showing Cornerstone CAT's Part and Work Order data flows for the Parts Manager
B. The generic Data Entity/Business Function matrix template/specification, reusable across engagements
C. A signed Architecture Contract
D. A completed Statement of Architecture Work
<details><summary>Answer</summary>
**B**. The generic, reusable matrix template is the Viewpoint; the specific populated diagram in option A
is the View built from it.
</details>
