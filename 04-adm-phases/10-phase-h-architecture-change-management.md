# Phase H: Architecture Change Management

## Objective

Ensure the architecture lifecycle is maintained, that the Architecture Repository is updated as the
environment changes, and that architecture governance processes are followed. Phase H continuously
monitors business, technology, and vendor changes, and determines whether a change is significant enough
to trigger a new ADM cycle (typically re-entering at Phase A, or occasionally at a lower phase for a
narrower-scope change).

## Key Activities

1. **Monitor technology and business changes** — new regulations, new technology, mergers/acquisitions,
   vendor platform changes.
2. **Assess the significance of changes** against defined change criteria/thresholds (established during
   governance setup).
3. **Determine whether to trigger a new architecture development cycle**, and at what scope/level.
4. If not significant, manage the change as a **simplification/incremental update** to the existing
   architecture (e.g., a minor Request for Architecture Work handled without a full new cycle).
5. **Provide continuous monitoring** and manage the Architecture Governance Framework's health.

## Types of Change TOGAF Recognizes

- **Simplification change** — can be handled by existing change management processes with no need for a new
  architecture development cycle (e.g., a minor bug-driven configuration change).
- **Incremental change** — requires an incremental change to the existing architecture, potentially handled
  by revisiting a subset of phases (a partial cycle).
- **Re-architecting change** — significant enough that a new, full architecture development cycle
  (a fresh Phase A onward) is required.

## Cornerstone CAT Walkthrough

Six months after go-live, three separate change signals reach the Architecture Board via Phase H
monitoring:

1. **Caterpillar announces a new VisionLink API version**, deprecating the old one in 12 months. This is
   assessed as an **incremental change** — the Integration Hub's Cat-specific connector needs updating, but
   the overall target architecture (Machine 360, shared data model) doesn't change. Handled via a scoped
   re-entry into Phase C/D only, not a full new cycle.
2. **Cornerstone CAT acquires a smaller competing dealership** with its own DBS-like system and different
   telematics tooling. This is assessed as a **re-architecting change** — it significantly expands scope
   (new business unit, new baseline systems to reconcile) and triggers a full new ADM cycle starting at
   Phase A, with a new Request for Architecture Work: "Integrate the acquired dealership's operations into
   Cornerstone CAT's target architecture."
3. **A dispatcher requests a small UI tweak** to the Field Service Mobile App's alert screen. This is a
   **simplification change** — handled entirely through normal application change management, with no
   Architecture Board involvement needed at all.

This three-way distinction (simplification / incremental / re-architecting) is a frequently tested exam
point, precisely because students often assume *any* change re-triggers the full ADM.

## Key Terms to Memorize

- **Simplification change** — minor, handled by standard change management, no new ADM cycle.
- **Incremental change** — moderate, handled by revisiting a subset of ADM phases.
- **Re-architecting change** — significant, triggers a full new ADM cycle from Phase A.
- Phase H is a **continuous monitoring** activity, not a one-time end-of-project phase.

## Practice Questions

**1. Phase H's primary role is to:**
A. Design the initial target architecture
B. Continuously monitor for change and determine whether/how to re-engage the ADM cycle
C. Write the Statement of Architecture Work
D. Perform the first stakeholder analysis
<details><summary>Answer</summary>
**B**. Phase H is about ongoing governance and change monitoring, not initial design (that's A–D) or
initial chartering (also A).
</details>

**2. Which type of change requires a full new ADM cycle starting at Phase A?**
A. Simplification change
B. Incremental change
C. Re-architecting change
D. None — Phase H never triggers new cycles
<details><summary>Answer</summary>
**C**. Re-architecting changes are significant enough to warrant a fresh cycle from Phase A.
</details>

**3. At Cornerstone CAT, the VisionLink API version deprecation is classified as which type of change?**
A. Simplification change
B. Incremental change
C. Re-architecting change
D. Not a change Phase H would track
<details><summary>Answer</summary>
**B**. It requires updating part of the existing architecture (the connector) without invalidating the
overall target architecture — the textbook definition of incremental change.
</details>

**4. Why does the dispatcher's UI tweak request NOT involve the Architecture Board?**
A. Because Phase H ignores all requests
B. Because it is a simplification change, handled through standard application change management with no architecture governance needed
C. Because UI changes are outside TOGAF's scope entirely
D. Because it was a re-architecting change handled silently
<details><summary>Answer</summary>
**B**. Minor changes below the threshold of architectural significance don't need architecture governance
involvement — that's precisely the point of the three-tier change classification.
</details>

**5. Acquiring a competing dealership with its own systems is classified as which type of change, and why?**
A. Simplification change, because it's a business event, not IT
B. Incremental change, because only the DBS needs updating
C. Re-architecting change, because it significantly expands scope and requires a fresh architecture cycle
D. Not a change TOGAF addresses
<details><summary>Answer</summary>
**C**. A scope-expanding event like a merger/acquisition is a canonical trigger for a full new ADM cycle.
</details>
