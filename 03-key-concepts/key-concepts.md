# 3. Key Concepts

This unit covers a grab-bag of foundational ideas the syllabus calls out before diving into the ADM phases
in detail: Capability-Based Planning, Boundaryless Information Flow, and the basics of stakeholder
management (expanded fully in `08-views-viewpoints-stakeholders/`).

## Capability-Based Planning

**Capability** = an ability an organization possesses or exchanges to achieve a specific purpose or outcome
— a combination of people, process, and technology (and often information/tooling) organized to deliver
that outcome. Capabilities are business-outcome-oriented and deliberately **implementation-agnostic** —
"Predictive Maintenance Scheduling" is a capability; the specific software that implements it is not.

**Capability-Based Planning** is a business planning technique that focuses on the *planning, engineering,
and delivery of strategic business capabilities* to the enterprise. It is one of the techniques described
in the ADM Guidelines & Techniques (see `05-guidelines-and-techniques/`) and is especially used in
Phase A and Phase E to structure the roadmap around capability increments rather than pure IT projects.

**Cornerstone CAT example**: Instead of scoping the initiative as "replace the DBS" (a system-centric,
risky, all-or-nothing framing), Cornerstone CAT frames it as building the capability **"Predictive Service
Scheduling"**. That capability might be delivered incrementally: first with manual fault-code review by
dispatchers, later with automated alerting, later still with machine-learning-based failure prediction —
each increment delivering business value without requiring the whole DBS to be replaced at once.

## Boundaryless Information Flow

A term (technically a registered trademark of The Open Group) describing the design goal of enabling
information to flow freely and consistently across the boundaries of applications, technologies, and
organizations, in a way that is:
- Timely and consistent
- Accessible to those who need it, secure from those who don't
- Independent of the specific technology used to store or transport it

**Cornerstone CAT example**: Today, VisionLink fault-code data, DBS work order data, and Cat SIS2 parts
data live in three silos — a technician has to check three systems to answer "what's wrong with this
machine, and do we have the part?" Boundaryless Information Flow is the target state: the technician (or
even the customer portal) sees one consistent view regardless of which backend system actually stores
each piece of data.

## Stakeholder Management (introduced here, detailed in Unit 8)

Architecture affects many parties with different concerns, and part of "doing architecture" well is
managing those stakeholders deliberately: identifying them, understanding their concerns, and tailoring
communication (views) to those concerns so they can engage meaningfully and support (or at least not
block) the initiative. See `08-views-viewpoints-stakeholders/` for the full model (stakeholder map, power/
interest grid, viewpoints vs. views).

**Cornerstone CAT example**: The Parts Manager's concern is inventory accuracy and fill rate; the CEO's
concern is competitive differentiation and revenue. A single "architecture diagram" cannot serve both —
each needs a different **view**, built from a different **viewpoint**, of the same underlying architecture.

## Key Terms to Memorize

- **Capability** — a business-outcome-oriented ability combining people, process, technology; implementation-agnostic.
- **Capability-Based Planning** — a planning technique focused on delivering strategic capabilities incrementally.
- **Boundaryless Information Flow** — the goal of open, consistent, secure information flow across app/tech/org boundaries, independent of technology.
- **Stakeholder** — an individual, team, or organization with interests in, or concerns relative to, the outcome of the architecture.

## Practice Questions

**1. A "Capability" in TOGAF is best described as:**
A. A specific software application
B. An ability an organization possesses to achieve a specific purpose, combining people, process, and technology
C. A network diagram showing server locations
D. A contractual deliverable signed off by the Architecture Board
<details><summary>Answer</summary>
**B**. Capabilities are implementation-agnostic, outcome-focused abilities — not a specific system or document.
</details>

**2. Why does Cornerstone CAT frame its initiative as building a "Predictive Service Scheduling" capability
rather than "replace the DBS"?**
A. Because capability-based framing allows incremental delivery of business value independent of any one system
B. Because TOGAF requires every project to avoid naming any system
C. Because capabilities cannot be governed by the Architecture Board
D. Because it removes the need for Requirements Management
<details><summary>Answer</summary>
**A**. Capability-Based Planning deliberately decouples the outcome from the implementation, enabling
incremental, lower-risk delivery.
</details>

**3. "Boundaryless Information Flow" primarily refers to:**
A. Removing all security controls on enterprise data
B. Enabling information to flow consistently and securely across application, technology, and
   organizational boundaries, independent of the underlying technology
C. A specific TOGAF ADM phase
D. A synonym for the Enterprise Continuum
<details><summary>Answer</summary>
**B**. It's a design goal for open, secure, technology-independent information flow — not the absence of
security, nor an ADM phase, nor the continuum.
</details>

**4. Why can't a single architecture diagram typically serve both the CEO and the Parts Manager at
Cornerstone CAT equally well?**
A. Diagrams are not allowed in TOGAF deliverables
B. Different stakeholders have different concerns, requiring different views built from different viewpoints
C. The CEO is not considered a stakeholder in EA
D. Only technical staff are stakeholders in TOGAF
<details><summary>Answer</summary>
**B**. This is the core rationale behind stakeholder management and the viewpoint/view model (Unit 8).
</details>

**5. Capability-Based Planning is most closely associated with which ADM activity?**
A. Structuring roadmaps around incremental business-outcome delivery, especially in Phase A and Phase E
B. Writing low-level network configuration specifications
C. Selecting a database vendor
D. Auditing compliance in Phase G only
<details><summary>Answer</summary>
**A**. It's a planning technique used to structure the transformation roadmap around capability increments,
most prominent in Vision (A) and Opportunities & Solutions (E).
</details>
